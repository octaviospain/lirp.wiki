# Persistence

lirp provides two repository implementations for entities and a specialized repository for primitive config values. All repositories are event publishers: they emit `CrudEvent`s on add/remove, and JSON repositories additionally persist state automatically with debounced writes.

---

## Persistence Class Hierarchy

lirp organizes its persistence types in a clear layered hierarchy:

```
Repository<K, R> (interface, lirp-api)
  └── PersistentRepository<K, R> (interface, lirp-api)
        └── JsonRepository<K, R> (interface, lirp-api)

VolatileRepository<K, R> (class, lirp-core)
  └── PersistentRepositoryBase<K, R> (abstract class, lirp-core)
        └── JsonFileRepository<K, R> (class, lirp-core)
```

### PersistentRepository

`PersistentRepository<K, R>` extends `Repository<K, R>` with `Closeable` lifecycle management. It is the type discriminator between volatile (in-memory) and durable repositories — any repository that persists state beyond the JVM lifetime implements this interface.

### PersistentRepositoryBase

`PersistentRepositoryBase<K, R>` is the abstract foundation for all durable backends. It extends `VolatileRepository` and provides:

- **Entity mutation subscriptions:** Automatically subscribes to each entity's mutation events on `add()` and cancels the subscription on `remove()` or `close()`. Subclasses do not need to manage subscriptions themselves.
- **Closed lifecycle guard:** All mutating operations (`add`, `remove`, `removeAll`, `clear`) throw `IllegalStateException` after the repository is closed.
- **Dirty tracking:** An `AtomicBoolean dirty` flag is set to `true` on every mutation. After a successful persistence write, the flag is reset to `false`.
- **`onDirty()` hook:** Called by the base class after each mutation (and by entity subscriptions on property changes). Subclasses implement this to trigger their specific storage mechanism.

`JsonFileRepository` implements `onDirty()` to send a signal to its debounced serialization channel. A future `SqlRepository` would schedule a database write in the same hook.

The `close()` in `PersistentRepositoryBase` cancels all entity subscriptions and then calls `super.close()`. Subclasses that need additional cleanup (such as flushing pending writes) should perform that cleanup before calling `super.close()`.

---

## VolatileRepository

`VolatileRepository` is the in-memory repository. Data lives for the lifetime of the object — it is lost when the repository is garbage collected or explicitly closed.

**Characteristics:**
- Backed by `ConcurrentHashMap` — thread-safe for concurrent reads and writes
- Emits `CrudEvent` (CREATE / DELETE) on `add` / `remove` / `removeAll` / `clear`
- `add(entity)` uses putIfAbsent semantics: returns `false` if an entity with the same ID already exists
- Annotate with `@LirpRepository` for automatic registration via KSP

```kotlin
@Serializable
data class Product(override val id: Int, var name: String, initialPrice: Double = 0.0) : ReactiveEntityBase<Int, Product>() {
    var price: Double by reactiveProperty(initialPrice)

    override val uniqueId = "product-$id"
    override fun clone() = Product(id, name, price)
}

@LirpRepository
class ProductRepository : VolatileRepository<Int, Product>(name = "Products") {
    fun create(id: Int, name: String): Product {
        val product = Product(id, name)
        add(product)
        return product
    }
}
```

```kotlin
val repo = ProductRepository()

repo.subscribe { event ->
    println("Event: ${event.type} — ${event.entities.values.map { it.name }}")
}

val widget = repo.create(1, "Widget")   // emits CREATE
repo.remove(widget)                      // emits DELETE
repo.close()
```

---

## JsonFileRepository

`JsonFileRepository` extends `PersistentRepositoryBase` with automatic JSON persistence. Every mutation — add, remove, or entity property change — eventually produces a file write. The write is debounced so a burst of mutations within the debounce window results in a single file write.

Shared concerns (subscription management, closed-state guards, dirty tracking) are handled by `PersistentRepositoryBase`. `JsonFileRepository` implements `onDirty()` to forward the signal to its internal serialization channel, which drives the debounced write.

On construction, `JsonFileRepository` reads the JSON file and populates the in-memory map, wiring aggregate refs and bubble-up subscriptions for any loaded entities.

**Subclassing pattern:**

```kotlin
import kotlinx.serialization.Serializable
import kotlinx.serialization.builtins.MapSerializer
import kotlinx.serialization.builtins.serializer

// The map serializer tells kotlinx.serialization how to encode Map<Int, Product>
val MapIntProductSerializer = MapSerializer(Int.serializer(), Product.serializer())

@LirpRepository
class ProductJsonFileRepository(file: File) : JsonFileRepository<Int, Product>(
    file = file,
    mapSerializer = MapIntProductSerializer
) {
    fun create(id: Int, name: String): Product {
        val product = Product(id, name)
        add(product)
        return product
    }
}
```

```kotlin
val file = File("products.json").also { it.createNewFile() }
val repo = ProductJsonFileRepository(file)

val widget = repo.create(1, "Widget")
widget.price = 29.99  // triggers a debounced write

repo.close()
// After close(), the final state is flushed asynchronously.
// Re-opening the repository reloads entities from the file:
val reloaded = ProductJsonFileRepository(file)
println(reloaded.findById(1).get().price) // 29.99
reloaded.close()
```

**Constructor parameters:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `file` | — | The JSON file. Must exist, be writable, and have `.json` extension |
| `mapSerializer` | — | kotlinx.serialization serializer for `Map<K, T>` |
| `repositorySerializersModule` | empty module | Optional `SerializersModule` for polymorphic types |
| `serializationDelay` | 300ms | Debounce window between last mutation and file write |

---

## Debounced Writes

Mutations do not write to disk immediately. Instead, each mutation marks the repository dirty and fires a signal. A debounced coroutine job collects these signals and performs a single write once the debounce window expires without a new signal.

**Effect:** 1000 property mutations within a 300 ms window produce exactly one file write.

**Scaling envelope:**
- Small to medium repositories (up to a few thousand entities): serialization is effectively instantaneous relative to the debounce window. Write coalescing works well.
- Large repositories (tens of thousands of entities): JSON serialization time may grow to approach or exceed the debounce window. Increase `serializationDelay` for better coalescing under high mutation rates.

```kotlin
// Example: increase debounce to 1 second for a large repository
val repo = ProductJsonFileRepository(
    file = File("products.json"),
    serializationDelay = 1.seconds
)
```

**Important:** `close()` is fire-and-forget. Any pending dirty state is flushed asynchronously. Do not rely on the write having completed by the time `close()` returns.

---

## Polymorphic Serialization

When a repository stores a sealed class hierarchy, configure a `SerializersModule` with `polymorphic` declarations and pass it to the `repositorySerializersModule` constructor parameter.

```kotlin
@Serializable
sealed class Product : ReactiveEntityBase<Int, Product>()

@Serializable
data class PhysicalProduct(override val id: Int, var name: String, var weight: Double) : Product() {
    override val uniqueId = "physical-$id"
    override fun clone() = copy()
}

@Serializable
data class DigitalProduct(override val id: Int, var name: String, var downloadUrl: String) : Product() {
    override val uniqueId = "digital-$id"
    override fun clone() = copy()
}

val productModule = SerializersModule {
    polymorphic(Product::class) {
        subclass(PhysicalProduct::class, PhysicalProduct.serializer())
        subclass(DigitalProduct::class, DigitalProduct.serializer())
    }
}

class ProductJsonFileRepository(file: File) : JsonFileRepository<Int, Product>(
    file = file,
    mapSerializer = MapSerializer(Int.serializer(), Product.serializer()),
    repositorySerializersModule = productModule
)
```

See the [kotlinx.serialization polymorphism guide](https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/polymorphism.md) for full details on sealed class serialization.

---

## FlexibleJsonFileRepository

`FlexibleJsonFileRepository` is a specialized repository for storing primitive configuration values (strings, integers, booleans) that need to persist across restarts. Use it for application settings, feature flags, or counters — anything that is not a domain entity but should survive restarts.

```kotlin
val config = FlexibleJsonFileRepository(File("config.json"))

val serverName = config.getReactiveString("server.name", "MainServer")
val maxConns = config.getReactiveInt("max.connections", 100)
val debugMode = config.getReactiveBoolean("debug.mode", false)

// Mutate — auto-persisted with debounce
serverName.value = "BackupServer"
maxConns.value = 150

config.close()

// Reload — values come from disk
val reloaded = FlexibleJsonFileRepository(File("config.json"))
println(reloaded.getReactiveString("server.name").value) // BackupServer
reloaded.close()
```

The methods (`getReactiveString`, `getReactiveInt`, `getReactiveBoolean`) implement **createOrGet** semantics: if a value with the given ID exists in the repository (loaded from file), the existing instance is returned with its persisted value. Otherwise, a new reactive primitive is created with the default value you supply.

---

## Reactive Primitives

`ReactiveString`, `ReactiveInt`, and `ReactiveBoolean` are wrapper types that make primitive values observable. They implement `ReactiveEntity`, so you can subscribe to value changes the same way you subscribe to domain entity mutations.

```kotlin
val serverName = ReactiveString("server.name", "MainServer")

val subscription = serverName.subscribe { event ->
    println("${event.oldEntity.value} -> ${event.newEntity.value}")
}

serverName.value = "BackupServer"  // prints: MainServer -> BackupServer

subscription.cancel()
serverName.close()
```

When created via `FlexibleJsonFileRepository`, changes are automatically persisted. When used standalone, they behave like observable values without persistence.

---

## SQL Persistence Annotations (v2.0.0)

lirp provides three annotations for mapping entities to relational (SQL) persistence backends. These annotations are read by the `lirp-ksp` processor at compile time to generate `_LirpTableDef` objects — no runtime reflection is involved.

All three use `AnnotationRetention.BINARY`: stored in the class file for KSP, invisible to Java runtime reflection scanners.

### @PersistenceMapping

Placed on an entity **class** to declare its persistence target (table/collection name).

```kotlin
// build.gradle.kts: ksp(project(":lirp-ksp"))

@PersistenceMapping(name = "customers")
data class Customer(
    override val id: Int,
    val name: String
) : ReactiveEntityBase<Int, Customer>()

// Convention default — KSP derives "customer_order" from class name:
@PersistenceMapping
data class CustomerOrder(
    override val id: Long,
    val customerId: Int
) : ReactiveEntityBase<Long, CustomerOrder>()
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `name` | `""` | Table name. When empty, KSP converts the class name to snake_case. |

### @PersistenceProperty

Placed on an entity **property** to configure its column mapping. Omitting this annotation uses convention defaults.

```kotlin
@PersistenceMapping
data class Product(
    override val id: Int,
    @PersistenceProperty(name = "full_name", length = 255) val name: String,
    @PersistenceProperty(precision = 10, scale = 2) val price: BigDecimal
) : ReactiveEntityBase<Int, Product>()
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `name` | `""` | Column name. When empty, uses the Kotlin property name. |
| `length` | `-1` | Max character length for string columns. `-1` = backend default. |
| `precision` | `-1` | Total significant digits for numeric columns. `-1` = backend default. |
| `scale` | `-1` | Digits to the right of the decimal point. `-1` = backend default. |
| `type` | `""` | SQL type override (e.g., `"TEXT"`, `"JSONB"`). When empty, inferred from Kotlin type. |

Nullability is inferred from the Kotlin type system: `String` maps to NOT NULL, `String?` maps to nullable. There is no separate `nullable` parameter.

### @PersistenceIgnore

Placed on an entity **property** to exclude it from all persistence mechanisms. KSP skips annotated properties during table definition generation.

```kotlin
@PersistenceMapping
data class Customer(
    override val id: Int,
    val name: String,
    @PersistenceIgnore val displayLabel: String get() = "[$id] $name"
) : ReactiveEntityBase<Int, Customer>()
```

No parameters. Compilation proves that the property is excluded — the `_LirpTableDef` will not contain a column for it.

### Generated Table Descriptors

When the KSP processor runs, it generates a `{ClassName}_LirpTableDef` object for each annotated entity. The generated object implements `LirpTableDef<E>` and contains:

- `tableName: String` — the resolved table name (explicit or snake_case convention)
- `columns: List<ColumnDef>` — one entry per included property

Each `ColumnDef` holds:

| Field | Type | Description |
|-------|------|-------------|
| `name` | `String` | Column name (explicit via `@PersistenceProperty` or snake_case of property name) |
| `type` | `ColumnType` | Sealed type hierarchy entry describing the SQL type |
| `nullable` | `Boolean` | Inferred from Kotlin type nullability (`String?` → `true`) |
| `primaryKey` | `Boolean` | `true` for the `id` property when it has a backing field |

The `ColumnType` sealed hierarchy covers all mappable Kotlin types:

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

The `lirp-sql` module interprets `LirpTableDef` descriptors at runtime to build JetBrains Exposed table declarations — no Exposed dependency appears in the generated code or in `lirp-api`.

### Dual-Trigger Generation

`TableDefProcessor` triggers generation via two entry points:

1. **`@PersistenceMapping` on the class** — generates a descriptor for the entire class, all non-excluded properties become columns.
2. **`@PersistenceProperty` on any property (without `@PersistenceMapping` on the class)** — also triggers descriptor generation, enabling annotation-only per-property configuration without a class-level annotation.

Properties are excluded from the descriptor when they carry `@PersistenceIgnore`, `@ReactiveEntityRef`, or `@Transient`, or when they have no backing field (computed properties).

---

## KSP Table Generation

`TableDefProcessor` (in `lirp-ksp`) is a KSP 2 processor that generates `{ClassName}_LirpTableDef` objects for annotated entity classes at compile time. No reflection occurs at runtime — all schema metadata is encoded as plain Kotlin objects implementing `LirpTableDef<E>`.

### Annotation-to-descriptor workflow

1. Add `ksp(project(":lirp-ksp"))` (or `ksp("net.transgressoft:lirp-ksp:<version>")`) to your module's KSP classpath.
2. Annotate entities with `@PersistenceMapping` and/or `@PersistenceProperty`.
3. On the next compilation, KSP generates `{ClassName}_LirpTableDef.kt` alongside your source tree.
4. At runtime, the `lirp-sql` module reads the generated descriptor to build JetBrains Exposed table declarations — no annotation processing occurs at runtime.

### Dual-trigger entry points

`TableDefProcessor` triggers via two independent entry points:

| Entry point | When to use |
|-------------|-------------|
| `@PersistenceMapping` on the class | Standard: declares the table for all non-excluded properties |
| `@PersistenceProperty` on any property (no class `@PersistenceMapping`) | Per-property opt-in without committing to a full class-level declaration |

Both entry points produce the same output format. A single entity is never processed twice — de-duplication is built into the processor.

### Property inclusion and exclusion

By default, all properties with a backing field or a delegate backing (e.g. `by reactiveProperty(...)`) are included unless excluded by one of:

- `@PersistenceIgnore` — explicit opt-out
- `@ReactiveEntityRef` — aggregate reference delegate (handled by `ReactiveEntityRefProcessor`)
- `@Transient` — JVM transient marker
- Computed properties (getter-only, no backing field, no delegate)

### `reactiveProperty()` delegates

Properties declared with `var x: T by reactiveProperty(init)` are included in the descriptor. The processor reads the **declared type** of the property (e.g. `String`), not the delegate type. This is equivalent to a regular `var` property for KSP purposes.

```kotlin
@PersistenceMapping
data class Article(
    override val id: Int,
    val title: String
) : ReactiveEntityBase<Int, Article>() {
    var viewCount: Int by reactiveProperty(0)  // included as IntType column
    override val uniqueId = "article-$id"
    override fun clone() = copy()
}
```

### Convention defaults

| Property | Default rule |
|----------|-------------|
| Table name | snake_case of class name. `ProductItem` → `product_item`. |
| Column name | snake_case of property name. `createdAt` → `created_at`. |
| Primary key | Property named `id` with a backing field is marked `primaryKey = true`. |
| String type | No `length` → `TextType`; `length = N` → `VarcharType(N)`. |
| Nullability | Inferred from Kotlin type: `String?` → `nullable = true`, `String` → `nullable = false`. |

### `ColumnType` sealed hierarchy

All 12 supported Kotlin-to-column mappings:

| Kotlin type | ColumnType | Notes |
|------------|------------|-------|
| `Int` | `ColumnType.IntType` | |
| `Long` | `ColumnType.LongType` | |
| `String` (no length) | `ColumnType.TextType` | Default for `String` |
| `String` (with `@PersistenceProperty(length = N)`) | `ColumnType.VarcharType(N)` | |
| `Boolean` | `ColumnType.BooleanType` | |
| `Double` | `ColumnType.DoubleType` | |
| `Float` | `ColumnType.FloatType` | |
| `java.util.UUID` | `ColumnType.UuidType` | |
| `java.time.LocalDate` | `ColumnType.DateType` | |
| `java.time.LocalDateTime` | `ColumnType.DateTimeType` | |
| `java.math.BigDecimal` | `ColumnType.DecimalType(precision, scale)` | Requires `@PersistenceProperty(precision, scale)` |
| Any `enum class` | `ColumnType.EnumType(fqn)` | FQN of the enum class |

Properties with types outside this list trigger a KSP error at compile time: `Unsupported column type 'X' on property 'Y'`. The build fails early — no silent schema mismatches at runtime.

### `ColumnDef` fields

Each column in `LirpTableDef.columns` is a `ColumnDef` data class:

| Field | Type | Description |
|-------|------|-------------|
| `name` | `String` | Column name (explicit or snake_case convention) |
| `type` | `ColumnType` | Sealed hierarchy entry |
| `nullable` | `Boolean` | `true` if Kotlin type is nullable (`T?`) |
| `primaryKey` | `Boolean` | `true` for the `id` property |

### `LirpTableDef<E>` interface

```kotlin
interface LirpTableDef<E> {
    val tableName: String
    val columns: List<ColumnDef>
}
```

`fromRow()` and `toParams()` are intentionally absent — they belong to the `lirp-sql` interpreter layer.

### Complete annotated entity example

```kotlin
@PersistenceMapping(name = "products")
data class Product(
    override val id: Int,
    @PersistenceProperty(name = "full_name", length = 255) val name: String,
    @PersistenceProperty(precision = 10, scale = 2) val price: BigDecimal,
    @PersistenceIgnore val displayLabel: String = ""
) : ReactiveEntityBase<Int, Product>() {
    var viewCount: Int by reactiveProperty(0)
    override val uniqueId = "product-$id"
    override fun clone() = copy()
}
```

Generated at compile time:

```kotlin
public object Product_LirpTableDef : LirpTableDef<Product> {
    override val tableName: String = "products"
    override val columns: List<ColumnDef> = listOf(
        ColumnDef(name = "id",         type = ColumnType.IntType,          nullable = false, primaryKey = true),
        ColumnDef(name = "full_name",  type = ColumnType.VarcharType(255), nullable = false, primaryKey = false),
        ColumnDef(name = "price",      type = ColumnType.DecimalType(10, 2), nullable = false, primaryKey = false),
        ColumnDef(name = "view_count", type = ColumnType.IntType,          nullable = false, primaryKey = false)
        // displayLabel excluded by @PersistenceIgnore
    )
}
```

---

**Previous: [DDD & Aggregates](DDD-and-Aggregates) | Next: [Java Interop](Java-Interop)**
