# JSON Persistence

lirp provides in-memory and JSON file-backed repository implementations in `lirp-core`. Both emit `CrudEvent`s on CRUD operations. `JsonFileRepository` adds automatic debounced persistence — no manual save calls needed.

---

## VolatileRepository

`VolatileRepository` is the in-memory repository. Data lives for the lifetime of the object — it is lost when the repository is garbage collected or explicitly closed.

**Characteristics:**
- Backed by `ConcurrentHashMap` — thread-safe for concurrent reads and writes
- Emits `CrudEvent` (CREATE / DELETE) on `add` / `remove` / `removeAll` / `clear`
- `add(entity)` uses putIfAbsent semantics: returns `false` if an entity with the same ID already exists
- Annotate with `@LirpRepository` for automatic registration via KSP

```kotlin
class Product(override val id: Int, val name: String, initialPrice: Double = 0.0) : ReactiveEntityBase<Int, Product>() {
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
import kotlinx.serialization.builtins.MapSerializer
import kotlinx.serialization.builtins.serializer

// Build the serializer from a sample instance using lirpSerializer
val productSerializer = lirpSerializer(Product(0, ""))

@LirpRepository
class ProductJsonFileRepository(file: File) : JsonFileRepository<Int, Product>(
    file = file,
    mapSerializer = MapSerializer(Int.serializer(), productSerializer)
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
| `fkPolicy` | `LOG_AND_RECONCILE` | How dangling `@ToOneAggregate` / `@ToManyAggregates` refs are handled at load time. See [JsonFkPolicy](#jsonfkpolicy) below. |

---

## JsonFkPolicy

`JsonFileRepository` has no schema-level enforcement of foreign-key integrity — the JSON file is just a serialised map of entity state. Cross-entity references can become **dangling** if the file is hand-edited, if a peer JSON file is restored from a stale backup, or if entities are migrated piecemeal across files. `JsonFkPolicy` controls what happens when such a reference is detected during load.

The setting is the symmetric counterpart of SQL's `ON DELETE` clause — it answers the same question (*what should happen when a referenced row is missing?*) at the persistence layer rather than at the database engine. Reconciliation is treated as cleanup, not a domain mutation: **no `CrudEvent` is emitted and `@Version` is never bumped** when the policy adjusts an entity during load.

| Policy | Behaviour |
|---|---|
| `LOG_AND_RECONCILE` (default) | Drop dangling collection IDs and null dangling nullable scalar refs while emitting one warning per affected entity. The repository always finishes loading, even if external state has drifted. |
| `STRICT` | Throw `LirpDeserializationException` on load if any dangling reference is found. Mirrors `ON DELETE RESTRICT` semantics — the file is treated as authoritative and any mismatch with peer registries surfaces as a fatal error. |

```kotlin
class ProductJsonFileRepository(file: File) : JsonFileRepository<Int, Product>(
    file = file,
    mapSerializer = MapSerializer(Int.serializer(), lirpSerializer(Product(0, ""))),
    fkPolicy = JsonFkPolicy.STRICT,  // fail loud on dangling refs at load
)
```

**Choosing a policy:**

- Use `LOG_AND_RECONCILE` (the default) for desktop/embedded use cases where users may roll back individual files, restore partial backups, or hand-edit data. Loading must always succeed; the warning log is enough to alert during development.
- Use `STRICT` for tightly controlled deployments where the JSON file set is authoritative and dangling refs indicate corruption — typically server-side configuration stores or test fixtures.

The policy applies only at **load time**. Once the in-memory state is established, refs are validated through the same `RegistryBase` plumbing as SQL-backed repositories — adding a reference to a non-existent entity at runtime fails fast just as it does for `SqlRepository`.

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

Because the debounced flush runs on a background coroutine, a serialization or I/O failure would otherwise be log-only. Pass an optional `onError: LirpErrorHandler?` to `JsonFileRepository` (default `null`) to be notified — after the framework logs — when an async flush fails. It is notify-only and fully backward-compatible. See [Async Error Handler](Persistence#async-error-handler-onerror) for the full contract.

---

## Framework Serializer

`LirpEntitySerializer` is a runtime `KSerializer` that serializes entities by introspecting their LIRP delegate registry. Entities using `reactiveProperty()` and aggregate collection delegates can be serialized to JSON without `@Serializable` or any KSP-generated code.

### How it works

`LirpEntitySerializer` is constructed from a sample entity instance via the `lirpSerializer()` factory function. At construction time it:

1. Scans the entity's `primaryConstructor` parameters to build the set of constructor fields
2. Calls `delegateRegistry` to discover all LIRP delegate properties via kotlin-reflect
3. Builds a `SerialDescriptor` with constructor parameters first, then delegate properties in declaration order

During serialization, constructor param values are read from their corresponding member properties. Reactive property values are encoded by their declared type. Aggregate collection delegate backing IDs are encoded as a JSON array under the delegate's property name (e.g. `"tracks": [1, 2, 3]`).

During deserialization, the constructor is called with the decoded param values (using `callBy` so optional params fall back to their defaults). Reactive property values are written back to their delegates. Aggregate collection IDs are restored via `setBackingIds()`, all inside `withEventsDisabledForClone` to suppress event emission.

### Usage

```kotlin
class MyEntity(override val id: Int) : ReactiveEntityBase<Int, MyEntity>() {
    var name by reactiveProperty("default")
    val items by mutableAggregateList<Int, Track>()

    override val uniqueId get() = id.toString()
    override fun clone() = MyEntity(id).also {
        it.withEventsDisabledForClone { it.name = name }
    }
}

// Build the serializer from a sample instance
val serializer = lirpSerializer(MyEntity(0))

// Use with MapSerializer for JsonFileRepository
val repo = JsonFileRepository(
    file = File("entities.json"),
    mapSerializer = MapSerializer(Int.serializer(), serializer)
)
```

### JSON field ordering

The JSON object produced by `LirpEntitySerializer` follows this order:

1. Constructor parameters (non-delegate, in declaration order)
2. Delegate properties (reactive properties and aggregate collection IDs, in declaration order)

Example for `MyEntity(id = 1, name = "Alice", items = [10, 20])`:

```json
{"id": 1, "name": "Alice", "items": [10, 20]}
```

### When to use `@Serializable` vs `LirpEntitySerializer`

| Scenario | Recommended approach |
|----------|---------------------|
| New entity using `reactiveProperty()` and/or mutable aggregate delegates | `lirpSerializer()` |
| Existing entity already annotated with `@Serializable` | Keep `@Serializable` — unchanged |
| Entity needing custom serialization logic (type discriminators, rename fields) | `@Serializable` with custom serializer |
| Polymorphic hierarchy | `@Serializable` + `SerializersModule` + `LirpEntityPolymorphicSerializer` |

`LirpEntitySerializer` does not affect `@Serializable` entities — they continue to use their plugin-generated serializer unchanged.

### Contextual serializers for non-`@Serializable` field types

By default `LirpEntitySerializer` resolves the serializer for each nested field type (constructor parameters and reactive-property values) via reflective lookup, which only finds built-in serializers and compile-time `@Serializable` types. An entity therefore cannot be persisted if one of its field types is neither — constructing the serializer throws `SerializationException: Serializer for class 'X' is not found`.

This blocks two legitimate cases:

- **Field types you do not own** — `java.time.Duration`, locale/currency value types, or other third-party types that cannot be annotated with `@Serializable`.
- **Domain models kept serialization-framework-free** — hexagonal/DDD layering where you want to register serialization knowledge at the persistence boundary rather than annotate the domain types.

Pass a `SerializersModule` to `lirpSerializer()` (or the `LirpEntitySerializer` constructor) and register a [contextual serializer](https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/serializers.md#contextual-serialization) for each such type. This is the JSON counterpart of the SQL `ColumnConverter` escape hatch — see [SQL Mappings](SQL-Mappings).

```kotlin
// A domain value type the consumer chooses not to annotate
class Coordinate(val latitude: Double, val longitude: Double)

object CoordinateSerializer : KSerializer<Coordinate> {
    override val descriptor = buildClassSerialDescriptor("Coordinate") {
        element<Double>("latitude")
        element<Double>("longitude")
    }
    override fun serialize(encoder: Encoder, value: Coordinate) =
        encoder.encodeStructure(descriptor) {
            encodeDoubleElement(descriptor, 0, value.latitude)
            encodeDoubleElement(descriptor, 1, value.longitude)
        }
    override fun deserialize(decoder: Decoder): Coordinate =
        decoder.decodeStructure(descriptor) { /* read latitude / longitude */ }
}

class Place(override val id: Int, val origin: Coordinate) : ReactiveEntityBase<Int, Place>() {
    override val uniqueId get() = id.toString()
    override fun clone() = Place(id, origin)
}

val module = SerializersModule { contextual(Coordinate::class, CoordinateSerializer) }
val serializer = lirpSerializer(Place(0, Coordinate(0.0, 0.0)), module)

val repo = JsonFileRepository(
    file = File("places.json"),
    mapSerializer = MapSerializer(Int.serializer(), serializer)
)
```

The module is consulted at every nested-field resolution site: constructor parameters, reactive-property values resolved through the reflection fallback (entities whose module does not apply `lirp-ksp`), and `fxObject` (`ObjectProperty<T>`) scalars. Aggregate-collection keys are unaffected — they are constrained to the supported ID types (`Int`, `Long`, `String`, `UUID`).

The parameter defaults to an empty module, so existing call sites are unchanged: with no contextual serializer registered, resolution falls back to the reflective built-in/`@Serializable` lookup exactly as before.

> **`SerializersModule` vs. `repositorySerializersModule`** — register *field-type* contextual serializers in the module passed to `lirpSerializer()`. The `repositorySerializersModule` constructor parameter of `JsonFileRepository` is for the *entity*-level concern of [polymorphic hierarchies](#polymorphic-serialization).

### KSP-Accelerated FxScalar Access

Entities with JavaFX property delegates (`fxString()`, `fxInteger()`, `fxDouble()`, `fxFloat()`, `fxLong()`, `fxBoolean()`, `fxObject()`) require `LirpEntitySerializer` to read and write values through the underlying JavaFX property. By default this uses `java.lang.reflect.Method`, which requires `--add-opens` JVM flags.

When `lirp-ksp` is applied to the entity, the KSP processor generates a `{ClassName}_LirpFxScalarAccessor` class that provides direct lambda accessors for each FxScalar property. `LirpEntitySerializer` discovers this class at startup via a `Class.forName` lookup and uses the lambdas instead of reflection:

- **KSP path (preferred):** `{ClassName}_LirpFxScalarAccessor` is found — direct method calls, no `--add-opens` required
- **Reflection fallback:** accessor not found — falls back to `java.lang.reflect.Method` and logs a `WARN`-level deprecation message at startup. The `--add-opens` flags in `build.gradle` are required for this path only.

`LirpAccessorValidationProcessor` enforces at compile time that entities with FxScalar or `@Indexed` delegates have their corresponding accessor classes generated in the same KSP round. A missing accessor produces a build error identifying the entity and the missing class.

### Migration from `@Serializable` to `LirpEntitySerializer`

To migrate an existing `@Serializable` entity to delegate-based serialization:

1. Remove `@Serializable` and any backing-field workarounds (e.g. `private var _name`)
2. Replace `@Transient override var name by reactiveProperty({ _name }, { _name = it })` with `var name by reactiveProperty("default")`
3. Update `clone()` to copy delegate values via `withEventsDisabledForClone`
4. Replace `MyEntity.serializer()` call sites with `lirpSerializer(MyEntity(defaultArgs))`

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

## Deferred Loading

Both `JsonFileRepository` and `SqlRepository` support **deferred loading**: the repository is constructed (file validated / table created) without reading any data, and `load()` is called explicitly when the caller is ready.

Pass `loadOnInit = false` to defer loading:

```kotlin
val repo = JsonFileRepository(file, serializer, loadOnInit = false)
// repo.size() == 0; repo.isLoaded == false

// ... set up serializer modules, coordinate with other repositories ...

repo.load()  // entities loaded now
// repo.isLoaded == true; mutating operations are now available
```

**Rules:**

| Behaviour | Detail |
|-----------|--------|
| `load()` twice | Throws `IllegalStateException` |
| `add()` / `remove()` before `load()` | Throws `IllegalStateException` |
| Query methods before `load()` | Return empty results (safe) |
| `isLoaded` | `false` before `load()`; `true` after |
| `loadOnInit = true` (default) | Equivalent to the previous eager behaviour |

The same `loadOnInit` / `load()` / `isLoaded` API applies to `SqlRepository` (from `lirp-sql`). For SQL repositories, the table is always created during construction regardless of `loadOnInit`.

---

## Reactive Primitives

`ReactiveString`, `ReactiveInt`, and `ReactiveBoolean` are wrapper types that make primitive values observable. They implement `ReactiveEntity`, so you can subscribe to value changes the same way you subscribe to domain entity mutations.

```kotlin
val serverName = ReactiveString("server.name", "MainServer")

val subscription = serverName.subscribe { event ->
    if (event is PropertyChanged<*, *, *>) {
        println("${event.oldValue} -> ${event.newValue}")
    }
}

serverName.value = "BackupServer"  // prints: MainServer -> BackupServer

subscription.cancel()
serverName.close()
```

When created via `FlexibleJsonFileRepository`, changes are automatically persisted. When used standalone, they behave like observable values without persistence.

---

**Previous: [SQL Persistence](SQL-Persistence) | Next: [Java Interop](Java-Interop)**
