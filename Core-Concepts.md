# Core Concepts

This page covers the fundamental building blocks of LIRP: reactive entities, the `reactiveProperty()` delegate, the event system, and the two subscription models.

---

## Reactive Entities

Every domain entity in LIRP extends `ReactiveEntityBase<K, R>`, where `K` is the ID type and `R` is the concrete entity type. This base class wires up the publish-subscribe machinery automatically.

LIRP's entity model is a three-level interface chain, with `ReactiveEntityBase` as the concrete implementation base:

![Entity Class Hierarchy](./images/entity-hierarchy.svg)

- **`LirpEntity`** — marker interface with no members. Tags a class as a lirp entity.
- **`IdentifiableEntity`** — adds `id` (typed key) and `uniqueId` (string identifier unique across repositories). Also extends `Cloneable`.
- **`ReactiveEntity`** — adds pub-sub lifecycle: `subscribe`, `emitAsync`, `changes` Flow, `isClosed`, `close()`. Also implements `Flow.Publisher`. Publishers are lazily initialized — zero overhead for unobserved entities.
- **`ReactiveEntityBase`** — the abstract base class you extend. `mutateAndPublish` is the one-liner that property setters call to notify subscribers, capturing the immutable old and new scalar values of each changed field.

### The reactiveProperty Delegate

Observable properties are declared using the `reactiveProperty()` delegate factory. Assigning a new value to such a property captures the old scalar value, applies the change, and notifies all active subscribers with a `PropertyChanged` event carrying the immutable old and new values:

```kotlin
data class Product(override val id: Int, var name: String, initialPrice: Double = 0.0, initialStock: Int = 0) :
    ReactiveEntityBase<Int, Product>() {

    var price: Double by reactiveProperty(initialPrice)
    var stock: Int by reactiveProperty(initialStock)

    override val uniqueId = "product-$id"
    override fun clone() = Product(id, name, price, stock)
}
```

The `reactiveProperty(initialValue)` overload is used for simple properties where the initial value is passed through the constructor. A second overload accepts explicit getter and setter lambdas for properties that require a separate backing field (for example, `@Serializable` entities that need to exclude the delegate from serialization):

```kotlin
@Serializable
data class Product(override val id: Int, var name: String, val _price: Double = 0.0) :
    ReactiveEntityBase<Int, Product>() {

    @Transient
    override var price: Double by reactiveProperty({ _price }, { _price = it })

    override val uniqueId = "product-$id"
    override fun clone() = Product(id, name, _price)
}
```

If the assigned value equals the current value, the assignment is a no-op — no event is emitted and no subscribers are notified.

**Block-level mutations:** For complex mutations that change multiple fields atomically (for example, modifying a map or updating several properties as a unit), the `mutateAndPublish { }` block overload is retained:

```kotlin
fun applyDiscount(percent: Double) = mutateAndPublish {
    price = price * (1 - percent / 100)
    stock -= 1
}
```

### Required Overrides

Every entity must provide two overrides:

- **`uniqueId`** — a stable string identifier used by aggregate references and cross-repository operations. Typically `"${entityType}-$id"`.
- **`clone()`** — a deep copy used for whole-entity snapshots (conflict recovery, `CrudEvent` payloads, copy construction). It is no longer invoked per property assignment — `MutationEvent` payloads now carry immutable scalar values captured at assignment time rather than a cloned snapshot. When using `reactiveProperty()` delegates, `clone()` must call the primary constructor explicitly (e.g., `Product(id, name, price)`) rather than `copy()`, because `data class copy()` reads constructor parameters rather than delegate-backed property values.

### Entity Visibility

Entities may be declared `public` or `internal`. KSP-generated companions (`_LirpTableDef`, the reactive-property accessor, the raw initializer, index and aggregate-reference accessors) adopt the entity's **effective visibility** — the most restrictive visibility across the entity and any enclosing classes. This makes the common library pattern of a public interface backed by an `internal` concrete implementation work transparently:

```kotlin
interface AudioItem { val id: Int }

// internal implementation behind the public interface — generates internal companions
@PersistenceMapping(name = "audio_items")
internal data class MutableAudioItem(
    override val id: Int,
    var title: String,
) : AudioItem, ReactiveEntityBase<Int, MutableAudioItem>() {
    override val uniqueId = "audio-$id"
    override fun clone() = MutableAudioItem(id, title)
}
```

An entity that is explicitly annotated for persistence (`@PersistenceMapping`, `@Indexed`, `@Aggregate`, `@ReactiveEntityRef`) but resolves to `private` or `protected` visibility fails the build with a targeted diagnostic — generated companions cannot reference a private/protected type. Promote it to `internal` or `public`. Generated accessors also never reference `private` backing fields or `private` reactive-property delegates; those are skipped. See [Consuming LIRP → Troubleshooting](Consuming-LIRP#troubleshooting) for the exact messages.

### Event Suppression (`withEventsDisabled`)

Reactive property assignments normally emit `MutationEvent`s. For some workflows the emission is undesirable — for example, cloning an entity where setters would recurse into `mutateAndPublish`, or swapping in canonical state recovered from disk. `ReactiveEntity.withEventsDisabled { }` wraps a block, suppresses emission for the duration, and restores the prior state afterward (even if the block throws):

```kotlin
override fun clone(): Product = Product(id).apply {
    withEventsDisabled {
        name = this@Product.name
        price = this@Product.price
    }
}
```

Three methods on `ReactiveEntityBase` control event emission. `withEventsDisabled { }` is **public** (declared on the `ReactiveEntity` interface in `lirp-api/.../ReactiveEntity.kt`) and is the consumer-facing entry point. `disableEvents()` and `enableEvents()` are `protected` helpers intended for subclass use inside custom mutation helpers.

| Method | Visibility | Description |
|--------|------------|-------------|
| `disableEvents()` | `protected` | Suppresses emission until `enableEvents()` is called |
| `enableEvents()` | `protected` | Restores normal event emission |
| `withEventsDisabled { }` | `public` | Scoped suppression — restores state even if the block throws |

When events are disabled, `mutateAndPublish` and reactive property delegates still execute the mutation action, but skip the value-capture and event emission steps.

#### Use Cases

**1. Clone / copy construction (the original motivation).** Shown above. Without `withEventsDisabled`, every property setter on the new instance would call `mutateAndPublish`, which calls `clone()` again — infinite recursion.

**2. Conflict recovery / `applyRow` state swap.** When a persistent repository detects a concurrent write, it re-selects the canonical row from the database and applies it to the in-memory entity. The swap uses `withEventsDisabled` so no new `PendingUpdate` is enqueued for the swap itself — only the `Conflict` event is emitted (see [Transactional Boundaries](Transactional-Boundaries)). Consumers who need to re-hydrate an entity from an external source (for example, restore-from-disk after a reload) can apply the same pattern:

```kotlin
val diskSnapshot: Order = loadFromDisk(id)
order.withEventsDisabled {
    order.status = diskSnapshot.status
    order.total  = diskSnapshot.total
}
// A single manual emit can follow if downstream consumers need to observe the swap.
```

**3. Bulk mutation / no-event window.** During bulk imports, test fixtures, or multi-field atomic mutations where per-field events are noise, `withEventsDisabled` collapses the mutation window and lets the caller emit a single summary event afterward (or none at all):

```kotlin
entities.forEach { entity ->
    entity.withEventsDisabled {
        entity.field1 = import.field1
        entity.field2 = import.field2
        entity.field3 = import.field3
    }
}
```

#### Threading and Exception Safety

The `eventsDisabled` flag is per-entity-instance — suppression on one entity does not affect another. `withEventsDisabled` captures the prior flag value and restores it in a `finally` block, so the entity returns to its previous emission state even if the action throws. Concurrent mutation from a second thread during the suppressed window is still a classic race condition — synchronize externally if that matters for your use case.

---

## Entity ID Types

LIRP entity IDs must implement `Comparable<K>`. Common choices are `Int`, `Long`, `String`, and `java.util.UUID`. Each has trade-offs in declaration ergonomics, persistence shape, and distributed-system fit.

### Declaring an Entity with UUID IDs

```kotlin
import net.transgressoft.lirp.entity.ReactiveEntityBase
import java.util.UUID

class Tenant(
    override val id: UUID,
    val name: String
) : ReactiveEntityBase<UUID, Tenant>() {

    var active: Boolean by reactiveProperty(true)

    override val uniqueId = "tenant-$id"
    override fun clone() = Tenant(id, name).also { it.withEventsDisabled { it.active = active } }
}

val tenant = Tenant(id = UUID.randomUUID(), name = "Acme")
```

**When to choose `UUID` over `Long`/`Int`:**

- **Distributed generation:** clients or services can mint IDs without coordinating with a central sequence. Useful when entities originate offline or across multiple writers.
- **No sequence exposure:** record counts and growth rates aren't leaked by the ID space.
- **Seamless cross-system references:** UUIDs are portable across databases, services, and logs without reconciling sequence ranges.

Trade-offs:

- **Wider index keys** — 16 bytes vs 4–8 bytes for `Int`/`Long`. Acceptable for most workloads; relevant when an index is hot and cache-sensitive.
- **Less human-readable** — logs and debug output lose at-a-glance identifier recognition.

**Persistence behavior:**

- **SQL:** `UUID` properties map to `ColumnType.UuidType`, which becomes Exposed's `uuid()` column. In PostgreSQL this uses the native `uuid` type; in MySQL/MariaDB it is stored as `BINARY(16)`. See the [type mapping table](SQL-Mappings#supported-column-types) for the full list.
- **JSON:** `UUID` serializes as its standard string form (for example, `"550e8400-e29b-41d4-a716-446655440000"`).

`Int` and `Long` remain the right choice for scoped aggregates where a local sequence is fine, clear ID growth is valuable (for example, auto-incrementing order numbers), or when tight packing in hot indexes matters more than cross-system portability.

---

## Lazy Publisher Initialization

Entity publishers are only created when the first subscriber registers. Before that, the delegate checks whether any subscriber exists and skips event construction entirely — zero overhead for unobserved entities.

Entity lifecycle states:

| State | Condition | Publisher |
|-------|-----------|-----------|
| **Created** | No subscribers yet | Not allocated |
| **Active** | At least one subscriber | Exists, emitting events |
| **Dormant** | All subscribers cancelled | Shut down and nullified; reactivates on next `subscribe` |
| **Closed** | `close()` was called | Permanently released; `subscribe` throws `IllegalStateException` |

The transition from Dormant back to Active is transparent — the next `subscribe` call recreates the publisher without any caller intervention.

---

## Event System

When a property changes on a reactive entity, the mutation travels from the setter through the publisher to all registered subscribers:

![Event Flow](./images/event-flow.svg)

`FlowEventPublisher` supports two subscription transports:
- **Synchronous** (`subscribe`): callbacks run inline on the emitting thread before `emitAsync` returns. A slow or throwing sync callback delays the emitting thread; exceptions in sync callbacks are caught and logged so other callbacks still receive the event. Reentrant events from a sync callback on the same publisher are queued and drained breadth-first after the current dispatch completes (a callback that unconditionally re-mutates the same publisher creates an infinite loop and hangs).
- **Asynchronous** (`subscribeAsync`): actions run on a coroutine dispatcher. A slow async subscriber does not block the emitting thread or other subscribers.

The async bridge (Channel + SharedFlow) is created lazily on the first call to `subscribeAsync`, `changes`, or `subscribe(Flow.Subscriber)`. A publisher with only sync subscribers allocates no coroutine machinery.

LIRP has two event hierarchies:

### CrudEvent — emitted by repositories

`CrudEvent` is published by repositories when entities are added or removed. It carries a map of affected entities keyed by their ID.

| Type | Trigger | `entities` payload |
|------|---------|-------------------|
| `CREATE` | `add()` | The entity that was added |
| `DELETE` | `remove()`, `removeAll()`, `clear()` | Entities that were removed |
| `UPDATE` | Replacement (`add()` over an existing id), JSON reload, or — only with `SqlRepository` — in-place entity mutation (see note) | Affected entities (for the mutation case, `oldEntities` is a post-mutation clone, not a pre-mutation snapshot) |
| `READ` | `search()` query | Entities returned by the search |

**`UPDATE` on in-place mutation is repository-specific.** When an entity's reactive property changes in place (not via `add()`/`remove()`), whether the repository republishes that as a `CrudEvent.UPDATE` depends on the implementation:

- `VolatileRepository` and `JsonFileRepository` do **not** emit `UPDATE` on in-place mutation — observe such changes through the entity's own `MutationEvent` (`PropertyChanged`/`BatchChanged`), which is the contract for property-level change tracking. (`JsonFileRepository` still persists the change via its debounced write; that write is not signalled as a `CrudEvent`.)
- `SqlRepository` **does** emit `UPDATE` on in-place mutation, via its `onEntityMutated` override, so repository-level subscribers (e.g. projection maps) can react over the `CrudEvent` channel without holding per-entity subscriptions.

Custom `PersistentRepositoryBase` subclasses can opt in to the same behaviour by overriding `onEntityMutated` to call `publisher.emitAsync(StandardCrudEvent.Update(entity, entity.clone()))`. The base implementation is a no-op.

```kotlin
// Accessing entities in a CrudEvent
repo.subscribe(CrudEvent.Type.CREATE) { event ->
    val added: Map<Int, Product> = event.entities
    println("Added products: ${added.values}")
}

repo.subscribe(CrudEvent.Type.DELETE) { event ->
    println("Removed: ${event.entities.values.map { it.name }}")
}
```

### MutationEvent — emitted by entities

`MutationEvent<K, R>` is published by an entity whenever a reactive property changes. The base interface carries only the mutated entity and a discriminating type:

- `entity: R` — the mutated entity
- `type: MutationEvent.Type` — one of `MUTATE` (301), `PROPERTY_CHANGED` (302), `BATCH_CHANGED` (303)

The before/after values of a change are no longer reconstructed from a full entity snapshot. Instead they are carried as **immutable scalars captured synchronously at assignment time** by the typed subtypes below. The previous design took a `clone()` of the entity on every mutation to produce an `oldEntity` snapshot; that clone has been **removed from the property-setter hot path**. Two benefits follow: deferred or async subscribers always see the values that were current at mutation time (no drift if the entity mutates again before the event is processed), and the per-mutation entity-clone allocation is eliminated.

#### Typed subtypes

- **`PropertyChanged<K, R, V>`** — emitted on a **single** reactive property assignment. Direct subtype of `MutationEvent` and a **sibling** of `AggregateMutationEvent`. `type == PROPERTY_CHANGED`. Carries:
  - `entity: R`, `property: KProperty1<R, V>`
  - `oldValue: V`, `newValue: V`
  - `versionAtMutation: Long?`, `oldIndexKey: Any?`, `newIndexKey: Any?`
- **`BatchChanged<K, R>`** — emitted **exactly once** at the end of a `mutateAndPublish { }` block that net-changed at least one field (suppressed entirely when no field net-changed). `type == BATCH_CHANGED`. Carries:
  - `entity: R`, `changes: List<FieldChange<R, *>>`
  - `versionAtMutation: Long?`, `oldIndexKey: Any?`, `newIndexKey: Any?`
- **`FieldChange<R, V>`** — immutable per-field carrier inside a batch: `property: KProperty1<R, V>`, `oldValue: V`, `newValue: V`.
- **`ReactiveMutationEvent<K, R>`** — still exists with `type == MUTATE` (301). It now carries only `entity` (its old/new snapshot pair is gone) and is used by code paths that don't need per-property detail.

#### Consuming events

Read the before/after values by pattern-matching on the concrete subtype rather than reaching for `oldEntity`/`newEntity`:

```kotlin
product.subscribe { event: MutationEvent<Int, Product> ->
    when (event) {
        is PropertyChanged<*, *, *> ->
            println("${event.property.name}: ${event.oldValue} -> ${event.newValue}")
        is BatchChanged<*, *> ->
            event.changes.forEach { println("${it.property.name}: ${it.oldValue} -> ${it.newValue}") }
        else -> { /* ReactiveMutationEvent / AggregateMutationEvent — only event.entity is available */ }
    }
}
```

Within the `is PropertyChanged<*, *, *>` branch the compiler smart-casts the event; `event.oldValue` / `event.newValue` read as `Any?` because the value type `V` is star-projected. When the property and its value type are known, an explicit `event as PropertyChanged<Int, Product, Double>` recovers the typed value.

To avoid that star projection and cast entirely when you only care about a single named property, use the typed [`subscribeToProperty`](#typed-per-property-subscriptions) overload — it fixes the value type from the property reference, so the callback receives `old`/`new` already typed with no `as` cast.

---

## Repository-Level Subscriptions

Subscribe to a repository to observe all CRUD operations on the collection. One subscription covers all entities currently and future in the repository:

```kotlin
@LirpRepository
class ProductRepository : VolatileRepository<Int, Product>("Products") {
    fun create(id: Int, name: String): Product {
        val product = Product(id, name)
        add(product)
        return product
    }
}

val repo = ProductRepository()

// Observe additions
repo.subscribe(CrudEvent.Type.CREATE) { event ->
    println("Product added: ${event.entities.values.first().name}")
}

// Observe removals
repo.subscribe(CrudEvent.Type.DELETE) { event ->
    println("Products removed: ${event.entities.size}")
}

repo.create(1, "Widget")   // triggers the CREATE subscriber
repo.create(2, "Gadget")   // triggers the CREATE subscriber again
```

Repository subscriptions are useful when you need to react to the collection as a whole — for example, invalidating a cache or triggering downstream processing whenever any entity changes.

### Repository Lifecycle

Every repository follows the same lifecycle from construction to close:

![Repository Lifecycle](./images/repository-lifecycle.svg)

For `VolatileRepository`, the persist step is absent — mutations emit events only. For `JsonFileRepository` and `SqlRepository`, the persist step is a debounced write: multiple mutations within the debounce window coalesce into a single backend write (see [Persistence → Write Pipeline](Persistence#write-pipeline)). On `close()`, the repository deregisters from its `LirpContext` so the entity-type slot becomes available for a new instance.

---

## Entity-Level Subscriptions

Subscribe directly to a single entity instance to observe its property changes. The publisher activates lazily on the first `subscribe` call:

```kotlin
val repo = ProductRepository()
val product = repo.create(1, "Widget")

// Publisher is created here — not before
val subscription = product.subscribe { event ->
    if (event is PropertyChanged<*, *, *>)
        println("${event.property.name}: ${event.oldValue} -> ${event.newValue}")
}

product.price = 29.99   // prints: price: 0.0 -> 29.99
product.price = 49.99   // prints: price: 29.99 -> 49.99

product.stock = 100     // also triggers — any reactiveProperty assignment fires the same subscription
```

Entity-level subscriptions are useful when you need fine-grained control: react only to changes on a specific instance, or differentiate between which property changed by inspecting `event.property` on a `PropertyChanged` event.

---

## Subscription Lifecycle

Every `subscribe` call returns a `LirpEventSubscription` handle. Cancel it to stop receiving events for that specific subscription:

```kotlin
val subscription = product.subscribe { event ->
    if (event is PropertyChanged<*, *, *>) println("Price: ${event.newValue}")
}

product.price = 10.0   // notifies
subscription.cancel()
product.price = 20.0   // no notification
```

When all subscriptions on an entity are cancelled, the entity transitions to **Dormant** and the publisher is shut down automatically. It will be recreated transparently on the next `subscribe`.

### Closing an Entity

`ReactiveEntity` implements `AutoCloseable`. Calling `close()` permanently terminates the entity — the publisher is released and all subsequent `subscribe` calls throw `IllegalStateException`. This is a terminal operation:

```kotlin
product.close()
product.subscribe { ... }  // throws IllegalStateException
```

Use `close()` when an entity is being discarded to ensure timely resource cleanup, rather than waiting for garbage collection.

---

## Choosing Between `subscribe` and `subscribeAsync`

LIRP offers two subscription transports. Use the one that fits the work:

| Transport | Method | Delivery | Use when |
|-----------|--------|----------|----------|
| **Synchronous** | `subscribe { }` | Inline on the emitting thread, before the mutation returns | Fast in-process work: cache invalidation, audit appends, in-memory index maintenance — anything that must be consistent immediately after the property assignment |
| **Asynchronous** | `subscribeAsync { }` | On a coroutine dispatcher after the mutation returns | Slow, blocking, or remote work (database writes, HTTP calls, fan-out notifications) — anything that must not block the writer |

```kotlin
// Sync — runs immediately on the thread that assigns `price`
product.subscribe { event ->
    localIndex.invalidate(product.id)   // microseconds, must be visible before the next read
}

// Async — runs on a coroutine after the assignment returns
product.subscribeAsync { event ->
    auditService.record(event)   // may do I/O; must not block the writer
}
```

**Observing async subscriber failures.** When a sync callback throws, the exception is caught and logged inline so the other callbacks still receive the event. An async subscriber runs on a coroutine after the mutation returns, so a throw there would otherwise be swallowed inside the dispatcher. Pass an optional handler to be notified — after the framework logs — when that subscriber's action throws:

```kotlin
product.subscribeAsync(
    action = { event -> auditService.record(event) },
    onError = LirpErrorHandler { throwable, ctx ->
        alerting.notify("subscriber on ${ctx.repository} failed: ${throwable.message}")
    }
)
```

The handler is scoped to that one subscription and is independent of any repository-level handler; the single-argument `subscribeAsync { … }` overload keeps log-only behavior. The same `LirpErrorHandler` mechanism also surfaces persistence-flush and event-emission failures when configured on a repository. See [Async Error Handler (`onError`)](Persistence#async-error-handler-onerror) for the full contract, the `LirpErrorContext` payload, and the `LirpOperation` surfaces.

**Reentrancy:** if a sync callback calls `emitAsync` on the same publisher from the same thread, the reentrant event is queued and drained breadth-first after the current dispatch cycle. Two subscribers each receive the original event before either receives the reentrant event. A callback that always re-mutates the same publisher without a terminal condition will loop forever and hang the emitting thread — there is no depth cap.

**Replay and lazy bridge init:** `subscribeAsync` and `changes` arm the async bridge lazily. Events emitted before the first `subscribeAsync`/`changes` call are not buffered for replay. If you use `PublisherConfig.withReplay(n)` and need events buffered from startup, access `publisher.changes` once at initialization to arm the bridge before any emits occur.

---

## Collection Change Events

When an entity holds a `mutableAggregateList` or `mutableAggregateSet` delegate, mutations on that collection emit a specialized event rather than a plain `ReactiveMutationEvent`. The owning entity emits an `AggregateMutationEvent` whose `childEvent` is a `CollectionChangeEvent<E>`, carrying a precise diff of what was added and removed.

### CollectionChangeEvent.Type

| Type | Code | Trigger | `added` | `removed` |
|------|------|---------|---------|-----------|
| `ADD` | 401 | `add(e)` / `addAll(es)` | added elements | empty |
| `REMOVE` | 402 | `remove(e)` / `removeAll(es)` | empty | removed elements |
| `REPLACE` | 403 | `set(index, e)` | `[newElement]` | `[oldElement]` |
| `CLEAR` | 404 | `clear()` | empty | all prior elements |

Event type codes are in the 400 range, separate from `CrudEvent` codes (100–900) and `MutationEvent.Type.MUTATE` (301).

### Diff Payload

Each `CollectionChangeEvent` carries:

- `added: List<E>` — elements inserted in this operation (empty for REMOVE and CLEAR)
- `removed: List<E>` — elements removed in this operation (empty for ADD)

### Bulk Operation Guarantees

- `addAll(collection)` and `removeAll(collection)` each emit exactly one `CollectionChangeEvent`, not one per element
- `clear()` on an already-empty collection emits no event

### How Events Are Wrapped

`CollectionChangeEvent` is always wrapped inside an `AggregateMutationEvent`, where `refName` identifies the collection property that changed:

```kotlin
playlist.subscribe { event ->
    when (event) {
        is AggregateMutationEvent -> when (val child = event.childEvent) {
            is CollectionChangeEvent<*> -> println("Collection '${event.refName}' changed: +${child.added.size} -${child.removed.size}")
            is MutationEvent<*, *> -> println("Child '${event.refName}' property mutated")
        }
        else -> println("Direct mutation on playlist")
    }
}
```

### Layered Subscription API

LIRP provides a layered API for subscribing to entity events. The first three extensions select *which kinds* of event you receive; `subscribeToProperty` narrows further to a *single named property* and delivers it with a statically typed value:

| Extension | Receives |
|-----------|---------|
| `subscribe {}` | All events: property mutations, collection changes, bubble-up |
| `subscribeToMutations {}` | `ReactiveMutationEvent` only — direct property mutations, excludes `AggregateMutationEvent` |
| `subscribeToCollectionChanges(refName?) {}` | `CollectionChangeEvent` only — optionally filtered by collection property name |
| `subscribeToProperty(prop) { old, new -> }` | `PropertyChanged` for a single named property, with `old`/`new` typed from the property reference |

```kotlin
// All events
entity.subscribe { event -> ... }

// Property mutations only
entity.subscribeToMutations { event ->
    when (event) {
        is PropertyChanged<*, *, *> -> println("${event.property.name}: ${event.oldValue} -> ${event.newValue}")
        is BatchChanged<*, *> -> event.changes.forEach { println("${it.property.name}: ${it.oldValue} -> ${it.newValue}") }
        else -> println("mutated: ${event.entity}")   // ReactiveMutationEvent — only entity available
    }
}

// All collection changes
entity.subscribeToCollectionChanges { event ->
    println("Type: ${event.type}, Added: ${event.added}, Removed: ${event.removed}")
}

// Specific collection only
entity.subscribeToCollectionChanges("tracks") { event ->
    println("Tracks changed: +${event.added.size} -${event.removed.size}")
}
```

### Typed Per-Property Subscriptions

`subscribeToProperty` is an additive layer over the existing `subscribe` seam that observes a **single named property** with a **statically typed** callback. The value type is fixed from the `KProperty1` argument, so the call site needs no `PropertyChanged<*, *, *>` star projection and no unchecked cast — the cost that `subscribe {}` otherwise imposes when you only care about one property's old/new value.

It comes in two forms, distinguished by lambda arity (Kotlin overload resolution picks the right one; the event form is exposed to the JVM as `subscribeToPropertyEvent`):

```kotlin
// Value form — old and new arrive already typed as the property's value type (here: String)
val sub = product.subscribeToProperty(Product::name) { old, new ->
    println("name: $old -> $new")
}

// Event form — receive the full PropertyChanged event for metadata
// (versionAtMutation, index-key fields) beyond old/new
product.subscribeToProperty(Product::name) { event ->
    println("name changed at version ${event.versionAtMutation}: ${event.oldValue} -> ${event.newValue}")
}

sub.cancel()   // returns a LirpEventSubscription, cancelled like any other
```

Only `PropertyChanged` events whose property **name** matches the supplied reference invoke the callback; assignments to other properties are ignored. Matching is by `.name`, not reference equality — the delegate machinery emits a concrete-class `KProperty1` (`MutableProduct::name`) while callers usually pass an interface-level reference (`Product::name`); the two are not reference-equal but share the same name. The closed-entity `check(!isClosed)` guard is inherited from `subscribe` — a closed entity throws `IllegalStateException`.

For a `BatchChanged` event, `changesOf` pulls the typed entries for one property out of the batch:

```kotlin
product.subscribe { event ->
    if (event is BatchChanged<*, *>) {
        @Suppress("UNCHECKED_CAST")
        val batch = event as BatchChanged<Int, Product>
        batch.changesOf(Product::price).forEach { println("price: ${it.oldValue} -> ${it.newValue}") }
    }
}
```

A property may appear more than once in a batch when reassigned several times inside a `mutateAndPublish` block — each reassignment is its own `FieldChange`. An empty list means the property was not touched (a correct result, not an error).

For bubble-up (`AggregateMutationEvent`), `childPropertyChanged` unwraps a child's typed `PropertyChanged` from the parent's event without a manual `is`-cast on `childEvent`, returning `null` on a name mismatch:

```kotlin
playlist.subscribe { event ->
    if (event is AggregateMutationEvent<*, *>) {
        @Suppress("UNCHECKED_CAST")
        val agg = event as AggregateMutationEvent<Int, Playlist>
        agg.childPropertyChanged(Track::title)
            ?.let { println("track title: ${it.oldValue} -> ${it.newValue}") }
    }
}
```

`childPropertyChanged` only unwraps an already-bubbled event — it does not traverse aggregate references to find a child. To receive typed callbacks from a child directly, call `subscribeToProperty` on the child entity itself.

> Matching is name-based, so two unrelated entity types that share a property name (`name`, `title`, `id`) both pass the filter. Within a single entity's event stream this is unambiguous; when unwrapping a heterogeneous bubble-up stream, pass the property reference of the child type you actually expect.

### Migration Note

`AggregateMutationEvent.childEvent` was widened from `MutationEvent<*, *>` to `LirpEvent<*>` to accommodate `CollectionChangeEvent` (which is not a `MutationEvent`). Subscribers that previously cast `childEvent` to `MutationEvent<*, *>` must now use an `is` check:

```kotlin
// Before (breaks compilation after widening):
val mutationChild = event.childEvent as MutationEvent<*, *>

// After:
when (val child = event.childEvent) {
    is MutationEvent<*, *> -> { /* property-level bubble-up */ }
    is CollectionChangeEvent<*> -> { /* collection diff */ }
}
```

---

## Modules

LIRP is a multi-module build with a strict API/implementation boundary. Dependencies flow downward from the pure-interface `lirp-api`:

![Module Dependency](./images/module-dependency.svg)

`lirp-api` → `lirp-core` / `lirp-sql-api` → `lirp-sql` / `lirp-fx`, plus `lirp-ksp`, the Gradle plugin, and benchmarks. `lirp-api` carries no internal dependencies; concrete repositories and entities live in `lirp-core` and the backend modules.

---

## Aggregate Reference Resolution

When an entity declares an `@Aggregate` field, `AggregateRefDelegate` resolves the reference live by querying the appropriate registry from `LirpContext` — there is no cache, so removing the referenced entity makes the next `resolve()` return `Optional.empty()`.

![Aggregate Reference Resolution](./images/aggregate-resolution.svg)

Cascade modes, bubble-up, and the full resolution model are covered on [DDD & Aggregates](DDD-and-Aggregates).

---

## Next Steps

- Observe related entities across an aggregate boundary: [DDD & Aggregates](DDD-and-Aggregates)
- Persist entities to disk with automatic JSON serialization: [Persistence](Persistence)

**Previous:** [Home](Home) | **Next:** [DDD & Aggregates](DDD-and-Aggregates)
