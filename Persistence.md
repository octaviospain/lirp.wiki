# Persistence

lirp provides both in-memory, JSON file-backed, and SQL-backed repository implementations. All repositories are event publishers: they emit `CrudEvent`s on add/remove. JSON and SQL repositories additionally persist state automatically.

This page is the canonical home for the **backend-agnostic** persistence mechanics shared by `JsonFileRepository` and `SqlRepository` through `PersistentRepositoryBase` — the class hierarchy, the debounced [write pipeline](#write-pipeline), cascade/foreign-key semantics, registry lookup, and delegation patterns. Backend-specific details live in [SQL Persistence](SQL-Persistence) and [JSON Persistence](JSON-Persistence).

---

## End-to-End Example

A minimal through-line: define a reactive entity, back it with a `JsonFileRepository`, mutate it, observe the debounced flush, and close cleanly.

```kotlin
import kotlinx.serialization.builtins.MapSerializer
import kotlinx.serialization.builtins.serializer
import java.io.File

@Serializable
data class Track(override val id: Int, val title: String, val _playCount: Int = 0) :
    ReactiveEntityBase<Int, Track>() {

    @Transient
    var playCount: Int by reactiveProperty({ _playCount }, { _playCount = it })

    override val uniqueId = "track-$id"
    override fun clone() = Track(id, title, _playCount)
}

// Build the map serializer from a sample instance
val trackSerializer = lirpSerializer(Track(0, ""))

val file = File("tracks.json").also { it.createNewFile() }
val repo = JsonFileRepository(
    file = file,
    mapSerializer = MapSerializer(Int.serializer(), trackSerializer)
)

val track = Track(1, "Intro").also { repo.add(it) }   // CREATE — enqueues a PendingInsert

// Observe persistence-driving mutations
track.subscribe { event ->
    if (event is PropertyChanged<*, *, *>) println("${event.property.name}: ${event.oldValue} -> ${event.newValue}")
}

track.playCount = 1   // PendingUpdate enqueued; debounce window opens
track.playCount = 2   // collapses with the previous update — a single file write follows

repo.close()          // synchronous final flush; file now holds the latest state

// Re-opening reloads the persisted state from disk
val reloaded = JsonFileRepository(file, MapSerializer(Int.serializer(), trackSerializer))
println(reloaded.findById(1).get().playCount)   // 2
reloaded.close()
```

Swapping `JsonFileRepository` for a [`VolatileRepository`](JSON-Persistence#volatilerepository) keeps the same reactive surface but drops the persistence step entirely — mutations emit events only. Swapping it for a [`SqlRepository`](SQL-Persistence) keeps the same write-pipeline mechanics while persisting to a relational backend.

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
- **Deferred loading:** The `loadOnInit` constructor parameter (default `true`) controls when entities are read from the backing store. When `false`, the repository is constructed without loading data; the caller must invoke `load()` explicitly before using any mutating operations. `isLoaded` reflects the current state. Calling `load()` twice throws `IllegalStateException`.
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
Registry<?, ?> registry = LirpContext.Companion.getDefault().registryFor(Album.class);
```

Only `registryFor()` is public. The `register()`, `deregister()`, and `registries()` methods remain internal — external modules can read the registry map but cannot modify it directly.

---

## Write Pipeline

Both `SqlRepository` and `JsonFileRepository` share a queue-based write pipeline defined in `PersistentRepositoryBase` that collapses and batches operations before touching the backing store. The pipeline is designed to minimize the number of round-trips to the durable store while keeping in-memory state authoritative for reads — `findById` never round-trips.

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
| Multiple Inserts (distinct IDs) | `PendingBatchInsert` | Batched for a single batch-insert call |
| Multiple Deletes (distinct IDs) | `PendingBatchDelete` | Batched into one transaction |
| `PendingClear` | Wipes accumulator; post-clear ops kept | The clear cancels all prior state; only ops after the clear matter |

#### Clear Handling

`PendingClear` receives special treatment. When encountered, it wipes the accumulator entirely (all prior per-entity state is discarded). Operations that follow the clear build fresh state on top of it. A `hadClear` flag ensures the clear is always emitted in the result, even if post-clear operations follow:

![Clear Handling](./images/clear-handling.svg)

#### Output Ordering

The collapsed result is always ordered: **Clear** (if any) → **Inserts** → **Updates** → **Deletes**. This ordering lets the subclass execute the operations without constraint violations (deletes before inserts could violate foreign keys; clear before inserts ensures a clean slate). For `SqlRepository` this matters at the SQL level; for `JsonFileRepository` it is preserved for consistency even though the file is rewritten wholesale.

### Debounce Timing

The flush is driven by two cooperating coroutines on `ReactiveScope.ioScope` (Dispatchers.IO), so it never blocks event dispatching or the mutating thread:

![Debounce Timing](./images/debounce-timing.svg)

- **Debounce window** (`debounceMillis`, default 100 ms): A sliding-window timer that resets on every enqueue. The flush fires only after the configured period of **inactivity** — meaning rapid mutations are batched into a single write.
- **Max-delay cap** (`maxDelayMillis`, default 1000 ms): A one-shot timer launched on the first enqueue of each mutation window. It fires unconditionally after the configured interval, even if mutations are still arriving. This prevents starvation under continuous high-frequency mutations.

A **burst followed by inactivity** flushes once the debounce window elapses:

![Debounce Scenario: Burst](./images/debounce-scenario-burst.svg)

**Continuous** mutations never let the debounce window expire, so the max-delay cap fires instead:

![Debounce Scenario: Continuous](./images/debounce-scenario-continuous.svg)

### Batch Write

Each subclass implements `writePending(ops)` to apply the collapsed operation list to its backing store:

| Collapsed Op | SQL (`SqlRepository`) | JSON (`JsonFileRepository`) |
|-------------|-----------------------|-----------------------------|
| `PendingInsert` | `table.insert { ... }` | — full map rewrite |
| `PendingBatchInsert` | `table.batchInsert(entities)` | — full map rewrite |
| `PendingUpdate` | `table.update({ pk.eq(id) }) { ... }` | — full map rewrite |
| `PendingDelete` | `table.deleteWhere { pk.eq(id) }` | — full map rewrite |
| `PendingBatchDelete` | per-ID `deleteWhere` in one transaction | — full map rewrite |
| `PendingClear` | `table.deleteAll()` | — full map rewrite |

`SqlRepository` executes all collapsed operations in a **single `transaction {}`**, resolving and caching the primary-key column once at construction. `JsonFileRepository` ignores the individual ops and serializes the entire `entitiesById` map to the file in a single `File.writeText()` — the ops merely signal that a flush is due.

### Flush Semantics and Error Recovery

The flush is all-or-nothing for the backend that supports it (SQL transaction; atomic file write). A `ReentrantLock` (`flushLock`) serializes concurrent flush calls, ensuring `close()`'s final flush waits for any in-flight debounce flush to complete before draining the queue.

![Flush Error Recovery](./images/flush-error-recovery.svg)

On failure:
1. Any ops that arrived during the failed `writePending()` call are drained from the queue.
2. The original (pre-collapse) snapshot is **prepended** before the newly arrived ops, preserving chronological order.
3. A new debounce cycle is scheduled to retry (skipped if the repository is closing).
4. The exception is re-thrown so callers (`close()`) can observe the failure.

### Async Error Handler (`onError`)

Async failures used to be observable only through the logs. Every persistent repository now accepts an optional `onError` handler so callers can react to failures that would otherwise be swallowed inside a coroutine.

```kotlin
val repo = SqlRepository<Int, Album>(
    dataSource,
    Album_LirpTableDef,
    onError = LirpErrorHandler { throwable, ctx ->
        metrics.increment("lirp.flush.error", "repo" to ctx.repository)
        alerting.notify("${ctx.operation} on ${ctx.repository} failed: ${throwable.message}")
    }
)
```

- **Notify-only.** The framework logs the failure first, then invokes the handler. The handler observes and reacts; it cannot retry, abort, or otherwise alter control flow.
- **Opt-in, fully backward-compatible.** The parameter defaults to `null`. With no handler configured the behavior is exactly the previous log-only behavior — configuring `onError` is the only change in behavior.
- **Handler failures are swallowed.** An exception thrown by the handler is logged and discarded; a misbehaving handler can never break the framework (for example, it cannot kill the event-drain coroutine). Coroutine cancellation is rethrown rather than routed to the handler.

The handler is invoked for three failure surfaces, and a `CoroutineExceptionHandler` backstop is installed on the async scopes so an uncaught coroutine failure routes into the same path instead of vanishing:

| Surface | When | `LirpErrorContext.operation` |
|---------|------|------------------------------|
| Debounced persistence flush | `writePending()` ultimately fails for a flush cycle | `FLUSH` |
| Event-channel drain | A `flow.emit` in the publisher drain coroutine throws | `EMIT` |
| `subscribeAsync` action | A per-subscription async action throws (see below) | `EMIT` |

The handler receives the throwable plus a `LirpErrorContext(operation, entityIds, repository)`. The fields deliberately mirror the structured-logging MDC keys (`lirp.operation`, `lirp.entityId`, `lirp.repository`) so the callback and the accompanying log line describe the same failure. Only entity identity is included — never full entity field values — to avoid leaking payload data on error paths. For the batch flush surface `entityIds` is empty, because a single flush cycle covers many entities.

**Per-subscription handler.** `subscribeAsync(action, onError)` attaches an error handler scoped to that one subscription. It is independent of the repository-level handler: when the action throws, only the per-subscription handler is invoked; omitting it (the single-argument overload) keeps log-only behavior and does not fall through to the repository handler.

**Not routed to `onError`.** Optimistic-lock conflict-recovery per-attempt failures remain log-only and continue to surface through the existing `StandardCrudEvent.RecoveryFailed` event after the recovery attempts are exhausted (see [Optimistic Locking](SQL-Persistence#optimistic-locking)). Synchronous callback failures (`dispatchSync`) keep their existing catch-log-and-continue behavior.

### close() Guarantee

Calling `close()` performs a **synchronous final flush**:

1. The `closed` flag is set (blocks new enqueues from CRUD callers).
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

**Concurrency model:** CRUD callers and mutation callbacks run on arbitrary threads. They update in-memory state synchronously and enqueue ops lock-free. The debounce coroutines run on `Dispatchers.IO` and acquire `flushLock` before draining the queue. Reads are never blocked by writes, and writes are serialized to prevent queue corruption.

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

### Cross-Persistence Cascade & FK Semantics

DDD cascade modes declared on `@ToOneAggregate` and `@ToManyAggregates` references (see [DDD & Aggregates](DDD-and-Aggregates)) map onto each backend's native integrity mechanism. The intent is the same across backends; the enforcement point differs.

| Cascade mode | SQL realization ([SQL Schema & Relationships](SQL-Schema-and-Relationships)) | JSON realization ([JSON Persistence](JSON-Persistence)) |
|--------------|--------------------------------|------------------------|
| `CASCADE` | FK with `ON DELETE CASCADE` — children removed with the parent | Parent rewrite drops child references; orphaned children reconciled on load |
| `RESTRICT` | FK with `ON DELETE RESTRICT` — delete fails while children exist | `JsonFkPolicy.STRICT` — dangling reference at load throws `LirpDeserializationException` |
| `DETACH` | FK with `ON DELETE SET NULL` — child reference nulled | `JsonFkPolicy.LOG_AND_RECONCILE` — dangling collection IDs dropped, nullable scalar refs nulled, one warning per affected entity |
| `NONE` | No FK constraint emitted — integrity not enforced at the schema level | No reconciliation beyond the configured policy default |

`JsonFkPolicy` (verified values: `LOG_AND_RECONCILE` — the default — and `STRICT`) governs what happens when a referenced entity ID does not resolve to a live entity in the corresponding registry at load time. Reconciliation is treated as cleanup, not a domain mutation: no `CrudEvent` fires and `@Version` is never bumped when the policy adjusts an entity during load.

---

## See Also

- **[SQL Persistence](SQL-Persistence)** — Setup, configuration, annotations, CRUD, dialects
- **[JSON Persistence](JSON-Persistence)** — VolatileRepository, JsonFileRepository, debounced writes, reactive primitives
- **[Performance Benchmarks](Performance-Benchmarks)** — JMH measurements of the write pipeline and repository backends

---

**Previous: [DDD & Aggregates](DDD-and-Aggregates) | Next: [SQL Persistence](SQL-Persistence)**
