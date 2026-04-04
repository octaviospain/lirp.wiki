# Persistence

lirp provides both in-memory, JSON file-backed, and SQL-backed repository implementations. All repositories are event publishers: they emit `CrudEvent`s on add/remove. JSON and SQL repositories additionally persist state automatically.

---

## Persistence Class Hierarchy

lirp organizes its persistence types in a clear layered hierarchy:

```
Repository<K, R> (interface, lirp-api)
  └── PersistentRepository<K, R> (interface, lirp-api)
        └── JsonRepository<K, R> (interface, lirp-api)

VolatileRepository<K, R> (class, lirp-core)
  └── PersistentRepositoryBase<K, R> (abstract class, lirp-core)
        ├── JsonFileRepository<K, R> (class, lirp-core)
        └── SqlRepository<K, R> (class, lirp-sql)
```

### PersistentRepository

`PersistentRepository<K, R>` extends `Repository<K, R>` with `Closeable` lifecycle management. It is the type discriminator between volatile (in-memory) and durable repositories — any repository that persists state beyond the JVM lifetime implements this interface.

### PersistentRepositoryBase

`PersistentRepositoryBase<K, R>` is the abstract foundation for all durable backends. It extends `VolatileRepository` and provides:

- **Entity mutation subscriptions:** Automatically subscribes to each entity's mutation events on `add()` and cancels the subscription on `remove()` or `close()`. Subclasses do not need to manage subscriptions themselves.
- **Closed lifecycle guard:** All mutating operations (`add`, `remove`, `removeAll`, `clear`) throw `IllegalStateException` after the repository is closed.
- **Dirty tracking:** An `AtomicBoolean dirty` flag is set to `true` on every mutation. After a successful persistence write, the flag is reset to `false`.
- **Debounced write pipeline:** Every CRUD operation and entity mutation enqueues a `PendingOp` into a `ConcurrentLinkedQueue`. A sliding-window debounce collapses the queue and calls `writePending()` on the subclass. The pipeline runs on `ReactiveScope.ioScope` (Dispatchers.IO) to avoid blocking event dispatching.
- **Operation collapse:** Before each flush, the `collapse()` algorithm folds the raw queue into the minimal set of writes per entity ID — eliminating redundant inserts, updates, and deletes.
- **Error retry:** On write failure, raw (pre-collapse) ops are re-enqueued in chronological order and a new debounce cycle retries.

Subclasses implement `writePending(ops)` to execute the collapsed operation list against their backing store. `JsonFileRepository` rewrites the full JSON file from in-memory state. `SqlRepository` executes batch SQL in a single Exposed `transaction {}`.

The `close()` method cancels pending debounce timers, performs a synchronous final flush (serialized with any in-flight debounce flush via `ReentrantLock`), cancels all entity subscriptions, and deregisters from the `LirpContext`. If the final flush fails, cleanup still completes but the exception is propagated to the caller.

---

## Delegation-Based Repositories

Use Kotlin's `by` delegation when you need to wrap an existing `VolatileRepository` rather than extending it — for example, to add domain-specific behaviour while keeping the repository as a private field and exposing a narrower API.

```kotlin
class MyCustomRepo(
    private val delegate: VolatileRepository<Int, MyEntity>
) : Repository<Int, MyEntity> by delegate {

    init {
        RegistryBase.registerRepository(MyEntity::class.java, delegate)
    }

    fun create(id: Int, name: String): MyEntity =
        MyEntity(id, name).also { add(it) }
}
```

The `by delegate` clause routes all `Repository` method calls to the underlying `VolatileRepository`. The `init` block calls `RegistryBase.registerRepository()` to register the **delegate** into `LirpContext.default`.

**Behaviour summary:**

| Scenario | Result |
|----------|--------|
| `context.registryFor(MyEntity::class.java)` | Returns the `VolatileRepository` delegate, not the wrapper |
| `delegate.close()` | Deregisters the repository from the context |
| Same instance registered twice | Idempotent — no error thrown |
| Different instance registered for the same entity class | `IllegalStateException` — one repository per entity class |

This pattern is the recommended approach when composition is preferred over inheritance, or when the wrapper class must implement additional interfaces beyond `Repository`.

### Deregistration and Lifecycle

Delegation-based repositories should implement `AutoCloseable` to cleanly deregister on shutdown. The `close()` method should call `RegistryBase.deregisterRepository()` to remove the context mapping, then `delegate.close()` to shut down the delegate:

```kotlin
class MyCustomRepo(
    private val delegate: VolatileRepository<Int, MyEntity>
) : Repository<Int, MyEntity> by delegate, AutoCloseable {

    init {
        RegistryBase.registerRepository(MyEntity::class.java, delegate)
    }

    fun create(id: Int, name: String): MyEntity =
        MyEntity(id, name).also { add(it) }

    override fun close() {
        RegistryBase.deregisterRepository(MyEntity::class.java)
        delegate.close()
    }
}
```

| Scenario | Result |
|----------|--------|
| `myRepo.close()` | Deregisters entity class, then closes delegate |
| `deregisterRepository()` on unregistered class | No-op (idempotent) |
| `deregisterRepository()` effect | Removes mapping only -- does not close repository |
| After `close()`, new repo created | New instance can register for same entity class |

> **Note:** `@LirpRepository`-annotated repositories handle this automatically -- their `RegistryBase.close()` already deregisters. The manual `AutoCloseable` pattern is only needed for delegation-based wrappers.

---

## Registry Lookup

`LirpContext.registryFor()` is public API and is callable from any module, including external ones such as lirp-sql. It returns the `Registry` registered for a given entity class, or `null` if none is registered.

**Kotlin (reified overload):**

```kotlin
val registry: Registry<*, Album>? = LirpContext.default.registryFor<Album>()
```

**Java / Class-based overload:**

```java
Registry<?, ?> registry = LirpContext.getDefault().registryFor(Album.class);
```

Only `registryFor()` is public. The `register()`, `deregister()`, and `registries()` methods remain internal — external modules can read the registry map but cannot modify it directly.

### KSP-Free Registration with entityClass

External modules that do not apply the lirp-ksp processor can register repositories by passing the entity class to the `PersistentRepositoryBase` constructor. This bypasses the `Class.forName` KSP lookup and registers the repository immediately during construction:

```kotlin
class MyPersistentRepo : PersistentRepositoryBase<Int, MyEntity>(
    name = "MyRepo",
    entityClass = MyEntity::class.java
) {
    override fun writePending(ops: List<PendingOp<Int, MyEntity>>) { /* ... */ }
}
```

The same duplicate-detection rule applies as for `@LirpRepository`: constructing a second repository for the same entity class throws `IllegalStateException`.

---

## See Also

- **[SQL Persistence](SQL-Persistence)** — Setup, configuration, annotations, CRUD, dialects
- **[JSON Persistence](JSON-Persistence)** — VolatileRepository, JsonFileRepository, debounced writes, reactive primitives

---

**Previous: [DDD & Aggregates](DDD-and-Aggregates) | Next: [SQL Persistence](SQL-Persistence)**
