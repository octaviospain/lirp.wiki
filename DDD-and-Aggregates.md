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

### Optional References via `optionalAggregate`

Not every aggregate reference is required. A self-referencing hierarchy has a root with no parent; an optional link between two aggregates leaves the child unresolved until the parent is chosen. For these cases, LIRP provides a sibling of `aggregate()` that accepts a nullable ID provider:

```kotlin
import net.transgressoft.lirp.persistence.optionalAggregate

class Tenant(
    override val id: UUID,
    val name: String,
    val parentTenantId: UUID? = null
) : ReactiveEntityBase<UUID, Tenant>() {

    @Aggregate(onDelete = CascadeAction.DETACH)
    @Transient
    val parentTenant by optionalAggregate<UUID, Tenant> { parentTenantId }

    override val uniqueId = "tenant-$id"
    override fun clone() = Tenant(id, name, parentTenantId)
}

val root = Tenant(id = UUID.randomUUID(), name = "Root")
val child = Tenant(id = UUID.randomUUID(), name = "Child", parentTenantId = root.id)

root.parentTenant.resolve()   // Optional.empty — root has no parent
child.parentTenant.resolve()  // Optional[Tenant(name=Root)]
```

**Key differences from `aggregate()`:**

- `optionalAggregate` accepts `() -> K?` (a nullable ID provider); `aggregate` accepts `() -> K`.
- `resolve()` returns `Optional.empty()` when the provider returns `null` — no exception.
- Cascade and bubble-up operations are safely skipped when the FK is null; there is no "phantom deleted parent" case.
- The returned delegate is still an `AggregateRefDelegate<K, E>`; `isOptional` is `true` so downstream code (for example, schema generators) can distinguish nullable references.

Use `optionalAggregate` for self-referential hierarchies (parent-child trees, org charts, threaded comments where a root has no predecessor). Required references keep `aggregate()`.

### Polymorphic "Exactly One of N" References via `polymorphicAggregate`

Some references point at *exactly one of several* entity types — a scheduled post attaches one of an image, a video, or a link; a ledger line credits one of several account kinds. The hand-rolled version is N nullable `optionalAggregate` properties plus manual "exactly one is non-null" checks and a cast at every read. `polymorphicAggregate` collapses that into a single primitive: one property declares all the arms, enforces the exactly-one-non-null invariant, and exposes a generated typed accessor that resolves to the active target with no manual casting.

Each arm is declared with `arm<K, E>("label") { fkProvider }`, naming the target type, a unique label, and the nullable FK provider. The owning entity keeps one nullable scalar per arm:

```kotlin
data class ImageAsset(override val id: Int, val url: String) : ReactiveEntityBase<Int, ImageAsset>() {
    override val uniqueId = "image-$id"
    override fun clone() = copy()
}
data class VideoAsset(override val id: Int, val url: String, val durationSec: Int) : ReactiveEntityBase<Int, VideoAsset>() {
    override val uniqueId = "video-$id"
    override fun clone() = copy()
}
data class LinkAsset(override val id: Int, val href: String) : ReactiveEntityBase<Int, LinkAsset>() {
    override val uniqueId = "link-$id"
    override fun clone() = copy()
}

class ScheduledPost(
    override val id: Long,
    val caption: String,
    val imageId: Int? = null,
    val videoId: Int? = null,
    val linkId: Int? = null
) : ReactiveEntityBase<Long, ScheduledPost>() {

    // Exactly one of imageId / videoId / linkId must be non-null.
    val attachment by polymorphicAggregate(
        arm<Int, ImageAsset>("image", onDelete = CascadeAction.CASCADE) { imageId },
        arm<Int, VideoAsset>("video", onDelete = CascadeAction.CASCADE) { videoId },
        arm<Int, LinkAsset>("link", onDelete = CascadeAction.DETACH) { linkId }
    )

    override val uniqueId = "post-$id"
    override fun clone() = ScheduledPost(id, caption, imageId, videoId, linkId)
}
```

**The exactly-one invariant** is checked lazily — when the active target is resolved and, as a hard gate, immediately before the entity is added to a persistent repository. Adding a post with zero or with two-or-more arms set throws `IllegalStateException` at `add()` time:

```kotlin
postRepo.add(ScheduledPost(1L, "launch", imageId = 10))                 // ok — exactly one arm
postRepo.add(ScheduledPost(2L, "oops"))                                 // throws — no arm set
postRepo.add(ScheduledPost(3L, "oops", imageId = 10, linkId = 20))      // throws — two arms set
```

**Resolving the active target — typed.** For each `polymorphicAggregate` property, KSP generates a sealed union named `{Entity}{Property}Arm` with one `data class` subtype per arm carrying an exactly-typed `entity`, plus an `activeArm()` extension that dispatches on the active label in a single atomic scan. Calling it requires casting the property's `resolution()` to the generated sealed type (KSP cannot inject a member into the existing entity class, so the typed accessor is reached through this one cast):

```kotlin
@Suppress("UNCHECKED_CAST")
val active = (post.attachment.resolution() as PolymorphicResolution<ScheduledPostAttachmentArm>).activeArm()

val description = when (active) {
    is ScheduledPostAttachmentArm.Image -> "image ${active.entity.url}"          // entity: ImageAsset
    is ScheduledPostAttachmentArm.Video -> "video ${active.entity.durationSec}s" // entity: VideoAsset
    is ScheduledPostAttachmentArm.Link  -> "link ${active.entity.href}"          // entity: LinkAsset
}
```

The `when` is exhaustive over the arms — adding an arm to the declaration adds a subtype, and the compiler flags every non-exhaustive `when`. For the untyped path, `post.attachment.resolve()` returns the active entity as the base `IdentifiableEntity`, and `post.attachment.resolution().resolveActiveLabel()` returns the active arm's label.

**Key points:**

- **Arm labels become subtype names.** Each label must be a unique, non-blank, valid Kotlin identifier (it is uppercased into a `data class` name and used as the `when` discriminator). Choose a label distinct from the target type's simple name to avoid shadowing in the generated file — for example label `"image"` for target `ImageAsset`.
- **Per-arm cascade.** Each arm carries its own `onDelete` (default `DETACH`); arms target different types and may need different cascade semantics. KSP emits one foreign key per arm into the entity's generated table definition, so SQL-side `ON DELETE` enforcement applies per arm exactly as for single `aggregate()` references.
- **Resolution reflects live registry state.** `resolve()` / `activeArm()` throw `IllegalStateException` if the active arm's FK is set but its target entity is not present in the bound registry — a deliberate, documented divergence from `optionalAggregate.resolve()` (which returns `Optional.empty()`): an active arm pointing at a missing entity is an invariant violation, not an absent optional.
- **KSP required.** Like `@Aggregate`, the typed accessor, per-arm foreign keys, and registry binding are produced by the `lirp-ksp` processor. Without it the property still enforces the runtime exactly-one invariant but no SQL metadata or sealed union is generated.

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
        is AggregateMutationEvent<*, *> -> {
            println("Aggregate ref '${event.refName}' changed")
            // childEvent is the mutation that occurred on the referenced entity;
            // its values are immutable scalars captured at assignment time
            when (val childEvent = event.childEvent) {
                is PropertyChanged<*, *, *> ->
                    println("  ${childEvent.property.name}: ${childEvent.oldValue} -> ${childEvent.newValue}")
                else -> {}
            }
        }
        is PropertyChanged<*, *, *> ->
            println("Product mutated: ${event.property.name} = ${event.newValue}")
        else -> println("Product mutated: ${event.entity.name}")
    }
}

electronics.label = "Consumer Electronics"
// prints:
// Aggregate ref 'category' changed
//   label: Electronics -> Consumer Electronics
```

`AggregateMutationEvent` and `PropertyChanged` are siblings — both are direct subtypes of `MutationEvent`. `AggregateMutationEvent` exposes `entity` (the parent reference), `refName`, and the nested `childEvent` (the mutation that occurred on the referenced entity); its values are immutable scalars captured synchronously at assignment time, so deferred and bubble-up subscribers observe values current at mutation time with no drift. Subscribers that do not need to distinguish bubble-up events from direct mutations can ignore the `when` check and receive both kinds transparently.

To read a single child property off a bubble-up event without the nested `is`-cast on `childEvent`, use `childPropertyChanged` — it returns the typed `PropertyChanged` when the child event matches the given property name, or `null` otherwise:

```kotlin
product.subscribe { event ->
    if (event is AggregateMutationEvent<*, *>) {
        @Suppress("UNCHECKED_CAST")
        val agg = event as AggregateMutationEvent<Int, Product>
        agg.childPropertyChanged(Category::label)
            ?.let { println("category label: ${it.oldValue} -> ${it.newValue}") }
    }
}
```

See [Typed Per-Property Subscriptions](Core-Concepts#typed-per-property-subscriptions) for the full typed subscription API (`subscribeToProperty`, `changesOf`, `childPropertyChanged`).

**Propagation is single-level:** if `A` references `B` which references `C`, a mutation in `C` notifies `B`'s subscribers but does not reach `A`'s subscribers.

---

## Collection References

LIRP provides four collection delegate types for modeling entities that hold collections of related IDs. Each factory returns a standard Kotlin stdlib collection type that also implements `AggregateCollectionRef` internally, giving access to the underlying reference IDs when needed:

| Delegate | Return type | Mutability | Ordering | Uniqueness |
|----------|------------|-----------|----------|------------|
| `aggregateList` | `List<E>` | read-only | ordered | allows duplicates |
| `aggregateSet` | `Set<E>` | read-only | unordered | unique |
| `mutableAggregateList` | `MutableList<E>` | mutable | ordered | allows duplicates |
| `mutableAggregateSet` | `MutableSet<E>` | mutable | insertion-ordered | unique |

---

### Read-Only Delegates

Use read-only delegates when the set of related IDs is fixed at entity construction time and never mutated at runtime. Resolution is always fresh — there is no caching.

#### aggregateList

`aggregateList` returns a `List<E>` preserving the order and duplicates of the initial IDs. The full standard `List` API is available — including indexed access (`tracks[0]`), iteration, and bulk queries. Resolution happens on every element access directly from the bound registry. The following is a complete runnable example:

```kotlin
data class Track(override val id: Int, val title: String) : ReactiveEntityBase<Int, Track>() {
    override val uniqueId = "track-$id"
    override fun clone() = copy()
}

@LirpRepository
class TrackRepository : VolatileRepository<Int, Track>("Tracks") {
    fun create(id: Int, title: String) = Track(id, title).also { add(it) }
}

class Playlist(override val id: Long, val name: String, val trackIds: List<Int>) :
    ReactiveEntityBase<Long, Playlist>() {

    @Aggregate(onDelete = CascadeAction.CASCADE)
    @Transient
    val tracks by aggregateList<Int, Track>(trackIds)

    override val uniqueId = "playlist-$id"
    // copy() suffices for read-only delegates — no mutable backing field
    override fun clone() = Playlist(id, name, trackIds)
}

@LirpRepository
class PlaylistRepository : VolatileRepository<Long, Playlist>("Playlists") {
    fun create(id: Long, name: String, trackIds: List<Int>) =
        Playlist(id, name, trackIds).also { add(it) }
}

val trackRepo = TrackRepository()
val playlistRepo = PlaylistRepository()

val t1 = trackRepo.create(1, "Paranoid Android")
val t2 = trackRepo.create(2, "Karma Police")

val playlist = playlistRepo.create(10L, "Favorites", listOf(1, 2))

// Standard List<Track> — indexed access, for-loops, all collection operations
val firstTrack: Track = playlist.tracks[0]       // resolves from registry on demand
val allTracks: List<Track> = playlist.tracks.toList()

// Reference IDs accessible via cast (for serialization or debugging)
val ids = (playlist.tracks as AggregateCollectionRef<*, *>).referenceIds
// ids == [1, 2]
```

#### aggregateSet

`aggregateSet` returns a `Set<E>` — elements are unique and order is not guaranteed:

```kotlin
data class Album(override val id: Int, val title: String) : ReactiveEntityBase<Int, Album>() {
    override val uniqueId = "album-$id"
    override fun clone() = copy()
}

@LirpRepository
class AlbumRepository : VolatileRepository<Int, Album>("Albums") {
    fun create(id: Int, title: String) = Album(id, title).also { add(it) }
}

class Artist(override val id: Long, val name: String, val albumIds: Set<Int>) :
    ReactiveEntityBase<Long, Artist>() {

    @Aggregate(onDelete = CascadeAction.NONE)
    @Transient
    val albums by aggregateSet<Int, Album>(albumIds)

    override val uniqueId = "artist-$id"
    override fun clone() = Artist(id, name, albumIds)
}

@LirpRepository
class ArtistRepository : VolatileRepository<Long, Artist>("Artists") {
    fun create(id: Long, name: String, albumIds: Set<Int>) =
        Artist(id, name, albumIds).also { add(it) }
}

val albumRepo = AlbumRepository()
val artistRepo = ArtistRepository()

albumRepo.create(1, "OK Computer")
albumRepo.create(2, "Kid A")

val artist = artistRepo.create(100L, "Radiohead", setOf(1, 2))
// Standard Set<Album> — iteration, size, contains, all collection operations
val resolvedAlbums: Set<Album> = artist.albums.toSet()
val albumCount: Int = artist.albums.size
```

> **Note:** For read-only delegates, `copy()` or a shallow copy in `clone()` is sufficient — there is no mutable backing field that could cause the `mutateAndPublish` equality check to fail.

---

### Mutable Delegates

Use mutable delegates when the collection must support runtime `add`/`remove`/`clear` operations. Mutable delegates own their backing ID store (initialized from `initialIds` at entity construction time). After registry binding, any mutation triggers a `MutationEvent` on the owning entity.

#### mutableAggregateList

`mutableAggregateList` returns a `MutableList<E>` preserving insertion order and allowing duplicate IDs. The full standard `MutableList` API is available — including indexed access, `set`, `add(index, element)`, `removeAt`, `subList`, and `listIterator`. Every mutation emits exactly one `MutationEvent` on the owning entity. Pass the serializable ID field as `initialIds` — the delegate manages its own backing store from that point on. For persistence, read IDs back via the `AggregateCollectionRef` cast:

```kotlin
data class Track(override val id: Int, val title: String) : ReactiveEntityBase<Int, Track>() {
    override val uniqueId = "track-$id"
    override fun clone() = copy()
}

@LirpRepository
class TrackRepository : VolatileRepository<Int, Track>("Tracks") {
    fun create(id: Int, title: String) = Track(id, title).also { add(it) }
}

@Serializable
data class Playlist(
    override val id: Long,
    val name: String,
    val trackIds: List<Int> = emptyList()
) : ReactiveEntityBase<Long, Playlist>() {

    @Aggregate(onDelete = CascadeAction.CASCADE)
    val tracks by mutableAggregateList<Int, Track>(trackIds)

    override val uniqueId = "playlist-$id"
    // Deep-copy referenceIds so mutateAndPublish detects changes correctly
    override fun clone() = copy(trackIds = tracks.referenceIds.toList())

    override fun equals(other: Any?): Boolean {
        if (other !is Playlist) return false
        return id == other.id && name == other.name && tracks.referenceIds == other.tracks.referenceIds
    }
    override fun hashCode() = 31 * (31 * id.hashCode() + name.hashCode()) + tracks.referenceIds.hashCode()
}

@LirpRepository
class PlaylistRepository : VolatileRepository<Long, Playlist>("Playlists") {
    fun create(id: Long, name: String) = Playlist(id, name).also { add(it) }
}

val trackRepo = TrackRepository()
val playlistRepo = PlaylistRepository()

val t1 = trackRepo.create(1, "Paranoid Android")
val t2 = trackRepo.create(2, "Karma Police")
val t3 = trackRepo.create(3, "No Surprises")

val playlist = playlistRepo.create(10L, "Favorites")

// Subscribe to mutation events on the playlist
playlist.subscribe { event ->
    val ids = (event.entity.tracks as AggregateCollectionRef<*, *>).referenceIds
    println("Playlist mutated: referenceIds = $ids")
}

playlist.tracks.add(t1)             // prints: Playlist mutated: referenceIds = [1]
playlist.tracks.add(t2)             // prints: Playlist mutated: referenceIds = [1, 2]
playlist.tracks.remove(t1)          // prints: Playlist mutated: referenceIds = [2]

// Standard MutableList<Track> operations — all emit exactly one MutationEvent
playlist.tracks.add(t3)             // add at end
playlist.tracks[0]                  // indexed access — resolves from registry on demand
playlist.tracks[0] = t1             // replace at index — MutationEvent emitted
playlist.tracks.removeAt(0)         // remove by position — MutationEvent emitted
playlist.tracks.add(1, t2)          // insert at position — MutationEvent emitted

// Reference IDs for persistence
val ids = (playlist.tracks as AggregateCollectionRef<*, *>).referenceIds
// ids == current backing ID list
```

#### mutableAggregateSet

`mutableAggregateSet` uses a `LinkedHashSet` — insertion-ordered, unique IDs:

```kotlin
@Serializable
data class Artist(
    override val id: Long,
    val name: String,
    val albumIds: Set<Int> = emptySet()
) : ReactiveEntityBase<Long, Artist>() {

    @Aggregate(onDelete = CascadeAction.NONE)
    val albums by mutableAggregateSet<Int, Album>(albumIds)

    override val uniqueId = "artist-$id"
    override fun clone() = copy(albumIds = LinkedHashSet(albums.referenceIds))

    override fun equals(other: Any?): Boolean {
        if (other !is Artist) return false
        return id == other.id && name == other.name && albums.referenceIds == other.albums.referenceIds
    }
    override fun hashCode() = 31 * (31 * id.hashCode() + name.hashCode()) + albums.referenceIds.hashCode()
}
```

> **Note:** Entities using mutable collection delegates MUST override `equals`/`hashCode()` to compare `referenceIds`, and MUST deep-copy `referenceIds` in `clone()`. Without this, the `mutateAndPublish` before/after equality check always returns `true`, silencing all mutation events.

> **Note:** The reference IDs are accessible via cast: `(tracks as AggregateCollectionRef<*, *>).referenceIds`. This is the live source of truth after mutations. For JSON or SQL persistence, read from this cast expression in your serializer or `toParams` method — not from the constructor field (which is only populated at construction time).

---

### Bulk Operations

All four delegate types (including mutable ones) support bulk operations that update the collection atomically and emit exactly one `MutationEvent` per call — regardless of how many elements are in the input:

- `addAll(collection)` — adds all entities; emits exactly one `MutationEvent`
- `removeAll(collection)` — removes all matching entities; emits exactly one `MutationEvent`
- `retainAll(collection)` — keeps only entities present in the provided collection; emits exactly one `MutationEvent`

The backing ID store is updated atomically:

```kotlin
val newTracks = listOf(t1, t2, t3)

var eventCount = 0
playlist.subscribe { eventCount++ }

playlist.tracks.addAll(newTracks)  // eventCount == 1, not 3

println("Events received: $eventCount")   // prints: Events received: 1
println("Tracks: ${playlist.tracks.map { it.title }}")
```

---

### Cascade for Collection References

The `onDelete` parameter works the same as for single references. The **default cascade for collection references is `NONE`** — unlike `DETACH` for single references:

| CascadeAction | Single ref default | Collection ref default | Behaviour |
|---------------|-------------------|------------------------|-----------|
| DETACH | default | — | Cancels bubble-up subscription |
| CASCADE | — | — | Removes each referenced entity |
| RESTRICT | — | — | Blocks deletion if referenced |
| NONE | — | default | No action |

### Limitations

- **Bubble-up is not supported** for collection references. Only single `aggregate()` delegates support `bubbleUp = true`.
- **KSP required:** The `lirp-ksp` processor must be applied. It generates `collectionEntries` in the KSP-produced `LirpRefAccessor` class, which `RegistryBase` uses to bind and cascade the collection delegates automatically. KSP also emits the per-collection junction descriptor (`<Parent>_<Property>_LirpJunctionTableDef`) and the typed `JunctionAccessor` that `SqlRepository` needs for read/write of the junction table. KSP recognizes both immutable (`aggregateList`/`aggregateSet`) and mutable (`mutableAggregateList`/`mutableAggregateSet`) delegates — no hand-written accessor needed for either variant. All four cascade modes and `bubbleUp` rejection apply identically to both.
- **Backing field convention:** the lambda passed to `aggregateList { … }` / `aggregateSet { … }` must be a bare identifier naming a `var List<K>` / `var Set<K>` (or their mutable variants) declared on the same class — this is the field LIRP loads junction rows into. Anonymous initializers (`emptyList()`, `setOf(1, 2)`, constructor parameters used directly) trigger a `KSP[FK-04]` compile error.

---

## Cascade Configuration

`@Aggregate` accepts an `onDelete` parameter that controls what happens when the referencing entity (`Product`) is removed from its repository. The same value drives **two independent enforcement layers**:

1. **App-side cascade** — `RegistryBase` applies the action to peer repositories before the parent delete commits. This is what fires `CrudEvent`s, runs bubble-up unsubscribe, and lets `RESTRICT` raise an `IllegalStateException` synchronously.
2. **SQL-side foreign-key cascade** — `SqlRepository` emits the matching `ON DELETE` clause on the entity's FK column (single refs) or junction table (collection refs). The database engine enforces referential integrity even if the application crashes mid-cascade or external SQL bypasses LIRP.

The mapping is symmetric: `CASCADE` ↔ `ON DELETE CASCADE`, `RESTRICT` ↔ `ON DELETE RESTRICT`, `DETACH` ↔ `ON DELETE SET NULL`, `NONE` ↔ no FK constraint emitted. See [SQL Schema & Relationships — Foreign Keys & Junction Tables](SQL-Schema-and-Relationships#foreign-keys--junction-tables) for the SQL-side details (junction tables, deferred FK installation, dialect notes).

`JsonFileRepository` does not enforce FK constraints at write time — the `JsonFkPolicy` setting controls how dangling refs encountered during load are handled. See [JSON Persistence — JsonFkPolicy](JSON-Persistence#jsonfkpolicy).

### CascadeAction.DETACH (default)

Cancels any active bubble-up subscription to the referenced entity. The referenced entity remains in its own repository untouched:

```kotlin
@Aggregate(bubbleUp = true, onDelete = CascadeAction.DETACH)
val category by aggregate<Int, Category> { categoryId }
```

> **SQL constraint:** `DETACH` maps to `ON DELETE SET NULL`, which requires the backing scalar to be nullable. KSP enforces this at compile time — `@Aggregate(onDelete = DETACH) val order by aggregate { orderId }` over a non-nullable `var orderId: Long` produces a clear `KSP[FK-03]` error pointing at the annotation. Make `orderId: Long?` or pick a different `CascadeAction` (`RESTRICT`, `CASCADE`, or `NONE`).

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
- [Transactional Boundaries](Transactional-Boundaries) — what spans two aggregates and what doesn't, plus optimistic-locking semantics and the saga/compensation pattern built on `CrudEvent` subscribers

**Previous:** [Core Concepts](Core-Concepts) | **Next:** [Persistence](Persistence)
