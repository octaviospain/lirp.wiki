# SQL Persistence

lirp provides SQL-backed repositories via the `lirp-sql` module, built on JetBrains Exposed and HikariCP. `SqlRepository` extends `PersistentRepositoryBase` with a queue-based write pipeline: CRUD operations and entity mutations update in-memory state immediately (optimistic reads) and enqueue `PendingOp` entries. A sliding-window debounce collapses the queue and writes all pending operations to the database in a single transaction.

This page is the operational guide — dependencies, entity setup, repository construction, CRUD, events, optimistic locking, lifecycle, and dialect support. Two companion pages cover the mapping and schema surface in depth:

## Mapping reference

How Kotlin types become columns — supported column types, exclusion/deferral, custom `ColumnConverter`s, `@Embeddable` value objects, `@ElementCollection`, `@PersistenceCreator`, `@Indexed`, and per-dialect UUID storage — lives in **[SQL Mappings](SQL-Mappings)**.

## Schema & relationships

Auto table creation, `@ToOneAggregate` foreign keys and `@ToManyAggregates` junction tables, the `SqlTableDef` capability interfaces, and relationship-level dialect notes live in **[SQL Schema and Relationships](SQL-Schema-and-Relationships)**.

> On this page:
> - [Dependencies](#dependencies)
> - [Entity Setup](#entity-setup)
> - [Repository Configuration](#repository-configuration)
> - [CRUD Operations](#crud-operations)
> - [Event Subscriptions](#event-subscriptions)
> - [Optimistic Locking](#optimistic-locking)
> - [Lifecycle](#lifecycle)
> - [Dialect Support](#dialect-support)
>
> Related pages: [SQL Mappings](SQL-Mappings) · [SQL Schema and Relationships](SQL-Schema-and-Relationships) · [Persistence](Persistence) · [Transactional Boundaries](Transactional-Boundaries)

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
| `@PersistenceProperty` | Property | Configures column name, length, precision, scale, SQL type override, or [custom converter](SQL-Mappings#custom-column-converters). |
| `@PersistenceIgnore` | Property | Excludes the property from KSP-generated table descriptors. See [Column exclusion and deferral](SQL-Mappings#column-exclusion-and-deferral). |
| `@Transient` | Property | A `kotlin.jvm.Transient` or `kotlinx.serialization.Transient` annotation also excludes the property — JSON-only mirrors and lazy caches never become SQL columns. |
| `@Embeddable` | Class | Marks a `data class` as a [value object flattened](SQL-Mappings#embeddable-value-objects) into prefixed columns of its containing entity's table. |
| `@Embedded(prefix)` | Constructor `val`/`var`, or body-declared reactive property | Marks the embedding point for an `@Embeddable` value object. Default prefix is the property name in snake_case + `_`. |
| `@ElementCollection(elementConverter)` | Property | Persists a `List<E>` or `Set<E>` of [value elements](SQL-Mappings#element-collections) as a single JSON-array `TEXT` column. |
| `@PersistenceCreator` | Companion function / secondary constructor | Redirects the generated `fromRow` to a [custom factory](SQL-Mappings#persistencecreator) instead of the primary constructor. |
| `@Indexed` | Property | Maintains a [secondary index](SQL-Mappings#indexed) for O(1)/O(log N) lookups via `findByIndex`. |

All annotations use `AnnotationRetention.BINARY` — stored in the class file for KSP, invisible to Java runtime reflection.

### Generated Table Descriptors

KSP generates `{ClassName}_LirpTableDef` for each annotated entity. The generated object contains:

- `tableName: String` — resolved table name (explicit or snake_case convention)
- `columns: List<ColumnDef>` — one entry per included property

The full type-to-column mapping table is documented in [SQL Mappings → Supported Column Types](SQL-Mappings#supported-column-types).

### Convention Defaults

| Property | Default rule |
|----------|-------------|
| Table name | snake_case of class name. `ProductItem` → `product_item`. |
| Column name | snake_case of property name. `createdAt` → `created_at`. |
| Primary key | Property named `id` with a backing field is marked `primaryKey = true`. |
| String type | No `length` → `TextType`; `length = N` → `VarcharType(N)`. |
| Nullability | Inferred from Kotlin type: `String?` → `nullable = true`, `String` → `nullable = false`. |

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

`SqlRepository` exposes exactly two public constructors:

- `SqlRepository(dataSource: DataSource, tableDef: SqlTableDef<R>, loadOnInit: Boolean = true, onError: LirpErrorHandler? = null)` — the repository borrows a caller-owned `DataSource` and never closes it.
- `SqlRepository(jdbcUrl: String, tableDef: SqlTableDef<R>, poolSize: Int = 10, schema: String? = null, loadOnInit: Boolean = true, onError: LirpErrorHandler? = null)` — the repository builds and owns a HikariCP pool, closing it on `close()`.

Both accept an optional trailing `onError: LirpErrorHandler?` (default `null`). It is a notify-only handler invoked — after the framework logs — when an async failure (such as a debounced flush) would otherwise be swallowed inside a coroutine; with `null` the behavior is log-only. See [Async Error Handler](Persistence#async-error-handler-onerror) for the full contract, the `LirpErrorContext` payload, and the per-subscription `subscribeAsync(action, onError)` variant.

```kotlin
val repo = SqlRepository<Int, Product>(
    dataSource,
    Product_LirpTableDef,
    onError = LirpErrorHandler { throwable, ctx ->
        log.warn(throwable) { "${ctx.operation} failed for ${ctx.repository}" }
    }
)
```

There is **no** constructor that takes `username` / `password` (or a `LirpContext`) directly. To inject credentials, build the `DataSource` yourself and pass it to the first constructor.

### Credential handling

JDBC URLs are secrets-bearing. Treat them like passwords, not like configuration.

1. **Never log a raw JDBC URL in production.** Passwords commonly appear in:
   - the userinfo segment, e.g. `jdbc:postgresql://user:pwd@host:5432/db`;
   - query parameters, e.g. `?password=...` (PostgreSQL, MySQL, MariaDB, SQLite URI form);
   - H2 semicolon properties, e.g. `;PASSWORD=...`.

   JDBC URLs are routinely held in connection-pool metrics labels, HikariCP DEBUG logs, and
   exception stack traces. All of these must be sanitised before being forwarded off-host
   (centralised log aggregation, error-tracking SaaS, support bundles).

2. **Inject credentials via environment variables.** Recommended variable names:

   - `JDBC_URL` — the dialect-specific URL with **no** embedded password.
   - `DB_USER` — the username.
   - `DB_PASSWORD` — the password.

   Build a `HikariDataSource` with the credentials kept off the URL string, then pass that
   `DataSource` to the `SqlRepository(dataSource, tableDef)` constructor:

   ```kotlin
   import com.zaxxer.hikari.HikariConfig
   import com.zaxxer.hikari.HikariDataSource

   val dataSource = HikariDataSource(HikariConfig().apply {
       jdbcUrl = System.getenv("JDBC_URL") ?: error("JDBC_URL not set")
       username = System.getenv("DB_USER")
       password = System.getenv("DB_PASSWORD")
       maximumPoolSize = 10
   })

   val repo = SqlRepository<Int, Album>(dataSource, Album_LirpTableDef)
   // Caller owns the pool — dataSource.close() once the repository is closed
   ```

   `HikariConfig.username` / `password` are bound on the pooled connections, so the secret never
   appears in the URL string literal, in source control, or in pool metrics derived from the URL.

3. **Sanitise any diagnostic logging that must include the URL.** Route it through
   `net.transgressoft.lirp.persistence.sql.ConnectionUrlSanitizer.sanitize(url)`. The utility
   masks the password value with `****` across every dialect LIRP supports (PostgreSQL, MySQL,
   MariaDB, SQLite, H2) and preserves everything else byte-for-byte so the URL remains useful
   for diagnosis:

   ```kotlin
   import net.transgressoft.lirp.persistence.sql.ConnectionUrlSanitizer

   logger.info { "Connecting to ${ConnectionUrlSanitizer.sanitize(jdbcUrl)}" }
   ```

   The sanitizer handles userinfo, query-string `password=`, and H2 `;PASSWORD=` surfaces
   (case-insensitive); URL-encoded password values are replaced wholesale. Malformed input is
   returned verbatim — the utility never throws.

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

Write batching, operation collapse, and debounce timing are backend-agnostic — see [Persistence → Write Pipeline](Persistence#write-pipeline).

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

---

## Optimistic Locking

![Optimistic-lock conflict recovery](./images/optimistic-lock-conflict.svg)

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

Auto table creation and the schema it produces are covered in [SQL Schema and Relationships → Auto Table Creation](SQL-Schema-and-Relationships#auto-table-creation).

---

## Dialect Support

`SqlRepository` uses JetBrains Exposed's built-in dialect handling. Exposed auto-detects the dialect from the JDBC DataSource metadata — no LIRP-side dialect configuration required.

| Dialect | Status | JDBC Driver |
|---------|--------|-------------|
| PostgreSQL | Supported | `org.postgresql:postgresql` |
| MySQL | Supported | `com.mysql:mysql-connector-j` |
| MariaDB | Supported | `org.mariadb.jdbc:mariadb-java-client` |
| SQLite | Supported | `org.xerial:sqlite-jdbc` (see [Desktop & Embedded Setup](Desktop-Embedded-Setup)) |
| MS SQL Server | Untested | — |
| Oracle | Untested | — |

Relationship-level dialect caveats (FK installation, SQLite per-connection `PRAGMA foreign_keys`) are documented in [SQL Schema and Relationships → Dialect Notes](SQL-Schema-and-Relationships#dialect-notes).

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

**Previous: [Persistence](Persistence) | Next: [JSON Persistence](JSON-Persistence)**

See also: [SQL Mappings](SQL-Mappings) · [SQL Schema and Relationships](SQL-Schema-and-Relationships) · [Transactional Boundaries](Transactional-Boundaries)
