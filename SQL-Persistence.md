# SQL Persistence

lirp provides SQL-backed repositories via the `lirp-sql` module, built on JetBrains Exposed and HikariCP. `SqlRepository` extends `PersistentRepositoryBase` with SQL-first write semantics — every CRUD operation performs the corresponding SQL statement synchronously before updating in-memory state.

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
repo.add(product)           // SQL INSERT, then in-memory add

product.price = 39.99       // SQL UPDATE triggered by mutation subscription

repo.remove(product)        // SQL DELETE by PK, then in-memory remove

repo.clear()                // SQL DELETE ALL, then clear in-memory
```

All operations emit `CrudEvent` to subscribers (CREATE, UPDATE, DELETE).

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

Entity-level mutation subscriptions also work — `PersistentRepositoryBase` auto-subscribes each entity on `add()` and triggers `flush()` (SQL UPDATE) on property changes.

---

## Auto Table Creation

On initialization, `SqlRepository` calls `SchemaUtils.createMissingTablesAndColumns()` — the table is created if it does not exist, and missing columns are added if the entity definition has evolved. This is idempotent.

---

## Lifecycle

```kotlin
val repo = SqlRepository<Int, Product>(dataSource, Product_LirpTableDef)

// 1. Table auto-created (if not exists)
// 2. Existing rows loaded into in-memory state
// 3. Entity mutation subscriptions activated

repo.add(product)
// ... use repository ...

repo.close()
// Subscriptions cancelled, closed flag set
// If repository owns the DataSource (JDBC URL constructor), pool is shut down
// After close(), all mutating operations throw IllegalStateException
```

---

## Dialect Support

`SqlRepository` uses JetBrains Exposed's built-in dialect handling. Exposed auto-detects the dialect from the JDBC DataSource metadata — no LIRP-side dialect configuration required.

| Dialect | Status | JDBC Driver |
|---------|--------|-------------|
| PostgreSQL | Supported | `org.postgresql:postgresql` |
| MySQL | Supported | `com.mysql:mysql-connector-j` |
| MariaDB | Supported | `org.mariadb.jdbc:mariadb-java-client` |
| H2 (testing) | Supported | `com.h2database:h2` |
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
runtimeOnly("org.mariadb.jdbc:mariadb-java-client:3.6.3")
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

```
SqlRepository<K, R>
  extends PersistentRepositoryBase<K, R>
    extends VolatileRepository<K, R>

SqlTableDef<E>                    -- entity-row mapping (KSP-generated)
  extends LirpTableDef<E>         -- persistence-agnostic descriptor (lirp-api)

ExposedTableInterpreter           -- converts LirpTableDef -> Exposed Table
ExposedTable                      -- wraps Table + column-by-name index
```

`SqlTableDef` adds `fromRow()` and `toParams()` to the persistence-agnostic `LirpTableDef` descriptor. These are generated by KSP when `lirp-sql` is on the classpath.

`ExposedTableInterpreter` reads the `LirpTableDef` descriptor and builds a live Exposed `Table` with all columns and primary key configured. The resulting `ExposedTable` provides column-by-name lookups for `fromRow`/`toParams` operations.

---

**Previous: [Persistence](Persistence) | Next: [JSON Persistence](JSON-Persistence)**
