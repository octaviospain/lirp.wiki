# JavaFX Integration (lirp-fx)

The `lirp-fx` module bridges lirp's mutable aggregate collection delegates with JavaFX `ObservableList` and `ObservableSet`. It provides `fxAggregateList()` and `fxAggregateSet()` factory functions that produce proxies implementing both the JavaFX observable contract and lirp's `AggregateCollectionRef` interface.

## Factory Functions

### fxAggregateList

```kotlin
fun <K : Comparable<K>, E : IdentifiableEntity<K>> fxAggregateList(
    initialIds: List<K> = emptyList(),
    dispatchToFxThread: Boolean = true
): FxAggregateListProxy<K, E>
```

Returns an `FxAggregateListProxy` that implements `ObservableList<E>` and `AggregateCollectionRef<K, E>`. Use it as a property delegate:

```kotlin
@Aggregate(onDelete = CascadeAction.DETACH)
val tracks by fxAggregateList<Int, Track>(initialTrackIds)
```

### fxAggregateSet

```kotlin
fun <K : Comparable<K>, E : IdentifiableEntity<K>> fxAggregateSet(
    initialIds: Set<K> = emptySet(),
    dispatchToFxThread: Boolean = true
): FxAggregateSetProxy<K, E>
```

Returns an `FxAggregateSetProxy` that implements `ObservableSet<E>` and `AggregateCollectionRef<K, E>`. Per the JavaFX `SetChangeListener` contract, batch operations fire one `Change` per element.

```kotlin
@Aggregate(onDelete = CascadeAction.DETACH)
val playlists by fxAggregateSet<Int, Playlist>(initialPlaylistIds)
```

## How Fx Proxies Work

Each fx proxy wraps a `MutableAggregateListProxy` or `MutableAggregateSetProxy` from lirp-core. The proxy maintains a **local element cache** in parallel with the inner proxy's backing ID collection:

- **Mutations** update both the inner proxy (for ID tracking and serialization) and the local cache (for element references and JavaFX `Change` snapshotting).
- **Read operations** (`get`, `size`, `iterator`) use the local cache, avoiding registry resolution overhead.
- **JavaFX `Change` objects** are constructed from the local cache snapshots taken before/after mutation.

When an entity using fx delegates is added to a repository, `RegistryBase.bindEntityRefs` detects the `FxObservableCollectionProxy` interface and recursively unwraps it to reach the inner mutable delegate for registry binding and collection emission callback injection.

## Dual Notification

A single mutation fires **both**:

1. **JavaFX listener notifications** -- `ListChangeListener.Change` or `SetChangeListener.Change`, delivered to all registered listeners.
2. **Lirp `CollectionChangeEvent`** -- wrapped in an `AggregateMutationEvent` on the entity's event stream, delivered to all entity subscribers.

```kotlin
// JavaFX binding
playlist.tracks.addListener(ListChangeListener { change ->
    // Fires on add/remove/set/clear
})

// Lirp subscription
playlist.subscribeToCollectionChanges("tracks") { event ->
    println("${event.type}: +${event.added.size} -${event.removed.size}")
}

// Both fire for a single mutation:
playlist.tracks.add(newTrack)
```

This enables UI components to observe the same data source as domain event handlers without additional wiring.

## FX Thread Dispatch

The `dispatchToFxThread` parameter controls where JavaFX listener notifications are delivered:

| Value | Behavior |
|-------|----------|
| `true` (default) | If the mutation occurs off the FX Application Thread, notifications are dispatched via `Platform.runLater`. If already on the FX thread, they fire synchronously. |
| `false` | Notifications are dispatched asynchronously on `ReactiveScope.flowScope`, consistent with how lirp events are dispatched. |

Both JavaFX listener notifications (when `dispatchToFxThread = false`) and lirp's `CollectionChangeEvent` are dispatched on the same `flowScope`, maintaining a consistent asynchronous model.

## Dependency Setup

JavaFX is declared as `compileOnly` in the `lirp-fx` module -- you provide your own JavaFX version at runtime:

```kotlin
dependencies {
    implementation("net.transgressoft:lirp-fx:<version>")
    implementation("org.openjfx:javafx-base:21")  // your JavaFX version
}
```

For headless testing (CI environments), add [OpenJFX Monocle](https://github.com/TestFX/Monocle):

```kotlin
testImplementation("org.testfx:openjfx-monocle:21.0.2")
```

Configure module-path patching in your test JVM args to enable Monocle as the headless Glass platform.

## RegistryBase Integration

The `FxObservableCollectionProxy` interface (defined in `lirp-core`) enables `RegistryBase` to detect fx proxies without a circular dependency on `lirp-fx`. When `RegistryBase.bindEntityRefs` encounters a delegate that implements `FxObservableCollectionProxy`, it:

1. Calls `innerMutableProxy` to get the wrapped `MutableAggregateListProxy` or `MutableAggregateSetProxy`.
2. Recursively unwraps to reach the `AbstractMutableAggregateCollectionRefDelegate`.
3. Binds the registry and injects the collection emission callback.

This means fx proxies participate fully in lirp's aggregate lifecycle: cascade actions, registry binding, and collection change events all work identically to non-fx mutable delegates.