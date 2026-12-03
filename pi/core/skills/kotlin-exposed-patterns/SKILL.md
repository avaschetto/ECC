---
name: kotlin-exposed-patterns
description: JetBrains Exposed ORM patterns including DSL queries, DAO pattern, transactions, HikariCP connection pooling, Flyway migrations, and repository pattern. Use when working with the Exposed ORM — DSL or DAO queries, transactions, pooling, or migrations.
metadata:
  origin: ECC
---

# Kotlin Exposed Patterns

Comprehensive patterns for database access with JetBrains Exposed ORM, including DSL queries, DAO, transactions, and production-ready configuration.

## When to Use

- Setting up database access with Exposed
- Writing SQL queries using Exposed DSL or DAO
- Configuring connection pooling with HikariCP
- Creating database migrations with Flyway
- Implementing the repository pattern with Exposed
- Handling JSON columns and complex queries

## How It Works

Exposed provides two query styles: DSL for direct SQL-like expressions and DAO for entity lifecycle management. HikariCP manages a pool of reusable database connections configured via `HikariConfig`. Flyway runs versioned SQL migration scripts at startup to keep the schema in sync. All database operations run inside transaction blocks for atomicity; from coroutines use `suspendTransaction()` inside `withContext(Dispatchers.IO)` (Exposed 1.0 deprecates `newSuspendedTransaction`), because JDBC calls block the thread and the block runs on the caller's dispatcher. The repository pattern wraps Exposed queries behind an interface so business logic stays decoupled from the data layer; integration tests should run against the same database engine as production (for example PostgreSQL via Testcontainers).

A helper for the examples:

```kotlin
// JDBC blocks: never run it on Dispatchers.Default or Main
suspend fun <T> dbQuery(db: Database? = null, block: suspend JdbcTransaction.() -> T): T =
    withContext(Dispatchers.IO) { suspendTransaction(db = db) { block() } }
```

The short examples write `newSuspendedTransaction { }` for brevity (deprecated since Exposed 1.0); in real code use `dbQuery`.

## Examples

### DSL Query

```kotlin
suspend fun findUserById(id: UUID): UserRow? =
    newSuspendedTransaction {
        UsersTable.selectAll()
            .where { UsersTable.id eq id }
            .map { it.toUser() }
            .singleOrNull()
    }
```

### DAO Entity Usage

```kotlin
suspend fun createUser(request: CreateUserRequest): User =
    newSuspendedTransaction {
        UserEntity.new {
            name = request.name
            email = request.email
            role = request.role
        }.toModel()
    }
```

### HikariCP Configuration

```kotlin
val hikariConfig = HikariConfig().apply {
    driverClassName = config.driver
    jdbcUrl = config.url
    username = config.username
    password = config.password
    maximumPoolSize = config.maxPoolSize
    isAutoCommit = false
    transactionIsolation = "TRANSACTION_READ_COMMITTED"
    validate()
}
```

## Database Setup

### HikariCP Connection Pooling

```kotlin
// DatabaseFactory.kt
object DatabaseFactory {
    fun create(config: DatabaseConfig): Database {
        val hikariConfig = HikariConfig().apply {
            driverClassName = config.driver
            jdbcUrl = config.url
            username = config.username
            password = config.password
            maximumPoolSize = config.maxPoolSize
            isAutoCommit = false
            transactionIsolation = "TRANSACTION_READ_COMMITTED"
            validate()
        }

        return Database.connect(HikariDataSource(hikariConfig))
    }
}

data class DatabaseConfig(
    val url: String,
    val driver: String = "org.postgresql.Driver",
    val username: String = "",
    val password: String = "",
    val maxPoolSize: Int = 10,
)
```

### Flyway Migrations

```kotlin
// FlywayMigration.kt
fun runMigrations(config: DatabaseConfig) {
    Flyway.configure()
        .dataSource(config.url, config.username, config.password)
        .locations("classpath:db/migration")
        // baselineOnMigrate(true) on a non-empty database without a history table
        // marks it as baselined at baselineVersion (V1 by default), SKIPS the
        // migrations up to it and applies the later ones: pointed at the wrong
        // database it runs V2+ against a schema they were not written for. Enable
        // it only deliberately, once, when adopting Flyway on an existing schema.
        .baselineOnMigrate(false)
        .load()
        .migrate()
}

// Application startup
fun Application.module() {
    val config = DatabaseConfig(
        url = environment.config.property("database.url").getString(),
        username = environment.config.property("database.username").getString(),
        password = environment.config.property("database.password").getString(),
    )
    runMigrations(config)
    val database = DatabaseFactory.create(config)
    // ...
}
```

### Migration Files

```sql
-- src/main/resources/db/migration/V1__create_users.sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    role VARCHAR(20) NOT NULL DEFAULT 'USER',
    metadata JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- email already has an index through its UNIQUE constraint: no extra index needed
CREATE INDEX idx_users_role ON users(role);
```

## Table Definitions

### DSL Style Tables

```kotlin
// tables/UsersTable.kt
object UsersTable : UUIDTable("users") {
    val name = varchar("name", 100)
    val email = varchar("email", 255).uniqueIndex()
    val role = enumerationByName<Role>("role", 20)
    val metadata = jsonb<UserMetadata>("metadata", Json.Default).nullable()
    val createdAt = timestampWithTimeZone("created_at").defaultExpression(CurrentTimestampWithTimeZone)
    val updatedAt = timestampWithTimeZone("updated_at").defaultExpression(CurrentTimestampWithTimeZone)
}

object OrdersTable : UUIDTable("orders") {
    // reference() gives Column<EntityID<UUID>>, required by DAO referencedOn/referrersOn
    val userId = reference("user_id", UsersTable)
    val status = enumerationByName<OrderStatus>("status", 20)
    val totalAmount = long("total_amount")
    val currency = varchar("currency", 3)
    val createdAt = timestampWithTimeZone("created_at").defaultExpression(CurrentTimestampWithTimeZone)
}

object OrderItemsTable : UUIDTable("order_items") {
    val orderId = reference("order_id", OrdersTable, onDelete = ReferenceOption.CASCADE)
    val productId = uuid("product_id")
    val quantity = integer("quantity")
    val unitPrice = long("unit_price")
}
```

### Composite Tables

```kotlin
object UserRolesTable : Table("user_roles") {
    val userId = reference("user_id", UsersTable, onDelete = ReferenceOption.CASCADE)
    val roleId = reference("role_id", RolesTable, onDelete = ReferenceOption.CASCADE)
    override val primaryKey = PrimaryKey(userId, roleId)
}
```

## DSL Queries

### Basic CRUD

```kotlin
// Insert
suspend fun insertUser(name: String, email: String, role: Role): UUID =
    newSuspendedTransaction {
        UsersTable.insertAndGetId {
            it[UsersTable.name] = name
            it[UsersTable.email] = email
            it[UsersTable.role] = role
        }.value
    }

// Select by ID
suspend fun findUserById(id: UUID): UserRow? =
    newSuspendedTransaction {
        UsersTable.selectAll()
            .where { UsersTable.id eq id }
            .map { it.toUser() }
            .singleOrNull()
    }

// Select with conditions
suspend fun findActiveAdmins(): List<UserRow> =
    newSuspendedTransaction {
        UsersTable.selectAll()
            .where { (UsersTable.role eq Role.ADMIN) }
            .orderBy(UsersTable.name)
            .map { it.toUser() }
    }

// Update
suspend fun updateUserEmail(id: UUID, newEmail: String): Boolean =
    newSuspendedTransaction {
        UsersTable.update({ UsersTable.id eq id }) {
            it[email] = newEmail
            it[updatedAt] = CurrentTimestampWithTimeZone
        } > 0
    }

// Delete
suspend fun deleteUser(id: UUID): Boolean =
    newSuspendedTransaction {
        UsersTable.deleteWhere { UsersTable.id eq id } > 0
    }

// Row mapping
private fun ResultRow.toUser() = UserRow(
    id = this[UsersTable.id].value,
    name = this[UsersTable.name],
    email = this[UsersTable.email],
    role = this[UsersTable.role],
    metadata = this[UsersTable.metadata],
    createdAt = this[UsersTable.createdAt],
    updatedAt = this[UsersTable.updatedAt],
)
```

### Advanced Queries

```kotlin
// Join queries
suspend fun findOrdersWithUser(userId: UUID): List<OrderWithUser> =
    newSuspendedTransaction {
        (OrdersTable innerJoin UsersTable)
            .selectAll()
            .where { OrdersTable.userId eq EntityID(userId, UsersTable) }
            .orderBy(OrdersTable.createdAt, SortOrder.DESC)
            .map { row ->
                OrderWithUser(
                    orderId = row[OrdersTable.id].value,
                    status = row[OrdersTable.status],
                    totalAmount = row[OrdersTable.totalAmount],
                    userName = row[UsersTable.name],
                )
            }
    }

// Aggregation — keep the expression in a val and read the row with the same instance
suspend fun countUsersByRole(): Map<Role, Long> =
    newSuspendedTransaction {
        val userCount = UsersTable.id.count()
        UsersTable
            .select(UsersTable.role, userCount)
            .groupBy(UsersTable.role)
            .associate { row -> row[UsersTable.role] to row[userCount] }
    }

// Subqueries
suspend fun findUsersWithOrders(): List<UserRow> =
    newSuspendedTransaction {
        UsersTable.selectAll()
            .where {
                UsersTable.id inSubQuery
                    OrdersTable.select(OrdersTable.userId).withDistinct()
            }
            .map { it.toUser() }
    }

// LIKE and pattern matching — always escape user input to prevent wildcard injection
private fun escapeLikePattern(input: String): String =
    input.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")

suspend fun searchUsers(query: String): List<UserRow> =
    newSuspendedTransaction {
        val sanitized = escapeLikePattern(query.lowercase())
        UsersTable.selectAll()
            .where {
                (UsersTable.name.lowerCase() like "%${sanitized}%") or
                    (UsersTable.email.lowerCase() like "%${sanitized}%")
            }
            .map { it.toUser() }
    }
```

### Pagination

```kotlin
data class Page<T>(
    val data: List<T>,
    val total: Long,
    val page: Int,
    val limit: Int,
) {
    val totalPages: Int get() = ((total + limit - 1) / limit).toInt()
    val hasNext: Boolean get() = page < totalPages
    val hasPrevious: Boolean get() = page > 1
}

suspend fun findUsersPaginated(page: Int, limit: Int): Page<UserRow> {
    // Validate input from the request: page 0 or a negative limit would give a
    // negative OFFSET (SQL error), a huge limit would load the whole table.
    val safePage = page.coerceAtLeast(1)
    val safeLimit = limit.coerceIn(1, 100)
    return newSuspendedTransaction {
        val total = UsersTable.selectAll().count()
        val data = UsersTable.selectAll()
            // unique tie-breaker so rows with equal createdAt do not move between pages
            .orderBy(UsersTable.createdAt to SortOrder.DESC, UsersTable.id to SortOrder.DESC)
            .limit(safeLimit)
            .offset((safePage - 1).toLong() * safeLimit)
            .map { it.toUser() }

        Page(data = data, total = total, page = safePage, limit = safeLimit)
    }
}
```

OFFSET pagination reads and discards all skipped rows; for deep pages or large tables use keyset pagination (`WHERE (created_at, id) < (:lastCreatedAt, :lastId)`).

### Batch Operations

```kotlin
// Batch insert
suspend fun insertUsers(users: List<CreateUserRequest>): List<UUID> =
    newSuspendedTransaction {
        UsersTable.batchInsert(users) { user ->
            this[UsersTable.name] = user.name
            this[UsersTable.email] = user.email
            this[UsersTable.role] = user.role
        }.map { it[UsersTable.id].value }
    }

// Upsert (insert or update on conflict on email)
suspend fun upsertUser(id: UUID, name: String, email: String) {
    newSuspendedTransaction {
        UsersTable.upsert(
            UsersTable.email,
            // Without this, the UPDATE branch also overwrites the primary key of the
            // existing row with the new id (breaking or failing on foreign keys).
            onUpdateExclude = listOf(UsersTable.id, UsersTable.createdAt),
        ) {
            it[UsersTable.id] = EntityID(id, UsersTable)
            it[UsersTable.name] = name
            it[UsersTable.email] = email
            it[updatedAt] = CurrentTimestampWithTimeZone
        }
    }
}
```

## DAO Pattern

### Entity Definitions

```kotlin
// entities/UserEntity.kt
class UserEntity(id: EntityID<UUID>) : UUIDEntity(id) {
    companion object : UUIDEntityClass<UserEntity>(UsersTable)

    var name by UsersTable.name
    var email by UsersTable.email
    var role by UsersTable.role
    var metadata by UsersTable.metadata
    var createdAt by UsersTable.createdAt
    var updatedAt by UsersTable.updatedAt

    val orders by OrderEntity referrersOn OrdersTable.userId

    fun toModel(): User = User(
        id = id.value,
        name = name,
        email = email,
        role = role,
        metadata = metadata,
        createdAt = createdAt,
        updatedAt = updatedAt,
    )
}

class OrderEntity(id: EntityID<UUID>) : UUIDEntity(id) {
    companion object : UUIDEntityClass<OrderEntity>(OrdersTable)

    var user by UserEntity referencedOn OrdersTable.userId
    var status by OrdersTable.status
    var totalAmount by OrdersTable.totalAmount
    var currency by OrdersTable.currency
    var createdAt by OrdersTable.createdAt

    val items by OrderItemEntity referrersOn OrderItemsTable.orderId
}
```

### DAO Operations

```kotlin
suspend fun findUserByEmail(email: String): User? =
    newSuspendedTransaction {
        UserEntity.find { UsersTable.email eq email }
            .firstOrNull()
            ?.toModel()
    }

suspend fun createUser(request: CreateUserRequest): User =
    newSuspendedTransaction {
        UserEntity.new {
            name = request.name
            email = request.email
            role = request.role
        }.toModel()
    }

suspend fun updateUser(id: UUID, request: UpdateUserRequest): User? =
    newSuspendedTransaction {
        UserEntity.findById(id)?.apply {
            request.name?.let { name = it }
            request.email?.let { email = it }
            updatedAt = OffsetDateTime.now(ZoneOffset.UTC)
        }?.toModel()
    }
```

## Transactions

### Suspend Transaction Support

```kotlin
// All operations in the block commit or roll back together.
// Do not wrap suspend code in runCatching: it also catches CancellationException.
suspend fun createAlice(): User =
    dbQuery {
        UserEntity.new {
            name = "Alice"
            email = "alice@example.com"
        }.toModel()
    }
```

### Money and Concurrent Updates

Atomicity is not isolation. A read-modify-write such as `from.balance -= amount` under READ COMMITTED loses updates when two transfers run concurrently (both read the same balance, both write). For balances, update atomically in SQL with a guard, or lock the rows first:

```kotlin
// AccountsTable(id, balance: long) — amounts in minor units (cents), never floating point
suspend fun transferFunds(fromId: UUID, toId: UUID, amount: Long) {
    require(amount > 0) { "amount must be positive" }
    require(fromId != toId) { "same account" }
    dbQuery {
        // Lock both rows in id order first: otherwise opposite transfers (A->B and
        // B->A) each lock their debit row, wait for the other's and deadlock (40P01).
        // Exposed re-runs the whole block on a SQLException (see Transaction Isolation).
        AccountsTable.selectAll()
            .where { AccountsTable.id inList listOf(fromId, toId) }
            .orderBy(AccountsTable.id)
            .forUpdate()
            .toList()

        // Atomic conditional debit: succeeds only if funds are sufficient
        val debited = AccountsTable.update({
            (AccountsTable.id eq fromId) and (AccountsTable.balance greaterEq amount)
        }) {
            it[AccountsTable.balance] = AccountsTable.balance - amount
        }
        if (debited == 0) throw InsufficientFundsException(fromId)

        val credited = AccountsTable.update({ AccountsTable.id eq toId }) {
            it[AccountsTable.balance] = AccountsTable.balance + amount
        }
        if (credited == 0) throw NotFoundException("Account $toId not found") // rolls back the debit
    }
}
```

Alternative: with both rows locked as above, read the balances and compute the new values in code. Either way, add a database `CHECK (balance >= 0)` as a last line of defence, record each movement in a ledger table, and make the operation idempotent (a client-supplied transfer id with a unique constraint) so retries do not apply it twice.

### Transaction Isolation

```kotlin
suspend fun readCommittedQuery(): List<User> =
    newSuspendedTransaction(Dispatchers.IO, transactionIsolation = Connection.TRANSACTION_READ_COMMITTED) {
        UserEntity.all().map { it.toModel() }
    }

suspend fun serializableOperation() {
    newSuspendedTransaction(Dispatchers.IO, transactionIsolation = Connection.TRANSACTION_SERIALIZABLE) {
        // Strictest isolation: the database may abort with a serialization failure
        // (PostgreSQL SQLSTATE 40001)
    }
}
```

A top-level `suspendTransaction` (or `newSuspendedTransaction`) already retries: on any `SQLException`, including serialization failures (40001) and deadlocks (40P01), it rolls back and re-runs the whole block, up to `maxAttempts` attempts (`DatabaseConfig.defaultMaxAttempts`, 3 by default; set `maxAttempts = 5` inside the block to override it per transaction). Because the block may run more than once, it must have no external side effects (HTTP calls, emails, queue messages): do them after the transaction commits. Retry from the caller only once Exposed has exhausted its attempts and rethrown the exception.

## Repository Pattern

### Interface Definition

```kotlin
interface UserRepository {
    suspend fun findById(id: UUID): User?
    suspend fun findByEmail(email: String): User?
    suspend fun findAll(page: Int, limit: Int): Page<User>
    suspend fun search(query: String): List<User>
    suspend fun create(request: CreateUserRequest): User
    suspend fun update(id: UUID, request: UpdateUserRequest): User?
    suspend fun delete(id: UUID): Boolean
    suspend fun count(): Long
}
```

### Exposed Implementation

```kotlin
class ExposedUserRepository(
    private val database: Database,
) : UserRepository {

    override suspend fun findById(id: UUID): User? =
        newSuspendedTransaction(Dispatchers.IO, database) {
            UsersTable.selectAll()
                .where { UsersTable.id eq id }
                .map { it.toUser() }
                .singleOrNull()
        }

    override suspend fun findByEmail(email: String): User? =
        newSuspendedTransaction(Dispatchers.IO, database) {
            UsersTable.selectAll()
                .where { UsersTable.email eq email }
                .map { it.toUser() }
                .singleOrNull()
        }

    override suspend fun findAll(page: Int, limit: Int): Page<User> {
        val safePage = page.coerceAtLeast(1)
        val safeLimit = limit.coerceIn(1, 100)
        return newSuspendedTransaction(Dispatchers.IO, database) {
            val total = UsersTable.selectAll().count()
            val data = UsersTable.selectAll()
                .orderBy(UsersTable.createdAt to SortOrder.DESC, UsersTable.id to SortOrder.DESC)
                .limit(safeLimit)
                .offset((safePage - 1).toLong() * safeLimit)
                .map { it.toUser() }
            Page(data = data, total = total, page = safePage, limit = safeLimit)
        }
    }

    override suspend fun search(query: String): List<User> =
        newSuspendedTransaction(Dispatchers.IO, database) {
            val sanitized = escapeLikePattern(query.lowercase())
            UsersTable.selectAll()
                .where {
                    (UsersTable.name.lowerCase() like "%${sanitized}%") or
                        (UsersTable.email.lowerCase() like "%${sanitized}%")
                }
                .orderBy(UsersTable.name)
                .map { it.toUser() }
        }

    override suspend fun create(request: CreateUserRequest): User =
        newSuspendedTransaction(Dispatchers.IO, database) {
            UsersTable.insert {
                it[name] = request.name
                it[email] = request.email
                it[role] = request.role
            }.resultedValues!!.first().toUser()
        }

    override suspend fun update(id: UUID, request: UpdateUserRequest): User? =
        newSuspendedTransaction(Dispatchers.IO, database) {
            val updated = UsersTable.update({ UsersTable.id eq id }) {
                request.name?.let { name -> it[UsersTable.name] = name }
                request.email?.let { email -> it[UsersTable.email] = email }
                it[updatedAt] = CurrentTimestampWithTimeZone
            }
            // Read back in THIS transaction. Calling findById() here would open a
            // second transaction (another connection) that cannot see the
            // uncommitted update.
            if (updated > 0) {
                UsersTable.selectAll().where { UsersTable.id eq id }.single().toUser()
            } else null
        }

    override suspend fun delete(id: UUID): Boolean =
        newSuspendedTransaction(Dispatchers.IO, database) {
            UsersTable.deleteWhere { UsersTable.id eq id } > 0
        }

    override suspend fun count(): Long =
        newSuspendedTransaction(Dispatchers.IO, database) {
            UsersTable.selectAll().count()
        }

    private fun ResultRow.toUser() = User(
        id = this[UsersTable.id].value,
        name = this[UsersTable.name],
        email = this[UsersTable.email],
        role = this[UsersTable.role],
        metadata = this[UsersTable.metadata],
        createdAt = this[UsersTable.createdAt],
        updatedAt = this[UsersTable.updatedAt],
    )
}
```

## JSON Columns

### JSONB with kotlinx.serialization

Prefer the official `exposed-json` module (already in the dependencies below), which provides `json<T>()` and `jsonb<T>()` columns. The hand-written column below is only for projects that cannot add that module; do not define it under the same name alongside `exposed-json`, the two `jsonb` functions clash:

```kotlin
// Custom column type for JSONB (PostgreSQL only) — only without exposed-json
inline fun <reified T : Any> Table.customJsonb(
    name: String,
    json: Json,
): Column<T> = registerColumn(name, object : ColumnType<T>() {
    override fun sqlType() = "JSONB"

    override fun valueFromDB(value: Any): T = when (value) {
        is String -> json.decodeFromString(value)
        is PGobject -> {
            val jsonString = value.value
                ?: throw IllegalArgumentException("PGobject value is null for column '$name'")
            json.decodeFromString(jsonString)
        }
        else -> throw IllegalArgumentException("Unexpected value: $value")
    }

    override fun notNullValueToDB(value: T): Any =
        PGobject().apply {
            type = "jsonb"
            this.value = json.encodeToString(value)
        }
})

// Usage in table
@Serializable
data class UserMetadata(
    val preferences: Map<String, String> = emptyMap(),
    val tags: List<String> = emptyList(),
)

object UsersTable : UUIDTable("users") {
    val metadata = customJsonb<UserMetadata>("metadata", Json.Default).nullable()
}
```

## Testing with Exposed

### Integration Tests

H2 in `MODE=PostgreSQL` is not PostgreSQL: `JSONB`, `gen_random_uuid()`, `TIMESTAMPTZ` semantics, `ON CONFLICT`, locking and LIKE escaping differ, and `SchemaUtils.create` builds a schema that can drift from the Flyway migrations used in production. The `UsersTable` above (with a `JSONB` column) does not even create on H2. Run repository tests against a real PostgreSQL in a throwaway container (Testcontainers) and create the schema with the same Flyway migrations. Never point tests at a shared or production database: the tests below delete all rows.

```kotlin
class UserRepositoryTest : FunSpec({
    lateinit var database: Database
    lateinit var repository: UserRepository

    // Disposable PostgreSQL started for this spec only
    val postgres = PostgreSQLContainer("postgres:16-alpine").apply { start() }
    afterSpec { postgres.stop() }

    beforeSpec {
        val config = DatabaseConfig(
            url = postgres.jdbcUrl,
            username = postgres.username,
            password = postgres.password,
        )
        runMigrations(config)            // same schema as production
        database = DatabaseFactory.create(config)
        repository = ExposedUserRepository(database)
    }

    beforeTest {
        transaction(database) {
            UsersTable.deleteAll()
        }
    }

    test("create and find user") {
        val user = repository.create(CreateUserRequest("Alice", "alice@example.com"))

        user.name shouldBe "Alice"
        user.email shouldBe "alice@example.com"

        val found = repository.findById(user.id)
        found shouldBe user
    }

    test("findByEmail returns null for unknown email") {
        val result = repository.findByEmail("unknown@example.com")
        result.shouldBeNull()
    }

    test("pagination works correctly") {
        repeat(25) { i ->
            repository.create(CreateUserRequest("User $i", "user$i@example.com"))
        }

        val page1 = repository.findAll(page = 1, limit = 10)
        page1.data shouldHaveSize 10
        page1.total shouldBe 25
        page1.hasNext shouldBe true

        val page3 = repository.findAll(page = 3, limit = 10)
        page3.data shouldHaveSize 5
        page3.hasNext shouldBe false
    }
})
```

## Gradle Dependencies

```kotlin
// build.gradle.kts
dependencies {
    // Exposed
    implementation("org.jetbrains.exposed:exposed-core:1.0.0")
    implementation("org.jetbrains.exposed:exposed-dao:1.0.0")
    implementation("org.jetbrains.exposed:exposed-jdbc:1.0.0")
    implementation("org.jetbrains.exposed:exposed-kotlin-datetime:1.0.0")
    implementation("org.jetbrains.exposed:exposed-json:1.0.0")

    // Database driver
    implementation("org.postgresql:postgresql:42.7.5")

    // Connection pooling
    implementation("com.zaxxer:HikariCP:6.2.1")

    // Migrations
    implementation("org.flywaydb:flyway-core:10.22.0")
    implementation("org.flywaydb:flyway-database-postgresql:10.22.0")

    // Testing
    testImplementation("org.testcontainers:postgresql:1.21.4") // 1.21.4+: older 1.x fail on Docker Engine 29
}
```

## Quick Reference: Exposed Patterns

| Pattern | Description |
|---------|-------------|
| `object Table : UUIDTable("name")` | Define table with UUID primary key |
| `withContext(Dispatchers.IO) { suspendTransaction { } }` | Suspend transaction block on the IO dispatcher |
| `Table.selectAll().where { }` | Query with conditions |
| `Table.insertAndGetId { }` | Insert and return generated ID |
| `Table.update({ condition }) { }` | Update matching rows |
| `Table.deleteWhere { }` | Delete matching rows |
| `Table.batchInsert(items) { }` | Efficient bulk insert |
| `innerJoin` / `leftJoin` | Join tables |
| `orderBy` / `limit` / `offset` | Sort and paginate |
| `count()` / `sum()` / `avg()` | Aggregation functions |

**Remember**: Use the DSL style for simple queries and the DAO style when you need entity lifecycle management. From coroutines, run transactions with `suspendTransaction` inside `withContext(Dispatchers.IO)`, keep a whole unit of work inside one transaction, wrap database operations behind a repository interface, and test against the production database engine.
