---
name: postgres-patterns
description: PostgreSQL database patterns for query optimization, schema design, indexing, and security. Based on Supabase best practices. Use when designing PostgreSQL schemas, indexes, or RLS policies, or when a query is too slow.
metadata:
  origin: ECC
---

# PostgreSQL Patterns

Quick reference for PostgreSQL best practices. For detailed guidance, use the `database-reviewer` agent.

## When to Activate

- Writing SQL queries or migrations
- Designing database schemas
- Troubleshooting slow queries
- Implementing Row Level Security
- Setting up connection pooling

## Quick Reference

### Index Cheat Sheet

| Query Pattern | Index Type | Example |
|--------------|------------|---------|
| `WHERE col = value` | B-tree (default) | `CREATE INDEX idx ON t (col)` |
| `WHERE col > value` | B-tree | `CREATE INDEX idx ON t (col)` |
| `WHERE a = x AND b > y` | Composite | `CREATE INDEX idx ON t (a, b)` |
| `WHERE jsonb @> '{}'` | GIN | `CREATE INDEX idx ON t USING gin (col)` |
| `WHERE tsv @@ query` | GIN | `CREATE INDEX idx ON t USING gin (col)` |
| Time-series ranges | BRIN | `CREATE INDEX idx ON t USING brin (col)` |

### Data Type Quick Reference

| Use Case | Correct Type | Avoid |
|----------|-------------|-------|
| IDs | `bigint` identity (or UUIDv7 if IDs must be generated client-side) | `int`, random UUIDv4 on large write-heavy tables |
| Strings | `text` | `varchar(255)` |
| Timestamps | `timestamptz` | `timestamp` |
| Money | `numeric` (precision sized for the real range) or integer minor units | `float`, `money` |
| Flags | `boolean` | `varchar`, `int` |

### Common Patterns

**Composite Index Order:**
```sql
-- Equality columns first, then range columns
CREATE INDEX idx ON orders (status, created_at);
-- Works for: WHERE status = 'pending' AND created_at > '2024-01-01'
```

**Covering Index:**
```sql
CREATE INDEX idx ON users (email) INCLUDE (name, created_at);
-- Avoids table lookup for SELECT email, name, created_at
```

**Partial Index:**
```sql
CREATE INDEX idx ON users (email) WHERE deleted_at IS NULL;
-- Smaller index, only includes active users
```

**RLS Policy (Optimized):**
```sql
-- Supabase (auth.uid() is provided by Supabase, not by PostgreSQL)
CREATE POLICY policy ON orders
  USING ((SELECT auth.uid()) = user_id);  -- Wrap in SELECT: evaluated once, not per row

-- Plain PostgreSQL: the app sets a transaction setting
-- (SET LOCAL app.user_id = '...') and the policy reads it
CREATE POLICY policy ON orders
  USING (user_id = (SELECT current_setting('app.user_id')::bigint));
```

Index the policy column (`user_id`). Superusers and roles with `BYPASSRLS` always bypass RLS; table owners bypass it unless `ALTER TABLE ... FORCE ROW LEVEL SECURITY` is set. Connect the application with a role that is neither the owner nor a superuser.

**UPSERT:**
```sql
INSERT INTO settings (user_id, key, value)
VALUES (123, 'theme', 'dark')
ON CONFLICT (user_id, key)
DO UPDATE SET value = EXCLUDED.value;
```

**Cursor Pagination:**
```sql
SELECT * FROM products WHERE id > $last_id ORDER BY id LIMIT 20;
-- Index seek to the start position; OFFSET reads and discards every skipped row
```

**Queue Processing:**
```sql
UPDATE jobs SET status = 'processing'
WHERE id = (
  SELECT id FROM jobs WHERE status = 'pending'
  ORDER BY created_at LIMIT 1
  FOR UPDATE SKIP LOCKED
) RETURNING *;
```

### Anti-Pattern Detection

```sql
-- Find single-column foreign keys with no index leading on that column
-- (an index where the column is not the first key does not help FK lookups;
-- multi-column FKs need a manual check)
SELECT c.conrelid::regclass AS table_name, a.attname AS column_name, c.conname
FROM pg_constraint c
JOIN pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = c.conkey[1]
WHERE c.contype = 'f'
  AND cardinality(c.conkey) = 1
  AND NOT EXISTS (
    SELECT 1 FROM pg_index i
    WHERE i.indrelid = c.conrelid AND i.indkey[0] = c.conkey[1]
  );

-- Find slow queries (requires pg_stat_statements)
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE mean_exec_time > 100
ORDER BY mean_exec_time DESC;

-- Check table bloat
SELECT relname, n_dead_tup, last_vacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000
ORDER BY n_dead_tup DESC;
```

### Configuration Template

```sql
-- Connection limits (adjust for RAM; prefer a pooler such as PgBouncer over a high max_connections)
ALTER SYSTEM SET max_connections = 100;          -- needs a server RESTART, not a reload
ALTER SYSTEM SET work_mem = '8MB';               -- per sort/hash node, per connection: keep it modest

-- Timeouts: set them per application role, not server-wide, so migrations,
-- maintenance and reports are not cut off
ALTER ROLE app_user SET statement_timeout = '30s';
ALTER ROLE app_user SET idle_in_transaction_session_timeout = '30s';

-- Monitoring: pg_stat_statements must be in shared_preload_libraries (restart), then
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Security defaults: PostgreSQL 15+ already revokes CREATE on schema public from PUBLIC.
-- On older versions:
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
-- (REVOKE ALL would also remove USAGE and break roles that rely on public.)

SELECT pg_reload_conf();                         -- applies reloadable settings only
```

## Related

- Agent: `database-reviewer` - Full database review workflow
- Skill: `clickhouse-io` - ClickHouse analytics patterns
- Skill: `backend-patterns` - API and backend patterns

---

*Based on Supabase Agent Skills (credit: Supabase team) (MIT License)*
