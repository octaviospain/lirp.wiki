# Core Concepts

This page covers the fundamental building blocks of LIRP: reactive entities, the `reactiveProperty()` delegate, the event system, and the two subscription models.

---

## Reactive Entities

Every domain entity in LIRP extends `ReactiveEntityBase<K, R>`, where `K` is the ID type and `R` is the concrete entity type. This base class wires up the publish-subscribe machinery automatically.

### The reactiveProperty Delegate

Observable properties are declared using the `reactiveProperty()` delegate factory. Assigning a new value to such a property captures the pre-mutation state, applies the change, and notifies all active subscribers:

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
- **`clone()`** — a deep copy that captures pre-mutation state for event payloads. When using `reactiveProperty()` delegates, `clone()` must call the primary constructor explicitly (e.g., `Product(id, name, price)`) rather than `copy()`, because `data class copy()` reads constructor parameters rather than delegate-backed property values.

### Event Suppression for Clone

When `clone()` needs to set reactive properties on the copy, the setters would normally trigger `mutateAndPublish`, which calls `clone()` again — causing infinite recursion. The `withEventsDisabled {}` block suppresses event emission while still executing the mutation:

```kotlin
override fun clone(): Product = Product(id).apply {
    withEventsDisabled {
        name = this@Product.name
        price = this@Product.price
    }
}
```

Three protected methods are available on `ReactiveEntityBase`:

| Method | Description |
|--------|-------------|
| `disableEvents()` | Suppresses emission until `enableEvents()` is called |
| `enableEvents()` | Restores normal event emission |
| `withEventsDisabled { }` | Scoped suppression — restores state even if the block throws |

When events are disabled, `mutateAndPublish` and reactive property delegates still execute the mutation action, but skip the clone-compare and event emission steps.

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

LIRP has two event hierarchies:

### CrudEvent — emitted by repositories

`CrudEvent` is published by repositories when entities are added or removed. It carries a map of affected entities keyed by their ID.

| Type | Trigger | `entities` payload |
|------|---------|-------------------|
| `CREATE` | `add()` | The entity that was added |
| `DELETE` | `remove()`, `removeAll()`, `clear()` | Entities that were removed |
| `UPDATE` | JSON reload or replacement | Entities before and after change |
| `READ` | `search()` query | Entities returned by the search |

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

`MutationEvent` is published by an entity whenever a reactive property changes. It carries both the state before and after the change:

```kotlin
product.subscribe { event: MutationEvent<Int, Product> ->
    println("Before: name=${event.oldEntity.name}, price=${event.oldEntity.price}")
    println("After:  name=${event.newEntity.name}, price=${event.newEntity.price}")
}
```

`newEntity` and `oldEntity` are snapshots — safe to read after the event is received, even if the product mutates again.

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

---

## Entity-Level Subscriptions

Subscribe directly to a single entity instance to observe its property changes. The publisher activates lazily on the first `subscribe` call:

```kotlin
val repo = ProductRepository()
val product = repo.create(1, "Widget")

// Publisher is created here — not before
val subscription = product.subscribe { event ->
    println("${event.oldEntity.price} -> ${event.newEntity.price}")
}

product.price = 29.99   // prints: 0.0 -> 29.99
product.price = 49.99   // prints: 29.99 -> 49.99

product.stock = 100     // also triggers — any reactiveProperty assignment fires the same subscription
```

Entity-level subscriptions are useful when you need fine-grained control: react only to changes on a specific instance, or differentiate between which property changed by comparing `oldEntity` and `newEntity`.

---

## Subscription Lifecycle

Every `subscribe` call returns a `LirpEventSubscription` handle. Cancel it to stop receiving events for that specific subscription:

```kotlin
val subscription = product.subscribe { event ->
    println("Price: ${event.newEntity.price}")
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

## Next Steps

- Observe related entities across an aggregate boundary: [DDD & Aggregates](DDD-and-Aggregates)
- Persist entities to disk with automatic JSON serialization: [Persistence](Persistence)

**Previous:** [Home](Home) | **Next:** [DDD & Aggregates](DDD-and-Aggregates)
