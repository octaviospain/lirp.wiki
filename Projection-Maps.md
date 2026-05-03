# Projection Maps

A projection map is a DDD-style derived read-only view — not an aggregate. It groups entities from a source collection into a `Map<PK, List<E>>` keyed by a secondary property. Unlike aggregate delegates, a projection map holds no IDs and does not require `@Aggregate` — it is purely a derived view of another collection's content.

LIRP provides two projection map implementations:

| Class | Module | Map type | Source type | Auto-subscribes via |
|-------|--------|----------|-------------|---------------------|
| `ProjectionMap` | lirp-core | `Map<PK, List<E>>` | `AggregateCollectionRef<K, E>` | Internal `projectionCallback` on aggregate delegate |
| `FxProjectionMap` | lirp-fx | `ObservableMap<PK, List<E>>` | `FxObservableCollection<K, E>` | JavaFX `ListChangeListener` / `SetChangeListener` |

Both implementations:
- **Lazy initialization** — source subscription and initial state build on the first access
- **Incremental updates** — only the affected bucket key changes on each source add/remove
- **Natural key ordering** — `ConcurrentSkipListMap` backing preserves sorted keys with CME-free iteration under concurrent reads
- **Read-only** — mutation methods throw `UnsupportedOperationException`; all mutations flow through the source collection
- **Empty bucket cleanup** — removing the last entity from a group removes the key entirely

## Core Projection Map (lirp-core)

### Factory Function

```kotlin
fun <K : Comparable<K>, PK : Comparable<PK>, E : IdentifiableEntity<K>> projectionMap(
    sourceRef: () -> AggregateCollectionRef<K, E>,
    keyExtractor: (E) -> PK
): ProjectionMap<K, PK, E>
```

`ProjectionMap` implements `Map<PK, List<E>>` directly, so reads like `projection.size`, `projection["key"]`, `projection.keys` work without unwrapping. Use it as a property delegate:

```kotlin
class AudioLibrary(override val id: Int) : ReactiveEntityBase<Int, AudioLibrary>() {
    override val uniqueId = "audio-library-$id"

    @Aggregate(onDelete = CascadeAction.DETACH)
    val audioItems by mutableAggregateList<Int, AudioItem>()

    val byAlbum by projectionMap(::audioItems, AudioItem::albumName)

    override fun clone() = AudioLibrary(id)
}
```

The projection auto-subscribes to source collection changes via an internal callback mechanism on the aggregate delegate. When entities are added to or removed from `audioItems`, `byAlbum` updates automatically.

### Auto-Subscription

`ProjectionMap` registers a `projectionCallback` on the underlying `AbstractMutableAggregateCollectionRefDelegate` during initialization. This callback fires after every add, remove, or clear operation on the source collection with the diff (added/removed elements). The projection applies the diff incrementally without rebuilding.

No manual notification is required — mutating the source collection is sufficient:

```kotlin
val library = AudioLibrary(1)
library.audioItems.add(MutableAudioItem(1, "Track A", "Jazz"))
// library.byAlbum["Jazz"] now contains the item — no manual refresh needed
```

## JavaFX Projection Map (lirp-fx)

### Factory Function

```kotlin
fun <K : Comparable<K>, PK : Comparable<PK>, E : IdentifiableEntity<K>> fxProjectionMap(
    sourceRef: () -> FxObservableCollection<K, E>,
    keyExtractor: (E) -> PK,
    dispatchToFxThread: Boolean = true
): FxProjectionMap<K, PK, E>
```

`FxProjectionMap` directly implements `ObservableMap<PK, List<E>>`, so listener registration and map reads work on the instance itself:

```kotlin
@Aggregate(onDelete = CascadeAction.DETACH)
val audioItems by fxAggregateList<Int, AudioItem>(dispatchToFxThread = false)

val byAlbum by fxProjectionMap(::audioItems, AudioItem::albumName)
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

### Java Interop

Java callers use `FxProperties.fxProjectionMap(...)`:

```java
FxProjectionMap<Integer, String, AudioItem> byAlbum =
    FxProperties.fxProjectionMap(() -> audioItems, AudioItem::getAlbumName, false);

// Subscribe to changes directly on the projection
byAlbum.addListener((MapChangeListener<String, List<AudioItem>>) change -> {
    if (change.wasAdded()) System.out.println("New album group: " + change.getKey());
    if (change.wasRemoved()) System.out.println("Album group removed: " + change.getKey());
});

// Read map state directly
int groupCount = byAlbum.size();
List<AudioItem> albumATracks = byAlbum.get("Album A");
```

Kotlin callers should use `by fxProjectionMap(...)` delegation.

## Source Declaration Order

The source delegate **must be declared before** the projection in the entity class body so that the `::property` reference is resolved correctly at delegation time.

## Thread Safety

Both `ProjectionMap` and `FxProjectionMap` use `ConcurrentSkipListMap` as the backing map. Iteration over `keys`, `values`, `entries`, plus calls to `size`, `containsKey`, and `get`, never throw `ConcurrentModificationException` — even when the source collection mutates from a different thread concurrently with iteration.

Readers observe a **weakly-consistent** snapshot of map state at the point of access. Entries added concurrently may or may not be visible mid-iteration; iteration finishes without error in either case. The projection does not provide cross-thread atomicity for compound read-modify-write of an individual bucket — that contract is unchanged from the existing single-thread mutation model. Mutations still flow through the source collection's projection callback (lirp-core) or `ListChangeListener` / `SetChangeListener` (lirp-fx), and those callbacks fire on the same thread that performed the source mutation.

For FX consumers, the [`dispatchToFxThread`](JavaFX-Integration#fx-thread-dispatch) parameter and the `ReactiveScope.flowScope` `Channel` alternative (when `dispatchToFxThread = false`) continue to serialize `MapChangeListener` notifications exactly as documented in [FX Thread Dispatch](JavaFX-Integration#fx-thread-dispatch). The choice of backing map is orthogonal to dispatch — the CME-free iteration guarantee applies regardless of which dispatch mode is selected.
