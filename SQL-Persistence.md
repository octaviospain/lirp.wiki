# SQL Persistence

lirp provides SQL-backed repositories via the `lirp-sql` module, built on JetBrains Exposed and HikariCP. `SqlRepository` extends `PersistentRepositoryBase` with a queue-based write pipeline: CRUD operations and entity mutations update in-memory state immediately (optimistic reads) and enqueue `PendingOp` entries. A sliding-window debounce collapses the queue and writes all pending operations to the database in a single transaction.

---

## Dependencies

```kotlin
dependencies {
    implementation("net.transgressoft:lirp-api:<version>")
    implementation("net.transgressoft:lirp-core:<version>")
    implementation("net.transgressoft:lirp-sql:<version>")
    ksp("net.transgressoft:lirp-ksp:<version>")

    // Your JDBC driver
    runtimeOnly("org.postgresql:postgresql:<version>")
}
```

### External Consumer Setup (Gradle)

When using lirp from an external project (not a monorepo), apply the `net.transgressoft.lirp.sql`
Gradle plugin to enable automatic `SqlTableDef` generation without any manual configuration.

Since the plugin is published to Maven Central (not the Gradle Plugin Portal), add `mavenCentral()`
to `pluginManagement` repositories in your `settings.gradle`:

```groovy
// settings.gradle
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

Then apply the plugin in your `build.gradle`:

```groovy
plugins {
    id 'org.jetbrains.kotlin.jvm' version 'X.Y.Z'
    id 'com.google.devtools.ksp' version 'X.Y.Z'
    id 'net.transgressoft.lirp.sql' version 'X.Y.Z'
}

dependencies {
    implementation 'net.transgressoft:lirp-sql:X.Y.Z'
    ksp 'net.transgressoft:lirp-ksp:X.Y.Z'
}
```

The plugin detects `lirp-sql` in your `implementation`, `api`, `compileOnly`, or `compileOnlyApi`
dependencies and automatically adds it to the `ksp` configuration. This makes the KSP resolver
find `SqlTableDef` at compile time, enabling SQL-aware table definition generation. No manual
`ksp { arg(...) }` configuration is needed.

### How Detection Works

`TableDefProcessor` uses `resolver.getClassDeclarationByName` to check if `SqlTableDef` is on
the KSP resolver's classpath:

- **Monorepo / multi-module:** The resolver finds `SqlTableDef` because `lirp-sql` is a project dependency within the same build.
- **External consumers:** The `net.transgressoft.lirp.sql` Gradle plugin adds `lirp-sql` to the `ksp` configuration, making the resolver find it.
- **Not detected:** An info-level diagnostic is logged and `LirpTableDef` (descriptor-only, without `fromRow`/`toParams`) is generated instead.

### Maven Consumers

Maven users must manually add `lirp-sql` as a processor dependency in the KSP Maven plugin
configuration so the KSP resolver can discover `SqlTableDef` on its classpath:

```xml
<plugin>
    <groupId>com.google.devtools.ksp</groupId>
    <artifactId>symbol-processing-maven-plugin</artifactId>
    <version>X.Y.Z</version>
    <configuration>
        <processorDependencies>
            <dependency>
                <groupId>net.transgressoft</groupId>
                <artifactId>lirp-ksp</artifactId>
                <version>X.Y.Z</version>
            </dependency>
            <dependency>
                <groupId>net.transgressoft</groupId>
                <artifactId>lirp-sql</artifactId>
                <version>X.Y.Z</version>
            </dependency>
        </processorDependencies>
    </configuration>
</plugin>
```

The Gradle plugin is not available for Maven. The `processorDependencies` block places `lirp-sql`
on the KSP processor classpath, which is what allows `resolver.getClassDeclarationByName()` to
find `SqlTableDef` and generate SQL-aware table definitions.

---

## Entity Setup

Define a reactive entity with persistence annotations. KSP generates `Product_LirpTableDef` at compile time.

Minimal example — convention-over-config:

```kotlin
@PersistenceMapping
data class Product(
    override val id: Int,
    var name: String,
    initialPrice: Double = 0.0
) : ReactiveEntityBase<Int, Product>() {
    var price: Double by reactiveProperty(initialPrice)
    override val uniqueId = "product-$id"
    override fun clone() = Product(id, name, price)
}
```

Annotated example with customization:

```kotlin
@PersistenceMapping(name = "catalog_products")
data class CatalogProduct(
    override val id: Int,
    @PersistenceProperty(name = "full_name", length = 255) val name: String,
    @PersistenceProperty(precision = 10, scale = 2) val price: BigDecimal,
    @PersistenceIgnore val displayLabel: String = ""
) : ReactiveEntityBase<Int, CatalogProduct>() {
    override val uniqueId = "catalog-$id"
    override fun clone() = copy()
}
```

### Annotations

| Annotation | Placed on | Purpose |
|------------|-----------|---------|
| `@PersistenceMapping` | Class | Declares the persistence target (table name). When `name` is empty, KSP derives snake_case from class name. |
| `@PersistenceProperty` | Property | Configures column name, length, precision, scale, or SQL type override. |
| `@PersistenceIgnore` | Property | Excludes the property from KSP-generated table descriptors. |

All three annotations use `AnnotationRetention.BINARY` — stored in the class file for KSP, invisible to Java runtime reflection.

### Generated Table Descriptors

KSP generates `{ClassName}_LirpTableDef` for each annotated entity. The generated object contains:

- `tableName: String` — resolved table name (explicit or snake_case convention)
- `columns: List<ColumnDef>` — one entry per included property

### Convention Defaults

| Property | Default rule |
|----------|-------------|
| Table name | snake_case of class name. `ProductItem` → `product_item`. |
| Column name | snake_case of property name. `createdAt` → `created_at`. |
| Primary key | Property named `id` with a backing field is marked `primaryKey = true`. |
| String type | No `length` → `TextType`; `length = N` → `VarcharType(N)`. |
| Nullability | Inferred from Kotlin type: `String?` → `nullable = true`, `String` → `nullable = false`. |

### Supported Column Types

| Kotlin type | ColumnType |
|------------|------------|
| `Int` | `ColumnType.IntType` |
| `Long` | `ColumnType.LongType` |
| `String` (no length) | `ColumnType.TextType` |
| `String` (with `@PersistenceProperty(length = N)`) | `ColumnType.VarcharType(N)` |
| `Boolean` | `ColumnType.BooleanType` |
| `Double` | `ColumnType.DoubleType` |
| `Float` | `ColumnType.FloatType` |
| `java.util.UUID` | `ColumnType.UuidType` |
| `java.time.LocalDate` | `ColumnType.DateType` |
| `java.time.LocalDateTime` | `ColumnType.DateTimeType` |
| `java.math.BigDecimal` | `ColumnType.DecimalType(precision, scale)` |
| Any `enum class` | `ColumnType.EnumType(fqn)` |

Properties with types outside this list trigger a KSP error at compile time — no silent schema mismatches at runtime.

> Declaring an entity with `UUID` as its ID type, and the trade-offs vs `Int`/`Long`, are covered in [Core Concepts — Entity ID Types](Core-Concepts#entity-id-types).

---

## Repository Configuration

### User-provided DataSource

```kotlin
val dataSource = HikariDataSource(HikariConfig().apply {
    jdbcUrl = "jdbc:postgresql://localhost:5432/mydb"
    maximumPoolSize = 10
})

val repo = SqlRepository<Int, Product>(dataSource, Product_LirpTableDef)
// Caller owns the DataSource; repo.close() does NOT close the pool
```

### JDBC URL constructor (repository-owned pool)

```kotlin
val repo = SqlRepository<Int, Product>(
    jdbcUrl = "jdbc:postgresql://localhost:5432/mydb",
    tableDef = Product_LirpTableDef,
    poolSize = 10,
    schema = "public"  // optional
)
// HikariCP pool created and owned by the repository; closed on repo.close()
```

---

## CRUD Operations

```kotlin
val product = Product(1, "Widget", 29.99)
repo.add(product)           // in-memory add + PendingInsert enqueued; CrudEvent.CREATE emitted

product.price = 39.99       // in-memory update + PendingUpdate enqueued; CrudEvent.UPDATE emitted

repo.remove(product)        // in-memory remove + PendingDelete enqueued; CrudEvent.DELETE emitted

repo.clear()                // in-memory clear + PendingClear enqueued; CrudEvent.DELETE emitted
```

All operations emit `CrudEvent` to subscribers immediately at enqueue time — **before** the SQL write. Reads always return the latest in-memory state regardless of pending DB writes.

SQL writes are batched by the debounce pipeline (see [Performance: Batching & Debounce](#performance-batching--debounce) below).

---

## Event Subscriptions

`SqlRepository` is an event publisher. Subscribe to CRUD events:

```kotlin
repo.subscribe { event ->
    println("${event.type}: ${event.entities.values}")
}

// Or filter by event type
repo.subscribe(CrudEvent.Type.CREATE) { event ->
    println("Created: ${event.entities.values}")
}
```

Entity-level mutation subscriptions also work — `PersistentRepositoryBase` auto-subscribes each entity on `add()` and enqueues a `PendingUpdate` on property changes, which triggers a SQL UPDATE in the next debounce flush.

### Optimistic Locking

Annotate a `Long` reactive property with `@Version` to enable optimistic locking for the entity:

```kotlin
import net.transgressoft.lirp.persistence.Version

class Order(override val id: Int) : ReactiveEntityBase<Int, Order>() {
    var status: String by reactiveProperty("PENDING")
    @Version var version: Long by reactiveProperty(0L)
    override val uniqueId: String get() = "order-$id"
    override fun clone() = Order(id).also { it.withEventsDisabled { it.status = status; it.version = version } }
}
```

**SQL-level mechanism.** Every `UPDATE` and `DELETE` on a versioned entity becomes
`... WHERE id = ? AND version = ?`. Zero rows affected indicates a concurrent writer
modified the row since the in-memory snapshot was taken. The library:

1. Re-SELECTs the canonical row from the database.
2. Applies the canonical state to the in-memory entity instance via the KSP-generated
   `applyRow` method, wrapped in `entity.withEventsDisabled { ... }`.
3. Emits `StandardCrudEvent.Conflict(oldEntity, newEntity, expectedVersion, actualVersion)`.

Consumers subscribe to the `Conflict` event to react:

```kotlin
repo.subscribe { event ->
    if (event is StandardCrudEvent.Conflict<Int, Order>) {
        // event.entities.values.single()    — canonical state (already swapped in-memory)
        // event.oldEntities.values.single() — the local state that lost the race
        // event.expectedVersion, event.actualVersion
    }
}
```

`OptimisticLockException` is caught internally; consumers never see it synchronously. The
`Conflict` event is the sole channel.

See [Transactional Boundaries](Transactional-Boundaries) for the full transactional model,
non-guarantees, and a saga/compensation example.

---

## Auto Table Creation

On initialization, `SqlRepository` calls `SchemaUtils.create(table)` — the table is created if it does not exist. This is idempotent (no-op if the table already exists).

---

## Lifecycle

```kotlin
val repo = SqlRepository<Int, Product>(dataSource, Product_LirpTableDef)

// 1. Table auto-created (if not exists)
// 2. Existing rows loaded into in-memory state via addToMemoryOnly()
//    (bypasses the pending-ops queue — loaded rows are already persisted)
// 3. Entity mutation subscriptions activated

repo.add(product)
// ... use repository ...

repo.close()
// 1. closed flag set — blocks new CRUD operations
// 2. Pending debounce/max-delay jobs cancelled
// 3. Synchronous final flush — all pending ops written to DB (serialized with
//    any in-flight debounce flush via ReentrantLock)
// 4. Entity mutation subscriptions cancelled
// 5. Publisher closed, repository deregistered from LirpContext
// 6. If repository owns the DataSource (JDBC URL constructor), HikariCP pool shut down
//    (in a finally block — always executes even if flush fails)
// After close(), all mutating operations throw IllegalStateException
// If the final flush fails, close() propagates the exception after cleanup
```

---

## Performance: Batching & Debounce

`SqlRepository` (and `JsonFileRepository`) share a queue-based write pipeline in `PersistentRepositoryBase` that collapses and batches operations before hitting the database. The pipeline is designed to minimize the number of SQL round-trips while keeping in-memory state authoritative for reads.

### Architecture Overview

![PersistentRepositoryBase Architecture](./images/persistent-repository-architecture.svg)

### Operation Queue

Every CRUD operation or entity mutation enqueues a `PendingOp` into a `ConcurrentLinkedQueue`. The in-memory state (`entitiesById` map, secondary indexes) is updated **immediately** — the queue only tracks what needs to be written to the backing store.

| Operation | Enqueued as | In-memory effect |
|-----------|-------------|------------------|
| `add(entity)` | `PendingInsert(entity)` | Inserted into map + indexes |
| `remove(entity)` | `PendingDelete(entity.id)` | Removed from map + indexes |
| `removeAll(entities)` | `PendingBatchDelete(ids)` | Removed from map + indexes |
| `clear()` | `PendingClear` | Map + indexes cleared |
| property mutation | `PendingUpdate(entity)` | Property already changed in-place |

### Collapse Algorithm

Before each flush, the raw operation queue is **collapsed** into the minimal set of writes. The algorithm uses a `LinkedHashMap<K, CollapseEntry>` keyed by entity ID to fold operations:

![Operation Collapse Algorithm](./images/operation-collapse.svg)

#### Collapse Rules

| Sequence | Result | Rationale |
|----------|--------|-----------|
| Insert + Update | Insert (latest state) | Entity was never persisted; insert the final version |
| Insert + Delete | no-op (entry removed) | Entity created and destroyed before flush — nothing to write |
| Insert + Delete + Insert | Insert (latest) | ID reuse: the final insert is what matters |
| Multiple Updates | single Update (latest state) | Only the most recent state needs to be persisted |
| Update + Delete | Delete | Entity is being removed; the update is irrelevant |
| Delete + Update (same ID) | Delete | Once staged for deletion, subsequent updates are ignored |
| Multiple Inserts (distinct IDs) | `PendingBatchInsert` | Batched for a single `batchInsert` SQL call |
| Multiple Deletes (distinct IDs) | `PendingBatchDelete` | Batched into individual `deleteWhere` calls in one transaction |
| `PendingClear` | Wipes accumulator; post-clear ops kept | The clear cancels all prior state; only ops after the clear matter |

#### Clear Handling

`PendingClear` receives special treatment. When encountered, it wipes the accumulator entirely (all prior per-entity state is discarded). Operations that follow the clear build fresh state on top of it. A `hadClear` flag ensures the clear is always emitted in the result, even if post-clear operations follow:

![Clear Handling](./images/clear-handling.svg)

#### Output Ordering

The collapsed result is always ordered: **Clear** (if any) → **Inserts** → **Updates** → **Deletes**. This ordering ensures that `SqlRepository.writePending()` can execute the operations in a single transaction without constraint violations (deletes before inserts could violate foreign keys; clear before inserts ensures a clean slate).

### Debounce Timing

The flush is driven by two cooperating coroutines on `ReactiveScope.ioScope` (Dispatchers.IO):

![Debounce Timing](./images/debounce-timing.svg)

- **Debounce window** (`debounceMillis`, default 100 ms): A sliding-window timer that resets on every enqueue. The flush fires only after the configured period of **inactivity** — meaning rapid mutations are batched into a single write.
- **Max-delay cap** (`maxDelayMillis`, default 1000 ms): A one-shot timer launched on the first enqueue of each mutation window. It fires unconditionally after the configured interval, even if mutations are still arriving. This prevents starvation under continuous high-frequency mutations.

**Scenario 1: Burst followed by inactivity (debounce fires)**

![Debounce Scenario: Burst](./images/debounce-scenario-burst.svg)

**Scenario 2: Continuous mutations (maxDelay fires)**

![Debounce Scenario: Continuous](./images/debounce-scenario-continuous.svg)

### Batch SQL

`SqlRepository.writePending()` executes all collapsed operations in a **single `transaction {}`**:

| Collapsed Op | SQL Statement |
|-------------|---------------|
| `PendingInsert` | `table.insert { ... }` |
| `PendingBatchInsert` | `table.batchInsert(entities)` (guarded for empty list) |
| `PendingUpdate` | `table.update({ pk.eq(id) }) { ... }` |
| `PendingDelete` | `table.deleteWhere { pk.eq(id) }` |
| `PendingBatchDelete` | Individual `deleteWhere` per ID in the same transaction |
| `PendingClear` | `table.deleteAll()` |

The primary key column is resolved once at construction time and cached, avoiding repeated column lookups on every flush.

### Flush Semantics and Error Recovery

The entire collapsed list executes as an all-or-nothing transaction. A `ReentrantLock` (`flushLock`) serializes concurrent flush calls, ensuring `close()`'s final flush waits for any in-flight debounce flush to complete before draining the queue.

![Flush Error Recovery](./images/flush-error-recovery.svg)

On failure:
1. Any ops that arrived during the failed `writePending()` call are drained from the queue.
2. The original (pre-collapse) snapshot is **prepended** before the newly arrived ops, preserving chronological order.
3. A new debounce cycle is scheduled to retry (skipped if the repository is closing).
4. The exception is re-thrown so callers (`close()`) can observe the failure.

### close() Guarantee

Calling `close()` performs a **synchronous final flush**:

1. `closed` flag is set (blocks new enqueues from CRUD callers).
2. Pending debounce and max-delay timers are cancelled.
3. `flush()` is called synchronously — it acquires `flushLock`, waits for any in-flight debounce flush, then drains and writes remaining ops.
4. All entity mutation subscriptions are cancelled.
5. The publisher is closed and the repository is deregistered from the `LirpContext`.

If the final flush fails, `close()` still completes cleanup (steps 4-5) but **propagates the exception** to the caller, signaling potential data loss. This avoids silent failures where `close()` returns successfully despite the last write being dropped.

### Thread Safety

The write pipeline is designed for concurrent access from multiple threads:

| Component | Mechanism | Guarantee |
|-----------|-----------|-----------|
| `entitiesById` | `ConcurrentHashMap` | Lock-free reads; atomic putIfAbsent/remove |
| `pendingOps` queue | `ConcurrentLinkedQueue` | Lock-free enqueue/dequeue |
| `flush()` | `ReentrantLock` (`flushLock`) | At most one flush at a time; close() serialized with debounce |
| `dirty` flag | `AtomicBoolean` | CAS-based set/reset, no lost updates |
| `closed` flag | `@Volatile` | Visibility across threads; set once in close() |
| `debounceJob` / `maxDelayJob` | `@Volatile` references | Visibility across threads; null-check race on `maxDelayJob` is harmless (duplicate flush drains empty queue) |
| `jsonFile` setter | Acquires `flushLock` | Serialized with debounce flushes; prevents overlapping file writes |

**Concurrency model:** CRUD callers and mutation callbacks run on arbitrary threads. They update in-memory state synchronously and enqueue ops lock-free. The debounce coroutines run on `Dispatchers.IO` and acquire `flushLock` before draining the queue. This means reads are never blocked by writes, and writes are serialized to prevent queue corruption.

### SqlRepository vs JsonFileRepository

Both share `PersistentRepositoryBase`'s debounce pipeline, but they implement `writePending()` differently:

| Aspect | SqlRepository | JsonFileRepository |
|--------|---------------|-------------------|
| Write strategy | Incremental: executes only the collapsed ops as SQL statements | Full rewrite: serializes entire `entitiesById` map to JSON |
| Ops parameter | Used: each `PendingOp` maps to a SQL statement | Ignored: the ops triggered the flush, but the file is always rewritten from memory |
| Transaction scope | Single Exposed `transaction {}` wrapping all ops | Single `File.writeText()` call |
| Failure signal | Exception from Exposed propagates to `flush()` | `performSerialization()` returns the error; `writePending()` re-throws |
| `jsonFile` setter | N/A | Acquires `flushLock` and serializes directly (outside the queue) |
| `maxDelayMillis` | Default: 1000 ms | Derived from `serializationDelay` via `coerceAtLeast(1000L)` |

---

## Dialect Support

`SqlRepository` uses JetBrains Exposed's built-in dialect handling. Exposed auto-detects the dialect from the JDBC DataSource metadata — no LIRP-side dialect configuration required.

| Dialect | Status | JDBC Driver |
|---------|--------|-------------|
| PostgreSQL | Supported | `org.postgresql:postgresql` |
| MySQL | Supported | `com.mysql:mysql-connector-j` |
| MariaDB | Supported | `org.mariadb.jdbc:mariadb-java-client` |
| MS SQL Server | Planned | — |
| Oracle | Planned | — |

### MySQL & MariaDB Configuration

MySQL and MariaDB work out of the box with `SqlRepository` — Exposed auto-detects the dialect from the JDBC DataSource metadata. Add the appropriate driver dependency and configure HikariCP:

**MySQL 8.0:**

```kotlin
// build.gradle
runtimeOnly("com.mysql:mysql-connector-j:9.3.0")
```

```kotlin
val dataSource = HikariDataSource(HikariConfig().apply {
    jdbcUrl = "jdbc:mysql://localhost:3306/mydb?useSSL=false&allowPublicKeyRetrieval=true"
    username = "root"
    password = "secret"
    maximumPoolSize = 10
})
val repo = SqlRepository(dataSource, MyEntityTableDef)
```

> `useSSL=false` and `allowPublicKeyRetrieval=true` are commonly needed for local development. In production, configure SSL appropriately.

**MariaDB 11:**

```kotlin
// build.gradle
runtimeOnly("org.mariadb.jdbc:mariadb-java-client:3.5.7")
```

```kotlin
val dataSource = HikariDataSource(HikariConfig().apply {
    jdbcUrl = "jdbc:mariadb://localhost:3306/mydb"
    username = "root"
    password = "secret"
    maximumPoolSize = 10
})
val repo = SqlRepository(dataSource, MyEntityTableDef)
```

> MariaDB uses the `jdbc:mariadb://` URL scheme. Exposed detects `MariaDBDialect` automatically — distinct from `MysqlDialect`.

---

## Architecture

![SQL Architecture](./images/sql-architecture.svg)

`SqlTableDef` adds `fromRow()` and `toParams()` to the persistence-agnostic `LirpTableDef` descriptor. These are generated by KSP when `lirp-sql` is on the classpath.

`ExposedTableInterpreter` reads the `LirpTableDef` descriptor and builds a live Exposed `Table` with all columns and primary key configured. The resulting `ExposedTable` provides column-by-name lookups for `fromRow`/`toParams` operations.

`PersistentRepositoryBase` owns the pending-ops queue, debounce scheduling, and flush orchestration. `SqlRepository` implements only `writePending(ops)` — it maps the collapsed `PendingOp` list to Exposed JDBC statements inside a single `transaction {}`.

---

**Previous: [Persistence](Persistence) | Next: [JSON Persistence](JSON-Persistence)**
