# DDD & Aggregates

This page covers LIRP's Domain-Driven Design features: aggregate references, collection references, bubble-up event propagation, cascade configuration, and zero-config repository registration.

---

## Aggregate References

In DDD, an aggregate root owns and controls access to related entities. LIRP models these relationships with the `@Aggregate` annotation combined with the `aggregate()` property delegate.

An aggregate reference holds the ID of the referenced entity and resolves it lazily from the registered repository. No foreign-key fields or join queries — just a property that looks like any other:

```kotlin
data class Category(override val id: Int, var label: String, initialDescription: String = "") :
    ReactiveEntityBase<Int, Category>() {

    var description: String by reactiveProperty(initialDescription)

    override val uniqueId = "category-$id"
    override fun clone() = Category(id, label, description)
}

data class Product(override val id: Int, var name: String, val categoryId: Int, initialPrice: Double = 0.0) :
    ReactiveEntityBase<Int, Product>() {

    var price: Double by reactiveProperty(initialPrice)

    @Aggregate(bubbleUp = true, onDelete = CascadeAction.DETACH)
    val category by aggregate<Int, Category> { categoryId }

    override val uniqueId = "product-$id"
    override fun clone() = Product(id, name, categoryId, price)
}
```

The `aggregate<Int, Category> { categoryId }` delegate:
- Takes the key type (`Int`) and the referenced entity type (`Category`)
- Takes a lambda that returns the current ID from the owning entity (`{ categoryId }`)
- Implements the `ReactiveEntityReference<Int, Category>` interface

The delegate is bound to the `Category` registry automatically when `Product` is added to its repository.

> **KSP required:** `@Aggregate` requires the `lirp-ksp` processor applied via the KSP Gradle plugin. Without it, the annotation has no effect at runtime.

---

## Reference Resolution

Call `resolve()` on the reference property to look up the referenced entity from its repository:

```kotlin
@LirpRepository
class CategoryRepository : VolatileRepository<Int, Category>("Categories") {
    fun create(id: Int, label: String): Category {
        val category = Category(id, label)
        add(category)
        return category
    }
}

@LirpRepository
class ProductRepository : VolatileRepository<Int, Product>("Products") {
    fun create(id: Int, name: String, categoryId: Int): Product {
        val product = Product(id, name, categoryId)
        add(product)
        return product
    }
}

val categoryRepo = CategoryRepository()
val productRepo = ProductRepository()

val electronics = categoryRepo.create(1, "Electronics")
val product = productRepo.create(10, "Laptop", categoryId = 1)

// Resolution looks up the Category from its registered repository
val resolved: Optional<Category> = product.category.resolve()
resolved.ifPresent { println("Category: ${it.label}") }  // prints: Category: Electronics
```

`resolve()` always performs a fresh lookup — there is no caching. If the referenced entity is removed from its repository after the product was added, `resolve()` returns `Optional.empty()`.

The delegate must be bound before `resolve()` can return a result. Binding happens automatically when the owning entity (`Product`) is first added to a repository.

---

## Bubble-Up Propagation

When `bubbleUp = true` on `@Aggregate`, mutations to the referenced entity are forwarded to the referencing entity's subscribers as `AggregateMutationEvent`. This lets Product subscribers react to Category changes without subscribing to the Category directly:

```kotlin
val product = productRepo.create(10, "Laptop", categoryId = 1)

product.subscribe { event ->
    when (event) {
        is AggregateMutationEvent -> {
            println("Aggregate ref '${event.refName}' changed")
            // Access the child mutation via event.childEvent
            val childEvent = event.childEvent
            println("  Category before: ${(childEvent.oldEntity as Category).label}")
            println("  Category after:  ${(childEvent.newEntity as Category).label}")
        }
        else -> println("Product mutated: ${event.newEntity.name}")
    }
}

electronics.label = "Consumer Electronics"
// prints:
// Aggregate ref 'category' changed
//   Category before: Electronics
//   Category after:  Consumer Electronics
```

`AggregateMutationEvent` extends `MutationEvent`. Subscribers that do not need to distinguish bubble-up events from direct mutations can ignore the `when` check and receive both kinds transparently.

**Propagation is single-level:** if `A` references `B` which references `C`, a mutation in `C` notifies `B`'s subscribers but does not reach `A`'s subscribers.

---

## Collection References

When an entity holds a collection of related IDs, use `aggregateList` (ordered, allows duplicates) or `aggregateSet` (unique elements) instead of `aggregate`. Both implement `ReactiveEntityCollectionReference` and are resolved via `resolveAll()`.

### aggregateList

Returns a `List<E>` preserving the order and duplicates of the ID provider:

```kotlin
class Playlist(override val id: Long, val name: String, val trackIds: List<Int>) :
    ReactiveEntityBase<Long, Playlist>() {

    @Aggregate(onDelete = CascadeAction.CASCADE)
    @Transient
    val tracks by aggregateList<Int, Track> { trackIds }

    override val uniqueId = "playlist-$id"
    override fun clone() = copy()
}

val tracks: List<Track> = playlist.tracks.resolveAll()
```

### aggregateSet

Returns a `Set<E>` — elements are unique, order is not guaranteed:

```kotlin
class Artist(override val id: Long, val name: String, val albumIds: Set<Int>) :
    ReactiveEntityBase<Long, Artist>() {

    @Aggregate(onDelete = CascadeAction.NONE)
    @Transient
    val albums by aggregateSet<Int, Album> { albumIds }

    override val uniqueId = "artist-$id"
    override fun clone() = copy()
}

val albums: Set<Album> = artist.albums.resolveAll()
```

### Cascade for collection references

The `onDelete` parameter works the same as for single references. The **default cascade for collection references is `NONE`** — unlike `DETACH` for single references:

| CascadeAction | Single ref default | Collection ref default | Behaviour |
|---------------|-------------------|------------------------|-----------|
| DETACH | default | — | Cancels bubble-up subscription |
| CASCADE | — | — | Removes each referenced entity |
| RESTRICT | — | — | Blocks deletion if referenced |
| NONE | — | default | No action |

### mutableAggregateList and mutableAggregateSet

Use these variants when the collection must support runtime `add`/`remove`/`clear` operations. Unlike the read-only delegates, mutable delegates own their backing ID store and can write changes back to the entity's serializable field via an optional `idSetter` lambda. After registry binding, any mutation also triggers a `MutationEvent` on the owning entity.

```kotlin
class Playlist(override val id: Long, val name: String, var trackIds: MutableList<Int> = mutableListOf()) :
    ReactiveEntityBase<Long, Playlist>() {

    @Aggregate(onDelete = CascadeAction.CASCADE)
    @Transient
    val tracks by mutableAggregateList<Int, Track>(
        idProvider = { trackIds },
        idSetter = { trackIds = it.toMutableList() }
    )

    override val uniqueId = "playlist-$id"
    // Deep-copy required: without it, mutateAndPublish equality check always returns true
    override fun clone() = Playlist(id, name, ArrayList(trackIds))
}

// Runtime mutations — ID is tracked, MutationEvent emitted
playlist.tracks.add(newTrack)
playlist.tracks.remove(oldTrack)
```

`mutableAggregateList` preserves order and allows duplicate IDs. `mutableAggregateSet` uses a `LinkedHashSet` (insertion-ordered, unique IDs).

**idSetter requirement:** The `idSetter` is optional. If omitted, mutations update the in-memory delegate state but are NOT written back to the entity field. The entity will not serialize the runtime-mutated IDs. Always provide `idSetter` when persistence is required.

**Deep-copy requirement:** Entities using mutable collection delegates MUST deep-copy the backing ID field in `clone()`. Without a deep copy, the `mutateAndPublish` before/after equality check always returns `true` and mutation events are silenced. Use `ArrayList(trackIds)` or `LinkedHashSet(albumIds)` in `clone()`.

### Limitations

- **Bubble-up is not supported** for collection references. Only single `aggregate()` delegates support `bubbleUp = true`.
- **KSP required:** The `lirp-ksp` processor must be applied. It generates `collectionEntries` in the KSP-produced `LirpRefAccessor` class, which `RegistryBase` uses to bind and cascade the collection delegates automatically. KSP recognizes both immutable (`aggregateList`/`aggregateSet`) and mutable (`mutableAggregateList`/`mutableAggregateSet`) delegates — no hand-written accessor needed for either variant. All four cascade modes and `bubbleUp` rejection apply identically to both.

---

## Cascade Configuration

`@Aggregate` accepts an `onDelete` parameter that controls what happens when the referencing entity (`Product`) is removed from its repository:

### CascadeAction.DETACH (default)

Cancels any active bubble-up subscription to the referenced entity. The referenced entity remains in its own repository untouched:

```kotlin
@Aggregate(bubbleUp = true, onDelete = CascadeAction.DETACH)
val category by aggregate<Int, Category> { categoryId }
```

### CascadeAction.CASCADE

Removes the referenced entity from its own repository when the referencing entity is deleted. Useful for owned relationships where the child has no meaning without the parent:

```kotlin
@Aggregate(onDelete = CascadeAction.CASCADE)
val thumbnail by aggregate<Int, ProductImage> { thumbnailId }
```

Deletion is unconditional — no reference counting. If multiple products reference the same image, each deletion will attempt to remove it independently.

### CascadeAction.RESTRICT

Prevents deletion if the referenced entity is still referenced by other entities. Throws `IllegalStateException` at deletion time:

```kotlin
@Aggregate(onDelete = CascadeAction.RESTRICT)
val primarySupplier by aggregate<Int, Supplier> { supplierId }
```

Use `RESTRICT` to enforce referential integrity at the application level — protecting shared entities from accidental removal.

### CascadeAction.NONE

Takes no action on the referenced entity and leaves any active bubble-up subscription in place. Bubble-up cleanup becomes the caller's responsibility:

```kotlin
@Aggregate(onDelete = CascadeAction.NONE)
val auditLog by aggregate<Long, AuditLog> { auditLogId }
```

---

## @LirpRepository Auto-Discovery

Annotating a repository class with `@LirpRepository` and applying the KSP plugin enables automatic registration at construction time:

```kotlin
@LirpRepository
class ProductRepository : VolatileRepository<Int, Product>("Products") {
    fun create(id: Int, name: String, categoryId: Int): Product {
        val product = Product(id, name, categoryId)
        add(product)
        return product
    }
}
```

When `ProductRepository()` is constructed:
1. The KSP-generated `ProductRepository_LirpRegistryInfo` class is found via a convention-based class lookup
2. It provides the entity class (`Product`) to register against
3. The repository is registered in the active `LirpContext`

After registration, `aggregate` delegates on `Product` entities can be resolved against the `ProductRepository` — no manual wiring.

**Duplicate registration** for the same entity type throws `IllegalStateException` at construction time. Calling `close()` on the repository deregisters it, allowing a new instance to be created.

---

## LirpContext Scoping

Repositories register themselves in a `LirpContext`. The default context (`LirpContext.default`) is a shared singleton used by all repositories constructed without an explicit context — this is the normal case for production code:

```kotlin
// Production: repositories register into LirpContext.default automatically
val categoryRepo = CategoryRepository()
val productRepo = ProductRepository()

// aggregate resolution works because both repos are in the same context
```

### Test Isolation

`LirpContext` is an `internal` class — it is not part of the public API and cannot be instantiated directly from consumer code. For test isolation, the recommended approach is to manage repository lifetimes explicitly using `close()`:

```kotlin
// After each test: close repositories to deregister them from LirpContext.default
afterEach {
    productRepo.close()
    categoryRepo.close()
}
```

Closing a `@LirpRepository`-annotated repository automatically deregisters it. The next test that creates a new instance gets a clean registration slot.

Alternatively, multiple independent repository instances can coexist if each test creates its own set and closes them after:

```kotlin
// Each test creates fresh repositories — no shared state between tests
val categoryRepo = CategoryRepository()
val productRepo = ProductRepository()

// ... test logic ...

productRepo.close()
categoryRepo.close()
```

---

## Next Steps

- Persist entities and aggregates to JSON files: [Persistence](Persistence)
- Use LIRP from Java: [Java Interop](Java-Interop)

**Previous:** [Core Concepts](Core-Concepts) | **Next:** [Persistence](Persistence)
