---
name: mysql-patterns
description: MySQL and MariaDB schema, query, indexing, transaction, replication, connection-pool, and MariaDB Galera patterns for production backends. Use when designing MySQL or MariaDB schemas and indexes, or when a query, transaction, or replica lags.
metadata:
  origin: ECC
---

# MySQL Patterns

Use this skill when working on MySQL or MariaDB schema design, migrations,
slow-query investigation, queue-style transactions, connection pools, or
production database configuration. Prefer exact version checks before applying a
feature-specific pattern because MySQL and MariaDB have diverged in several SQL
details.

## Activation

- Designing MySQL or MariaDB tables, indexes, and constraints
- Reviewing migrations before they run on large production tables
- Debugging slow queries, lock waits, deadlocks, or connection exhaustion
- Adding keyset pagination, upserts, full-text search, JSON columns, or queues
- Configuring application connection pools, read replicas, TLS, or slow logs
- Locks, queues, large transactions, or DDL on a MariaDB Galera cluster

## Version Check

Start by identifying the engine and version:

```sql
SELECT VERSION();
SHOW VARIABLES LIKE 'version_comment';
SHOW STATUS LIKE 'wsrep_cluster_size';   -- > 0 only on an active Galera node
```

Keep MySQL and MariaDB guidance separate when syntax differs:

- MySQL documents row aliases as the replacement for `VALUES(col)` in
  `ON DUPLICATE KEY UPDATE`; `VALUES(col)` is deprecated there.
- MariaDB documents `VALUES(col)` as the supported way to reference inserted
  values in `ON DUPLICATE KEY UPDATE`; use it for cross-engine compatibility.
- `SKIP LOCKED` is appropriate for queue-like work only. It skips locked rows
  and can return an inconsistent view, so do not use it for general accounting
  or integrity-sensitive reads.

## Schema Defaults

```sql
CREATE TABLE orders (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    account_id BIGINT UNSIGNED NOT NULL,
    status VARCHAR(32) NOT NULL,
    total DECIMAL(15, 2) NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at DATETIME NULL,
    PRIMARY KEY (id),
    KEY idx_orders_account_status_created (account_id, status, created_at),
    KEY idx_orders_active (account_id, deleted_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Default choices:

| Use Case | Prefer | Avoid |
| --- | --- | --- |
| Surrogate primary keys | `BIGINT UNSIGNED AUTO_INCREMENT` | `INT` for tables that can grow beyond 2B rows |
| UUID lookup keys | `BINARY(16)` with conversion helpers | `VARCHAR(36)` primary keys on hot tables |
| Money and exact quantities | `DECIMAL(p, s)` | `FLOAT` or `DOUBLE` |
| User-facing text | `utf8mb4` tables and indexes | MySQL `utf8` / `utf8mb3` defaults |
| Application timestamps | `DATETIME` with UTC managed by the app, and the connection's `time_zone` set to `'+00:00'` | Assuming `DATETIME` stores time zone metadata |
| Soft deletes | `deleted_at DATETIME NULL` plus scoped indexes | Filtering soft-deleted rows without an index |
| Extensible status values | lookup table or constrained `VARCHAR` | `ENUM` when values change often |

`DEFAULT CURRENT_TIMESTAMP` on a `DATETIME` column stores the current time in the
**session** `time_zone`, not in UTC. If the app stores UTC, set
`time_zone = '+00:00'` on every connection (pool init or DSN option), or the
defaults and the app-written values disagree.

## Indexing

Composite index order usually follows equality predicates first, then range or
sort columns:

```sql
CREATE INDEX idx_orders_account_status_created
    ON orders (account_id, status, created_at);

SELECT id, total
FROM orders
WHERE account_id = ?
  AND status = 'pending'
  AND created_at >= ?
ORDER BY created_at DESC
LIMIT 50;
```

Use `EXPLAIN` before adding or changing an index:

```sql
EXPLAIN
SELECT id, total
FROM orders
WHERE account_id = 123 AND status = 'pending'
ORDER BY created_at DESC
LIMIT 50;
```

Signals to investigate:

| Field | Risk Signal |
| --- | --- |
| `type` | `ALL` on a large table |
| `key` | `NULL` when a selective predicate exists |
| `rows` | Very high row estimate for an interactive path |
| `Extra` | `Using temporary`, `Using filesort`, or broad `Using where` |

Avoid adding indexes blindly. Each index increases write cost, migration time,
backup size, and buffer-pool pressure.

## Query Patterns

### Upsert

Cross-engine-compatible form:

```sql
INSERT INTO user_settings (user_id, setting_key, setting_value)
VALUES (?, ?, ?)
ON DUPLICATE KEY UPDATE
    setting_value = VALUES(setting_value),
    updated_at = CURRENT_TIMESTAMP;
```

MySQL row-alias form:

```sql
INSERT INTO user_settings (user_id, setting_key, setting_value)
VALUES (?, ?, ?) AS new
ON DUPLICATE KEY UPDATE
    setting_value = new.setting_value,
    updated_at = CURRENT_TIMESTAMP;
```

Use the row-alias form only after confirming the target is MySQL. Use
`VALUES(col)` for MariaDB or mixed MySQL/MariaDB fleets.

### Keyset Pagination

```sql
SELECT id, name, created_at
FROM products
WHERE created_at < ?
   OR (created_at = ? AND id < ?)
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

Back it with an index that matches the cursor:

```sql
CREATE INDEX idx_products_created_id ON products (created_at, id);
```

The row-constructor form `WHERE (created_at, id) < (?, ?)` is equivalent, but
with inequalities on row constructors the optimizer may not use the full index
on either engine, so the expanded form above is the safe choice. Check with
`EXPLAIN` on the target engine.

Do not use deep `OFFSET` pagination on large tables; it makes the server scan
and discard rows before returning the page.

### JSON Fields

Use JSON columns for extension data, not for fields that need heavy relational
filtering or constraints.

```sql
CREATE TABLE events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    payload JSON NOT NULL,
    event_type VARCHAR(64)
        GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(payload, '$.type'))) STORED,
    KEY idx_events_type (event_type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

For frequently queried JSON paths, expose a generated column and index that
column. Keep foreign keys, ownership, tenancy, and lifecycle fields relational.

### Full-Text Search

```sql
ALTER TABLE articles ADD FULLTEXT KEY ft_articles_title_body (title, body);

SELECT id, title, MATCH(title, body) AGAINST (? IN NATURAL LANGUAGE MODE) AS score
FROM articles
WHERE MATCH(title, body) AGAINST (? IN NATURAL LANGUAGE MODE)
ORDER BY score DESC
LIMIT 20;
```

Use external search when you need typo tolerance, complex ranking, cross-table
facets, or language-specific analysis beyond built-in full-text behavior.

## Transactions

Keep transactions short and lock rows in a consistent order:

```sql
START TRANSACTION;

SELECT id, balance
FROM accounts
WHERE id IN (?, ?)
ORDER BY id
FOR UPDATE;

UPDATE accounts SET balance = balance - ? WHERE id = ?;
UPDATE accounts SET balance = balance + ? WHERE id = ?;

COMMIT;
```

Deadlock and lock-wait checklist:

- Lock rows in a deterministic order across code paths.
- Do external API calls before opening the transaction, not inside it.
- Add indexes for predicates used in `UPDATE`, `DELETE`, and locking reads.
- On deadlock, roll back and retry the whole transaction with a bounded retry
  budget.
- Capture `SHOW ENGINE INNODB STATUS\G` soon after a deadlock; it is overwritten
  by later events.
- On Galera these locks are local to one node: see the Galera section.

Queue-style worker claim:

```sql
START TRANSACTION;

SELECT id
FROM jobs
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;

UPDATE jobs
SET status = 'processing', started_at = CURRENT_TIMESTAMP
WHERE id = ?;

COMMIT;
```

Use `SKIP LOCKED` only for queue-like workloads where skipping a locked row is
acceptable. It is not a replacement for normal transactional consistency. On a
multi-writer Galera cluster `SKIP LOCKED` does not stop two nodes from claiming
the same job (see below).

## Connection Pools

SQLAlchemy example:

```python
import os

from sqlalchemy import create_engine
from sqlalchemy.engine import URL

engine = create_engine(
    URL.create(
        "mysql+mysqlconnector",
        username=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],  # from the secret manager, never in code
        host=os.environ["DB_HOST"],
        database=os.environ["DB_NAME"],
    ),
    pool_size=10,
    max_overflow=5,
    pool_timeout=30,
    pool_recycle=240,
    pool_pre_ping=True,
    connect_args={"connect_timeout": 5, "time_zone": "+00:00"},
)
```

Node.js `mysql2` example:

```javascript
import mysql from 'mysql2/promise';

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0,
  enableKeepAlive: true,
  keepAliveInitialDelay: 30000,
});

const [rows] = await pool.execute(
  'SELECT id, total FROM orders WHERE account_id = ? LIMIT 50',
  [accountId],
);
```

Keep application pool recycling below the server `wait_timeout`. If the server
uses `wait_timeout = 300`, a `pool_recycle` around 240 seconds is coherent;
`pool_pre_ping` still helps recover from network and failover events. Behind
ProxySQL the relevant timeouts are those of ProxySQL's frontend connections, and
the application user must exist in ProxySQL's `mysql_users` as well as on the
backend.

## Diagnostics

Useful first-pass commands:

```sql
SHOW FULL PROCESSLIST;
SHOW ENGINE INNODB STATUS\G
SHOW VARIABLES LIKE 'slow_query_log';
SHOW VARIABLES LIKE 'long_query_time';
```

(`\G` is itself a terminator in the `mysql` client: do not add `;` after it.)

Enable the slow log in a controlled environment:

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;
```

- `SET GLOBAL long_query_time` applies only to connections opened **after** the
  change. Pooled or persistent connections keep their old session value, so an
  empty slow log can mean "not measured", not "no slow queries". Check
  `@@SESSION.long_query_time` on the connection that runs the workload, or
  recycle the pool.
- `SET GLOBAL` is lost at restart (unless `SET PERSIST` on MySQL 8) and on Galera
  applies to **one node only**: repeat per node or use the config file.
- Avoid `log_queries_not_using_indexes` on production: it logs every scan of
  small tables and can fill the disk. If needed, pair it with
  `log_throttle_queries_not_using_indexes` (MySQL) and enable it for a bounded window.

Executing plans: MySQL 8.0.18+ has `EXPLAIN ANALYZE`; MariaDB uses
`ANALYZE [FORMAT=JSON] SELECT ...` instead. Both **execute** the statement and
can be expensive on production-sized data. On MariaDB `ANALYZE UPDATE` and
`ANALYZE DELETE` really modify the rows: never use them outside a disposable copy.

## Replication

Read replicas can lag. Do not route read-your-own-write paths, checkout flows,
permission checks, or idempotency-key reads to a replica immediately after a
write.

```sql
-- MySQL legacy terminology, still common in existing fleets
SHOW SLAVE STATUS\G

-- Newer terminology where supported
SHOW REPLICA STATUS\G
```

Check the engine/version before standardizing on one command. Monitor replica
SQL thread health, IO thread health, and lag, not just whether the TCP
connection is alive. Galera is not asynchronous replication: those commands say
nothing about it; use the `wsrep_%` status variables (Galera section).

## Security

```sql
-- Host limited to the application subnet or proxy host (10.0.20.% is an
-- example), not '%'.
-- Replace <password> with the value from the secret manager when running it:
-- the unquoted marker is a syntax error if pasted as is, unlike a quoted
-- placeholder that would silently become the real password.
CREATE USER 'app'@'10.0.20.%' IDENTIFIED BY <password>;
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'app'@'10.0.20.%';

ALTER USER 'app'@'10.0.20.%' REQUIRE SSL;

SELECT user, host
FROM mysql.user
WHERE user = '';

DROP USER IF EXISTS ''@'localhost';
DROP USER IF EXISTS ''@'%';
```

Security review points:

- Do not grant `ALL PRIVILEGES` or `*.*` to application users.
- Avoid `'user'@'%'`: restrict the host part to where the application connects
  from.
- Require TLS for application users when traffic crosses hosts or networks.
- Store credentials in the platform secret manager, not in examples, scripts, or
  repository files.
- Separate migration/admin users from runtime application users.
- Audit public network exposure and bind addresses before tuning performance.

## Configuration

Example starting point for a dedicated database host:

```ini
[mysqld]
innodb_buffer_pool_size = 4G
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1

max_connections = 300
thread_cache_size = 50

wait_timeout = 300
interactive_timeout = 300
innodb_lock_wait_timeout = 10

slow_query_log = ON
long_query_time = 1

log_bin = mysql-bin
binlog_format = ROW
binlog_expire_logs_seconds = 604800
```

Treat configuration values as a prompt for review, not a universal preset. Size
memory, connections, log retention, and durability settings from workload,
hardware, backup policy, and recovery objectives. On Galera, durability comes
from the cluster commit; `innodb_flush_log_at_trx_commit` and binlog settings
follow the Galera documentation (`binlog_format = ROW` is required).

## MariaDB Galera Cluster (and ProxySQL)

Galera is synchronous multi-master replication with **optimistic** concurrency:
a transaction runs on one node, and at `COMMIT` its write set is certified
against concurrent write sets from the other nodes. This changes several of the
patterns above.

Check the cluster state (read-only, one node at a time):

```sql
SHOW STATUS LIKE 'wsrep_cluster_size';
SHOW STATUS LIKE 'wsrep_cluster_status';        -- Primary expected
SHOW STATUS LIKE 'wsrep_local_state_comment';   -- Synced expected
SHOW STATUS LIKE 'wsrep_flow_control_paused';   -- fraction of time replication was paused
SHOW STATUS LIKE 'wsrep_local_cert_failures';
SHOW STATUS LIKE 'wsrep_local_bf_aborts';
```

### Locks Are Local to One Node

- `SELECT ... FOR UPDATE`, `LOCK IN SHARE MODE`, `SKIP LOCKED`, `GET_LOCK()` and
  `LOCK TABLES` lock **only on the node that runs them**. Another node can update
  the same rows at the same time.
- The conflict shows up **at COMMIT** (or as a brute-force abort of the local
  transaction) as error 1213 `Deadlock found`, even if your code locked rows in a
  consistent order. Ordered locking avoids local deadlocks, not certification
  failures.
- Consequences: a `SKIP LOCKED` job queue used from several nodes can hand the
  same job to two workers until one of them fails at commit; a "lock then check
  balance" flow is only safe if the commit failure is handled.

Alternatives, from the most robust:

1. **Single writer node**: route all writes (or all writes of the hot tables) to
   one node through ProxySQL (a writer hostgroup with one active backend, the
   others as readers or standby). Local locks then behave as on a single server.
   This is the usual setup for applications that rely on `FOR UPDATE` or queues.
2. **Retry the whole transaction on 1213**, including the reads, with a bounded
   retry budget. The application must treat 1213 at `COMMIT` as retryable, not as
   a crash. (`wsrep_retry_autocommit` retries only single autocommit
   statements.)
3. Make the operation conflict-free: idempotent writes keyed by a unique
   constraint, `INSERT ... ON DUPLICATE KEY UPDATE`, or claims via a conditional
   `UPDATE jobs SET owner = ? WHERE id = ? AND owner IS NULL` checked by affected
   rows (still subject to certification, but losing it is harmless).
4. Distributed locks belong to a dedicated service only if the above does not fit;
   a lock row in a Galera table is not a cluster-wide mutex.

### Schema Changes: TOI Blocks the Cluster

- DDL runs by default in **TOI** (Total Order Isolation): the statement is
  replicated and executed on **all nodes at the same point**, and while it runs
  the cluster does not commit other writes. A long `ALTER TABLE` on a large table
  stalls writes on every node, and big ones can trigger flow control for long
  afterwards.
- Online algorithms (`ALGORITHM=INPLACE`, `LOCK=NONE`) do not help here: TOI still
  serializes the whole cluster for the duration.

Alternatives:

1. **`pt-online-schema-change`** (Percona Toolkit): copies the table in chunks
   with triggers; each chunk is a small transaction that replicates normally. It
   supports Galera (it checks `wsrep_OSU_method` and flow control). The final
   rename is a short TOI DDL. Needs a primary key or unique key and triggers
   allowed; test on a copy first.
2. **RSU** (Rolling Schema Upgrade, `SET SESSION wsrep_OSU_method = 'RSU'`): the
   DDL runs on one node only, which is desynced while it runs; repeat node by
   node. Only for changes that are compatible with the old schema during the
   rollout (adding a nullable column, adding an index), because nodes have
   different schemas in between and row-based replication must still apply.
   Done by an operator per node, in a maintenance window.
3. Small or instant DDL (`ALGORITHM=INSTANT` column additions, small tables) is
   fine in TOI; measure the table size first.
4. `gh-ost` is not a fit: it is built around a binlog replica topology, and its
   documentation lists active-active multi-master writes as unsupported.

For the migration discipline itself (expand/contract, backfills in batches) see
the `database-migrations` skill.

### Other Galera Constraints

- Every table needs an explicit **primary key**; without one, replication of
  updates and deletes is slow or inconsistent.
- InnoDB only: MyISAM replication is experimental and other engines are not replicated.
- Transaction size is limited (`wsrep_max_ws_rows`, `wsrep_max_ws_size`): batch
  big `UPDATE`/`DELETE`/backfills into small transactions.
- Explicit `LOCK TABLES`, `GET_LOCK()` and `FLUSH TABLES WITH READ LOCK` have
  limited or local-only semantics; do not design around them.
- Hot rows updated from several nodes (counters, a "last id" row) produce
  constant certification failures: send them to one node or redesign them.
- Monitoring: `wsrep_%` status variables, not `SHOW REPLICA STATUS`.
- ProxySQL: application users must be declared in ProxySQL `mysql_users` (and
  loaded to runtime) as well as on the backend; read/write split rules must keep
  read-after-write paths on the writer.

## Anti-Patterns

| Anti-Pattern | Risk | Better Pattern |
| --- | --- | --- |
| `SELECT *` in hot paths | Over-fetching and brittle clients | Select explicit columns |
| Deep `OFFSET` pagination | Linear scans and slow pages | Keyset pagination |
| No index on foreign-key joins | Slow joins and lock-heavy deletes | Index FK columns intentionally |
| Long transactions | Lock waits and large undo history | Commit small units of work |
| Direct DML against `mysql.user` | Grant-table corruption risk | Use `CREATE USER`, `ALTER USER`, `DROP USER` |
| Application user with admin grants | High blast radius | Least-privilege runtime user |
| Pool recycle above `wait_timeout` | Stale pooled connections | Recycle below timeout and pre-ping |
| Replica reads after writes | Stale user-facing state | Pin read-after-write flows to primary |
| `FOR UPDATE` / `SKIP LOCKED` across Galera writers | Double processing, 1213 at commit | Single writer via ProxySQL, or retry on 1213 |
| Large `ALTER TABLE` in TOI on Galera | Cluster-wide write stall | `pt-online-schema-change` or RSU per node |

## Output Expectations

When this skill is used for review, return:

1. Engine/version assumptions.
2. Highest-risk correctness, lock, security, and migration issues.
3. Exact SQL or code changes for the safe path.
4. Validation plan: `EXPLAIN`, migration dry run, lock/deadlock check, and
   rollback criteria.
5. Any MySQL/MariaDB syntax differences that affect the recommendation.
6. On Galera: which node(s) write, how 1213 at commit is handled, and how DDL
   is rolled out.

## Related

- Skill: `postgres-patterns` - PostgreSQL-specific schema and query patterns
- Skill: `database-migrations` - migration planning and rollout safety
- Skill: `backend-patterns` - API and service-layer patterns
- Skill: `security-review` - secret handling, auth, and least privilege
- Agent: `database-reviewer` - broader database review workflow
