# Projection Maps

A projection map is a DDD-style derived read-only view — not an aggregate. It groups entities from a source collection into a `Map<PK, List<E>>` keyed by a secondary property. Unlike aggregate delegates, a projection map holds no IDs and requires neither `@ToOneAggregate` nor `@ToManyAggregates` — it is purely a derived view of another collection's content.

LIRP provides projection maps over two kinds of source — an **aggregate collection** owned by an entity, or a **registry** (repository) — in both the non-FX (`lirp-core`) and JavaFX (`lirp-fx`) flavours:

| Class | Module | Map type | Source type | Auto-subscribes via |
|-------|--------|----------|-------------|---------------------|
| `Projection` | lirp-core | `Map<PK, List<E>>` | `AggregateCollectionRef<K, E>` | Internal `projectionCallback` on aggregate delegate |
| `RegistryProjection` | lirp-core | `Map<PK, List<E>>` | `Registry<K, E>` | `CrudEvent` subscription on the registry |
| `FxProjection` | lirp-fx | `ObservableMap<PK, List<E>>` | `FxObservableCollection<K, E>` | JavaFX `ListChangeListener` / `SetChangeListener` |
| `RegistryFxProjection` | lirp-fx | `ObservableMap<PK, List<E>>` | `Registry<K, E>` | `CrudEvent` subscription on the registry |

> The lirp-fx projection classes live in the `net.transgressoft.lirp.persistence.fx.projection` package.

![Projection map architecture](./images/projection-architecture.svg)

Two optional capabilities layer onto **every** projection — `lirp-core` and JavaFX (`lirp-fx`) alike, on both aggregate- and registry-source maps:

| Capability | Factory shape | Result |
|------------|---------------|--------|
| **Value-transform** | `projection(source, keyExtractor) { pk, items -> V }` | `Map<PK, V>` — each bucket mapped to a derived value, recomputed only for affected buckets |
| **Multi-key** | `multiKeyProjection(source) { entity -> keys }` | `Map<PK, List<E>>` — one entity placed in *every* bucket its key set yields |

The JavaFX equivalents share the same shape with `fx`-prefixed factory names (`fxProjection` / `fxMultiKeyProjection` and their `registry*` siblings), producing `ObservableMap` views. The two capabilities also compose with each other in both flavours.

All implementations:
- **Lazy initialization** — source subscription and initial state build on the first access
- **Incremental updates** — only the affected bucket key changes on each source add/remove
- **Natural key ordering** — `ConcurrentSkipListMap` backing preserves sorted bucket *keys* with CME-free iteration under concurrent reads
- **Per-bucket entry ordering** — an optional `entryOrdering: Comparator<E>?` on the registry factory keeps each bucket's `List<E>` sorted incrementally (see [Per-Bucket Entry Ordering](#per-bucket-entry-ordering))
- **Bucket-level ordering** — optional `bucketKeyOrdering: Comparator<PK>?` and, on the value-transform variants, `bucketValueOrdering: Comparator<V>?` on the registry factories control the order the *buckets themselves* are iterated (`entries` / `keys` / `values` and the FX `ObservableMap`), maintained incrementally (see [Bucket-Level Ordering](#bucket-level-ordering))
- **Read-only** — mutation methods throw `UnsupportedOperationException`; all mutations flow through the source collection
- **Empty bucket cleanup** — removing the last entity from a group removes the key entirely

## Core Projection Map (lirp-core)

### Factory Function

```kotlin
fun <K : Comparable<K>, PK : Comparable<PK>, E : IdentifiableEntity<K>> projection(
    sourceRef: () -> AggregateCollectionRef<K, E>,
    keyExtractor: (E) -> PK
): Projection<K, PK, E>
```

`Projection` implements `Map<PK, List<E>>` directly, so reads like `projection.size`, `projection["key"]`, `projection.keys` work without unwrapping. Use it as a property delegate:

```kotlin
class AudioLibrary(override val id: Int) : ReactiveEntityBase<Int, AudioLibrary>() {
    override val uniqueId = "audio-library-$id"

    @ToManyAggregates(onDelete = CascadeAction.DETACH)
    val audioItems by mutableAggregateList<Int, AudioItem>()

    val byAlbum by projection(::audioItems, AudioItem::albumName)

    override fun clone() = AudioLibrary(id)
}
```

The projection auto-subscribes to source collection changes via an internal callback mechanism on the aggregate delegate. When entities are added to or removed from `audioItems`, `byAlbum` updates automatically.

### Auto-Subscription

`Projection` registers a `projectionCallback` on the underlying `AbstractMutableAggregateCollectionRefDelegate` during initialization. This callback fires after every add, remove, or clear operation on the source collection with the diff (added/removed elements). The projection applies the diff incrementally without rebuilding.

No manual notification is required — mutating the source collection is sufficient:

```kotlin
val library = AudioLibrary(1)
library.audioItems.add(MutableAudioItem(1, "Track A", "Jazz"))
// library.byAlbum["Jazz"] now contains the item — no manual refresh needed
```

### Registry-Source Projection (`registryProjection`)

A projection can also group **every entity in a registry** rather than an aggregate collection. Use `registryProjection` when the grouping should span a whole repository:

```kotlin
val itemsByAlbum = registryProjection(trackRepo) { it.albumName }
// itemsByAlbum["Album A"] -> List<AudioItem>
```

`RegistryProjection` seeds from `Registry.iterator()` on first access, then subscribes to `CrudEvent` notifications (`CREATE` / `UPDATE` / `DELETE`). It maintains an internal `entity id -> bucket key` reverse index, so an `UPDATE` that changes the grouping key re-buckets the entity in O(1) without relying on the event's old-state snapshot. Soft-deleted entities (those implementing `SoftDeletable` with a non-null `deletedAt`) are excluded from all buckets.

Because it holds a live registry subscription, `RegistryProjection` implements `AutoCloseable` — see [Lifecycle](#lifecycle--closing-registry-backed-projections).

### Value-Transform Projections

Add a trailing `valueTransform` lambda to map each bucket to a derived value type, producing a `Map<PK, V>` instead of `Map<PK, List<E>>`:

```kotlin
data class AlbumSummary(val album: String, val trackCount: Int)

val summaryByAlbum = registryProjection(trackRepo, { it.albumName }) { album, tracks ->
    AlbumSummary(album, tracks.size)
}
// summaryByAlbum["Album A"] -> AlbumSummary("Album A", 3)
```

The transform is **recomputed only for the buckets affected by a given delta**, not the whole map — an add/remove/update touching `"Jazz"` re-runs the transform for `"Jazz"` alone. When a bucket becomes empty its key is dropped from the view, so the transform is never invoked over an empty list. The existing 2-arg (identity) factories are unchanged and remain binary-compatible; the transform overloads carry a distinct `V` type parameter.

Available on both aggregate (`projection`) and registry (`registryProjection`) sources. The registry-source transform factories return a `CloseableProjection<PK, V>` (a `Map<PK, V>` that is also `AutoCloseable`) so the subscription can be released.

### Multi-Key Projections

A multi-key projection places a single entity into **every** bucket its key set yields. The extractor returns a `Collection<PK>` rather than a single `PK`:

```kotlin
val itemsByGenre = registryMultiKeyProjection(trackRepo) { it.genres }
// a track with genres {Rock, Jazz} appears in BOTH itemsByGenre["Rock"] and itemsByGenre["Jazz"]
```

- **Empty key set** — an entity whose extractor returns no keys is placed in zero buckets (no error).
- **Duplicate keys** — the returned collection is deduplicated before bucketing.
- **Key-set change (registry source)** — on an `UPDATE`, new buckets are populated *before* stale ones are removed (add-before-remove), so the entity is never transiently absent from all buckets. Mutating `{Rock, Jazz}` to `{Rock, Indie}` adds `Indie`, removes `Jazz`, and leaves `Rock`. The whole re-bucketing emits a single batched change for the affected keys.

Available on both aggregate (`multiKeyProjection`) and registry (`registryMultiKeyProjection`) sources, and composes with the value-transform (`registryMultiKeyProjection(repo) { it.genres } { genre, items -> ... }`).

> **Aggregate-source limitation:** as with the single-key `Projection`, an in-place mutation of an entity's key set on an *aggregate* source (a reactive property change with no add/remove on the collection) is not reflected, because aggregate `CollectionChangeEvent`s carry only added/removed elements. The registry-source variant reflects in-place key changes through its `UPDATE` path.

### Per-Bucket Entry Ordering

By default, each bucket's `List<E>` keeps insertion order. Pass an `entryOrdering: Comparator<E>` to have the registry projection maintain each bucket sorted by that comparator — incrementally, without re-sorting the entire bucket on every change:

```kotlin
// Single-key: each album's tracks sorted alphabetically by title
val itemsByAlbum = registryProjection(
    trackRepo,
    keyExtractor = { it.albumName },
    entryOrdering = compareBy { it.title }
)
// itemsByAlbum["Jazz"] -> [AudioItem("Alpha"), AudioItem("Beta"), AudioItem("Zeta")]

// Multi-key: each genre's tracks sorted by title
val itemsByGenre = registryMultiKeyProjection(
    trackRepo,
    keyExtractor = { it.genres },
    entryOrdering = compareBy { it.title }
)
```

Ordering semantics:

- **Sorted insert** — a new entity is inserted at its correct position via binary search; equal elements keep arrival order (stable-after-equals).
- **Incremental remove** — removing an entity leaves the rest in their sorted positions without re-sorting.
- **In-place sort-key mutation** — if an entity's sort key changes (e.g. a `title` update that does not change the bucket key), the projection repositions it within the bucket automatically.
- **Null / omitted** — `entryOrdering = null` (the default) keeps today's insertion-order contract and is byte-for-byte backward compatible.

The comparator is applied to the `List<E>` before it reaches your `valueTransform`:

```kotlin
val summaryByAlbum = registryProjection(
    trackRepo,
    keyExtractor = { it.albumName },
    entryOrdering = compareBy { it.title }
) { album, tracks ->
    // tracks is already sorted by title here
    AlbumSummary(album, tracks.first().title, tracks.size)
}
```

`entryOrdering` is available on all four core registry factory overloads: `registryProjection` (with and without `valueTransform`) and `registryMultiKeyProjection` (with and without `valueTransform`). It is **not** available on the aggregate-source `projection` / `multiKeyProjection` factories.

### Bucket-Level Ordering

`entryOrdering` sorts items *within* a bucket. **Bucket-level ordering** controls the order the buckets *themselves* are iterated — a projection's `entries`, `keys`, and `values`. Two comparators drive it, and they are not interchangeable:

- **`bucketKeyOrdering: Comparator<PK>`** — orders buckets by their key. Available on every registry factory. Use it when the key type already carries the sort dimension.
- **`bucketValueOrdering: Comparator<V>`** — orders buckets by their transformed value. Available on the value-transform variants only (there is no `V` to compare on an identity `Map<PK, List<E>>`). Use it when the desired order derives from data on the value rather than from the key.

```kotlin
// Order the genre buckets by the genre key (Comparator<PK>)
val itemsByGenre = registryMultiKeyProjection(
    trackRepo,
    keyExtractor = { it.genres },
    bucketKeyOrdering = compareBy { it }          // buckets iterate in genre order
)

// Order the album buckets by a value derived from the bucket (Comparator<V>)
data class AlbumSummary(val album: String, val displayTitle: String, val trackCount: Int)

val summaryByAlbum = registryProjection(
    trackRepo,
    keyExtractor = { it.albumName },
    bucketValueOrdering = compareBy(String.CASE_INSENSITIVE_ORDER) { it.displayTitle }
) { album, tracks ->
    AlbumSummary(album, tracks.first().title, tracks.size)
}
// summaryByAlbum.values iterate in displayTitle order — even when the album key's
// natural order differs from the order you want the buckets presented in.
```

Ordering semantics:

- **Composition and tiebreak** — the two comparators compose: `bucketValueOrdering` is primary, `bucketKeyOrdering` breaks ties when two buckets' values compare equal, and **PK natural order is the mandatory final tiebreak**. The PK tiebreak is not cosmetic — it guarantees a total order so two distinct keys whose values compare equal are never collapsed into one bucket.
- **Incremental maintenance** — bucket order is maintained as buckets are created, removed, and re-keyed, without re-sorting the whole projection on every change. A value change that moves one bucket repositions only that bucket.
- **Default (no comparator)** — buckets iterate in **PK natural order**. This is a change for value-transform registry projections, which previously exposed `entries` / `keys` / `values` in unspecified hash order; they now match the identity variants. The change is binary compatible and is **not** a breaking API change — supplying no comparator affects iteration order only. Identity projections were already PK-sorted via their `ConcurrentSkipListMap` backing and are unchanged.

`bucketKeyOrdering` is available on all four core registry factory overloads; `bucketValueOrdering` is available on the two value-transform overloads (`registryProjection` and `registryMultiKeyProjection`, each with a `valueTransform`). Neither is available on the aggregate-source `projection` / `multiKeyProjection` factories.

### Lifecycle — closing registry-backed projections

Registry-backed projections (`RegistryProjection`, `MultiKeyRegistryProjection`, and the `CloseableProjection` returned by their value-transform factories) hold a live `CrudEvent` subscription from first access. Create them once per long-lived owner (e.g. a property delegate), or `close()` them when discarding a transient projection, so the subscription and the projection's callbacks are released:

```kotlin
registryProjection(trackRepo) { it.albumName } { album, tracks -> tracks.size }
    .use { countByAlbum -> /* read countByAlbum */ }   // subscription cancelled on exit
```

`close()` is idempotent and safe to call before first access. Aggregate-source projections need no `close()` — their lifecycle is bound to the source collection's owning entity.

## JavaFX Projection Map (lirp-fx)

### Factory Function

```kotlin
fun <K : Comparable<K>, PK : Comparable<PK>, E : IdentifiableEntity<K>> fxProjection(
    sourceRef: () -> FxObservableCollection<K, E>,
    keyExtractor: (E) -> PK,
    dispatchToFxThread: Boolean = true
): FxProjection<K, PK, E>
```

`FxProjection` directly implements `ObservableMap<PK, List<E>>`, so listener registration and map reads work on the instance itself:

```kotlin
@ToManyAggregates(onDelete = CascadeAction.DETACH)
val audioItems by fxAggregateList<Int, AudioItem>(dispatchToFxThread = false)

val byAlbum by fxProjection(::audioItems, AudioItem::albumName)
```

### Incremental Updates

The projection subscribes lazily to the source collection on the first access. From that point, changes propagate incrementally:

1. Source fires `ListChangeListener.Change` (or `SetChangeListener.Change`) on add/remove.
2. For each added entity: the entity's group key is computed via `keyExtractor`; the bucket at that key gains the new entity; a `MapChangeListener.Change(wasAdded=true, key=groupKey)` fires.
3. For each removed entity: the bucket at that key loses the entity; if the bucket becomes empty, the key is removed from the map; a `MapChangeListener.Change(wasRemoved=true, key=groupKey)` fires.

Only the affected bucket key fires a change — not the entire map.

### `dispatchToFxThread` Parameter

| Value | Behavior |
|-------|----------|
| `true` (default) | Map change notifications dispatched via `Platform.runLater` when fired from a non-FX thread. Fire synchronously if already on the FX Application Thread. |
| `false` | Notifications dispatched asynchronously on `ReactiveScope.flowScope`, consistent with lirp event dispatch. |

### Binding to JavaFX Controls

```kotlin
val library = AudioLibrary(1)
val listView = ListView<String>()
listView.items = FXCollections.observableArrayList(library.byAlbum.keys)
library.byAlbum.addListener(MapChangeListener { change ->
    if (change.wasAdded()) listView.items.add(change.key)
    if (change.wasRemoved() && library.byAlbum[change.key] == null) listView.items.remove(change.key)
})
```

### Registry-Source FX Projection (`registryFxProjection`)

The JavaFX flavour also projects a whole registry into an `ObservableMap`, incrementally maintained from `CrudEvent` notifications and dispatched to the FX thread:

```kotlin
val byAlbum = registryFxProjection(trackRepo, AudioItem::albumName)   // dispatchToFxThread = true by default
byAlbum.addListener(MapChangeListener { change -> /* update controls */ })
```

`dispatchToFxThread` behaves as for `fxProjection`. Because it holds a live registry subscription, `RegistryFxProjection` (and the multi-key / value-transform registry variants below) implements `AutoCloseable` — see [Lifecycle](#lifecycle--closing-registry-backed-fx-projections).

### Single FX Pulse per Source Event

The FX projections coalesce all bucket changes triggered by one source event into a **single `Platform.runLater` pulse**. A multi-key re-bucketing or a value-transform recompute that touches several keys is applied to the `ObservableMap` atomically from the FX thread's perspective, so a bound control never observes an intermediate, inconsistent state mid-update. When `dispatchToFxThread = false`, the same coalescing is applied over `ReactiveScope.flowScope`.

For value-transform projections, `valueTransform` runs on the **background thread** that delivered the source event — the computed `V` is staged off the FX thread and only the final mirror happens in the pulse. The transform must therefore be pure and thread-agnostic: it must not touch JavaFX properties or scene-graph nodes.

When the bucket value `V` must be built from JavaFX observables (e.g. `SimpleSetProperty`, `ReadOnlyBooleanWrapper.bind(...)`), use the **two-phase form** instead — see below.

### Value-Transform FX Projections

Add a trailing `valueTransform` lambda to map each bucket to a derived value, producing an `ObservableMap<PK, V>` (aggregate or registry source):

```kotlin
data class AlbumStats(val album: String, val trackCount: Int)

val albumStats by fxProjection(::audioItems, AudioItem::albumName) { album, items ->
    AlbumStats(album, items.size)
}

// Registry source:
val statsByAlbum by registryFxProjection(trackRepo, { it.albumName }) { album, tracks ->
    AlbumStats(album, tracks.size)
}
```

As with the `lirp-core` value-transform, the transform is recomputed only for the buckets a given delta touches, and a bucket whose last entity is removed drops its key (the transform is never run over an empty list).

### Two-Phase FX Value Transform

When the bucket value `V` involves JavaFX observables — for example, constructing a `SimpleSetProperty` or calling `.bind(...)` on a `ReadOnlyBooleanWrapper` — it is unsafe to build the value on the background thread. JavaFX requires all observable-property graph modifications to occur on the FX Application Thread.

Use the two-phase overloads to split the work across threads:

- `dataTransform(PK, List<E>) -> D` — runs on the **background thread**. Extracts a pure, thread-safe intermediate value (plain data) from the bucket. Must not touch any JavaFX property or scene-graph node.
- `fxFactory(PK, D) -> V` — runs on the **FX Application Thread** inside the flush pulse, once per changed bucket. Receives the intermediate value and constructs the final `V`. Safe to build `SimpleSetProperty`, call `.bind(...)`, etc.

```kotlin
class AlbumFxView(albumName: String, items: List<AudioItem>) {
    val trackSet = SimpleSetProperty(FXCollections.observableSet(items.toHashSet()))
    val hasTracks = ReadOnlyBooleanWrapper().also { it.bind(trackSet.emptyProperty().not()) }
}

// Aggregate source:
val albumViews by fxProjection(
    ::audioItems,
    AudioItem::albumName,
    dataTransform = { pk, items -> items.toList() },  // runs off FX thread
    fxFactory = { pk, items -> AlbumFxView(pk, items) }  // runs on FX thread
)

// Registry source:
val albumViews: ObservableMap<String, AlbumFxView> by registryFxProjection(
    trackRepo,
    { it.albumName },
    dataTransform = { pk, items -> items.toList() },
    fxFactory = { pk, items -> AlbumFxView(pk, items) }
)
```

The same two-phase signature is available on `fxMultiKeyProjection` and `registryFxMultiKeyProjection`.

If `fxFactory` throws for a bucket, the failure is logged (bucket key included) and that one bucket is skipped; the remaining buckets in the same pulse still flush.

> **Replaces the data-only-then-rewrap workaround.** Before these overloads existed, a common pattern was to return plain data from `valueTransform` and then listen to the projection's `MapChangeListener` on the FX thread to rewrap the data into a JavaFX-property-backed type. That approach is leaky: it requires consumers to manage their own change-listener lifecycle outside the projection. The `fxFactory` overloads eliminate this need — the rewrap step is now declared inside the factory and executed on the correct thread automatically.

### Multi-Key FX Projections

`fxMultiKeyProjection` / `registryFxMultiKeyProjection` place a single entity into **every** bucket its key set yields; the extractor returns a `Collection<PK>`:

```kotlin
val itemsByGenre by fxMultiKeyProjection(::audioItems) { it.genres }
// a track with genres {Rock, Jazz} appears in BOTH itemsByGenre["Rock"] and itemsByGenre["Jazz"]

// Registry source, composed with a value-transform:
val genreStats by registryFxMultiKeyProjection(trackRepo, { it.genres }) { genre, items ->
    GenreStats(genre, items.size)
}
```

The distinct factory name avoids overload-resolution ambiguity with `fxProjection` when the lambda returns a `Collection<PK>`. Duplicate keys are deduplicated; an empty key set places the entity in zero buckets. On a registry-source key-set change, new buckets are populated before stale ones are removed (add-before-remove) so the entity is never transiently absent from all buckets, and the whole re-bucketing lands in one FX pulse.

The same aggregate-source limitation as `lirp-core` applies: an in-place key-set mutation that fires no add/remove on the source collection is not reflected. The registry-source variant reflects in-place key changes through its `UPDATE` path.

### Per-Bucket Entry Ordering (FX)

The FX registry factories accept the same `entryOrdering: Comparator<E>?` parameter. Ordering runs off the FX Application Thread — the sorted `List<E>` is ready before the `valueTransform` / `dataTransform` runs and before the FX pulse fires:

```kotlin
// Registry FX, single-key: genre buckets sorted by title
val itemsByAlbum = registryFxProjection(
    trackRepo,
    keyExtractor = { it.albumName },
    entryOrdering = compareBy { it.title }
)

// Registry FX, multi-key with a value-transform:
val statsByGenre = registryFxMultiKeyProjection(
    trackRepo,
    keyExtractor = { it.genres },
    entryOrdering = compareBy { it.title }
) { genre, tracks ->
    // tracks is already sorted by title here, off the FX thread
    GenreStats(genre, tracks.size)
}
```

All ordering semantics (sorted insert, incremental remove, reposition-on-mutation, stable-after-equals) are the same as the `lirp-core` registry variants. `entryOrdering` is available on all six registry-FX factory overloads (`registryFxProjection`, `registryFxMultiKeyProjection`, and their value-transform / two-phase variants). It is not available on the aggregate-source `fxProjection` / `fxMultiKeyProjection` factories.

### Bucket-Level Ordering (FX)

The FX registry factories accept the same `bucketKeyOrdering: Comparator<PK>?` and `bucketValueOrdering: Comparator<V>?` parameters. Ordering is applied **before the FX-thread pulse**, so the `ObservableMap` is already ordered when listeners fire — a bound control iterating `keys` observes the requested bucket order without a separate sort step:

```kotlin
// Registry FX, multi-key: genre buckets iterate in genre-key order
val itemsByGenre = registryFxMultiKeyProjection(
    trackRepo,
    keyExtractor = { it.genres },
    bucketKeyOrdering = compareBy { it }
)

// Registry FX, value-transform: album buckets iterate by a value-derived order
val statsByAlbum = registryFxProjection(
    trackRepo,
    { it.albumName },
    bucketValueOrdering = compareBy(String.CASE_INSENSITIVE_ORDER) { it.displayTitle }
) { album, tracks ->
    AlbumStats(album, tracks.first().title, tracks.size)
}
statsByAlbum.addListener(MapChangeListener { /* keys() already in displayTitle order */ })
```

Composition (value → key → PK-natural tiebreak), incremental maintenance, and the PK-natural default all behave exactly as in the [`lirp-core` variants](#bucket-level-ordering). `bucketKeyOrdering` is available on all six registry-FX factory overloads; `bucketValueOrdering` is available on the four value-transform overloads (`registryFxProjection` / `registryFxMultiKeyProjection`, each in its single-lambda and two-phase forms). Neither is available on the aggregate-source `fxProjection` / `fxMultiKeyProjection` factories.

### Lifecycle — closing registry-backed FX projections

`RegistryFxProjection`, `RegistryFxMultiKeyProjection`, and their value-transform variants hold a live `CrudEvent` subscription from first access and implement `AutoCloseable`. Create them once per long-lived owner (e.g. a property delegate), or `close()` them when discarding a transient projection to release the core subscription and update subscription:

```kotlin
registryFxProjection(trackRepo, { it.albumName }) { album, tracks -> tracks.size }
    .use { statsByAlbum -> /* read statsByAlbum */ }   // subscription cancelled on exit
```

Aggregate-source FX projections (`fxProjection` / `fxMultiKeyProjection`) need no `close()` — their lifecycle is bound to the source collection's owning entity.

### Java Interop

Java callers use the `@JvmStatic` factories on `FxProjections`:

```java
FxProjection<Integer, String, AudioItem> byAlbum =
    FxProjections.fxProjection(() -> audioItems, AudioItem::getAlbumName, false);

// Subscribe to changes directly on the projection
byAlbum.addListener((MapChangeListener<String, List<AudioItem>>) change -> {
    if (change.wasAdded()) System.out.println("New album group: " + change.getKey());
    if (change.wasRemoved()) System.out.println("Album group removed: " + change.getKey());
});

// Read map state directly
int groupCount = byAlbum.size();
List<AudioItem> albumATracks = byAlbum.get("Album A");
```

`FxProjections` exposes the same matrix of value-transform and multi-key factories:

```java
// Value-transform over a registry source
TransformedRegistryFxProjection<Integer, String, AudioItem, AlbumStats> stats =
    FxProjections.registryFxProjection(
        trackRepo, AudioItem::getAlbumName, (album, tracks) -> new AlbumStats(album, tracks.size()), false);

// Multi-key over an aggregate source
FxMultiKeyProjection<Integer, String, AudioItem> byGenre =
    FxProjections.fxMultiKeyProjection(() -> audioItems, AudioItem::getGenres, false);
```

> Scalar and collection delegates remain on `FxProperties`; only the projection-map factories moved to `FxProjections`.

Kotlin callers should use `by fxProjection(...)` (and the `fxMultiKeyProjection` / `registry*` siblings) delegation.

## Source Declaration Order

The source delegate **must be declared before** the projection in the entity class body so that the `::property` reference is resolved correctly at delegation time.

## Observable Value-Transform Projections — `addOnEntriesChangedListener`

All four core value-transform projection maps and their four FX counterparts implement `ObservableProjection<PK, V>`, which exposes a per-entry change listener carrying both the old **and** new transformed value for each affected projection key.

### `ProjectionEntryChange<PK, V>`

Each listener invocation receives a `List<ProjectionEntryChange<PK, V>>` — one list per source delta, containing one entry per projection key whose transformed value changed. `ProjectionEntryChange` encodes the change type via nullability:

| `oldValue` | `newValue` | Meaning |
|------------|------------|---------|
| `null` | non-null | The key was added (create) |
| non-null | non-null | The key's value was replaced (update) |
| non-null | `null` | The key was removed (delete) |

### Registering and deregistering a listener

```kotlin
val projection: ObservableProjection<String, AlbumSummary> =
    registryProjection(trackRepo, { it.albumName }) { album, tracks ->
        AlbumSummary(album, tracks.size)
    }

val registration = projection.addOnEntriesChangedListener { changes ->
    for (change in changes) {
        when {
            change.oldValue == null -> println("created: ${change.key} -> ${change.newValue}")
            change.newValue == null -> println("deleted: ${change.key}")
            else -> println("updated: ${change.key}: ${change.oldValue} -> ${change.newValue}")
        }
    }
}

// Later — deregister the listener without closing the projection:
registration.close()
```

### Replay on subscription

When `addOnEntriesChangedListener` is called, the listener is invoked once synchronously with the current entries as adds (all with `oldValue = null`) so a late subscriber observes the full current state immediately. Subsequent source mutations then fire incrementally.

### Delivery guarantees

- **Batched per delta** — one listener invocation per source delta, carrying all per-key changes for that delta. A multi-key re-bucketing that affects several projection keys delivers them together, not one-by-one.
- **Same thread as the mutation** — listeners fire on the thread that mutated the source, in registration order.
- **Multiple listeners** — any number of listeners may be registered; each is independent.
- **`AutoCloseable` deregistration** — closing the returned `AutoCloseable` removes the listener without affecting other listeners or the projection itself.
- **`close()` clears listeners** — closing the projection (`CloseableProjection.close()`) also clears all listeners and releases the source subscription.

### Availability

`addOnEntriesChangedListener` is available on the **value-transform** variants of both core and FX projections:

| Projection | Module | Factory |
|-----------|--------|---------|
| `TransformedProjection` | lirp-core | `projection(source, keyExtractor) { pk, items -> V }` |
| `TransformedRegistryProjection` | lirp-core | `registryProjection(registry, keyExtractor) { pk, items -> V }` |
| `TransformedMultiKeyProjection` | lirp-core | `multiKeyProjection(source, keyExtractor) { pk, items -> V }` |
| `TransformedMultiKeyRegistryProjection` | lirp-core | `registryMultiKeyProjection(registry, keyExtractor) { pk, items -> V }` |
| `TransformedFxProjection` | lirp-fx | `fxProjection(source, keyExtractor) { pk, items -> V }` |
| `TransformedRegistryFxProjection` | lirp-fx | `registryFxProjection(registry, keyExtractor) { pk, items -> V }` |
| `TransformedFxMultiKeyProjection` | lirp-fx | `fxMultiKeyProjection(source, keyExtractor) { pk, items -> V }` |
| `TransformedRegistryFxMultiKeyProjection` | lirp-fx | `registryFxMultiKeyProjection(registry, keyExtractor) { pk, items -> V }` |

The four FX value-transform factories return `FxObservableProjection<PK, V>` — a single interface extending **both** JavaFX `ObservableMap<PK, V>` and `ObservableProjection<PK, V>`. A caller therefore keeps both subscription styles directly on the returned value, with no cast:

```kotlin
val albumStats: FxObservableProjection<String, AlbumStats> =
    fxProjection(::audioItems, AudioItem::albumName) { pk, items -> AlbumStats(pk, items.size) }

// JavaFX-native: bind to controls / observe per-entry map changes
albumStats.addListener(MapChangeListener { change -> /* update controls */ })

// Value-carrying CRUD stream: old + new transformed value per key
val registration = albumStats.addOnEntriesChangedListener { changes -> /* drive a derived registry */ }
```

This gives a consumer a single core-level listener API across both layers while preserving the full FX `ObservableMap`/`MapChangeListener` surface.

### Identity projection maps — deliberate exclusion

The identity projection maps (`Projection`, `RegistryProjection`, `MultiKeyProjection`, `MultiKeyRegistryProjection`) do **not** implement `ObservableProjection` and do not expose `addOnEntriesChangedListener`. This is a deliberate design decision, not an oversight.

Identity maps do not cache a per-key value. Their buckets hold `List<E>` directly in the backing map. To emit `ProjectionEntryChange<PK, List<E>>` with correct old/new bucket contents, the implementation would need to retain a copy of the previous bucket for each key on every mutation. The `ProjectionCore` engine fires its `onBucketsChanged` notification **after** the backing map has already been mutated, so the old bucket contents are no longer available at notification time without additional retention.

This extra per-key retention cost is not justified for the identity maps — the primary consumer motivating the interface is a downstream registry that tracks one derived object per **transformed** bucket value, which only value-transform maps provide. For bucket-set change notifications on identity maps, use `addOnBucketsChangedListener`.

### Repository subscription vs. projection entries-changed listener

Repository and aggregate-root subscriptions (`registry.subscribe { event: CrudEvent -> … }` or `entity.subscribe { event: MutationEvent -> … }`) and the projection entries-changed listener serve different purposes:

| | Repository/aggregate-root subscription | Projection entries-changed listener |
|---|---|---|
| **Key** | Entity id | Projection key (bucket) |
| **Payload** | The entity (source of truth) | The grouped/transformed value (derived view) |
| **Use when** | Reacting to individual entity lifecycle — an entity was created, updated, or deleted | Reacting to derived-view changes — a bucket's transformed value changed after re-keying, filtering, or transform |
| **Granularity** | One event per entity mutation | One list per source delta, containing all affected projection keys |

The two surfaces are not relabelings of each other:

- **Fan-out:** A single entity `CrudEvent` (one entity mutation) can produce **multiple** `ProjectionEntryChange` entries when the entity's multi-key extractor assigns it to several projection keys.
- **Coalescing:** Several entity `CrudEvent`s affecting the same projection key coalesce into a single bucket delta — the listener fires once per source flush, not once per entity.

Subscribing to both simultaneously is valid and produces no double-delivery. Closing the projection (via `close()`) releases the projection listener independently from the repository subscription — each can be torn down on its own lifecycle.

## Thread Safety

All projection maps use `ConcurrentSkipListMap` as the backing bucket store. Value-transform views cache derived values in a `ConcurrentHashMap` and maintain a separate ordered index (a `TreeMap`, whose comparator is the resolved bucket ordering — PK natural order by default) that determines their exposed iteration order; `entries` / `keys` / `values` on a value-transform view return a stable ordered snapshot taken under a short lock. Iteration over `keys`, `values`, `entries`, plus calls to `size`, `containsKey`, and `get`, never throw `ConcurrentModificationException` — even when the source collection or registry mutates from a different thread concurrently with iteration, including concurrent multi-key key-set churn.

Readers observe a **weakly-consistent** snapshot of map state at the point of access. Entries added concurrently may or may not be visible mid-iteration; iteration finishes without error in either case. The projection does not provide cross-thread atomicity for compound read-modify-write of an individual bucket — that contract is unchanged from the existing single-thread mutation model. Mutations still flow through the source collection's projection callback (lirp-core) or `ListChangeListener` / `SetChangeListener` (lirp-fx), and those callbacks fire on the same thread that performed the source mutation.

For FX consumers, the [`dispatchToFxThread`](JavaFX-Integration#fx-thread-dispatch) parameter and the `ReactiveScope.flowScope` `Channel` alternative (when `dispatchToFxThread = false`) continue to serialize `MapChangeListener` notifications exactly as documented in [FX Thread Dispatch](JavaFX-Integration#fx-thread-dispatch). The choice of backing map is orthogonal to dispatch — the CME-free iteration guarantee applies regardless of which dispatch mode is selected.
