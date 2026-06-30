# JavaFX Integration (lirp-fx)

The `lirp-fx` module bridges lirp's mutable aggregate collection delegates with JavaFX `ObservableList` and `ObservableSet`. It provides `fxAggregateList()` and `fxAggregateSet()` factory functions that produce observable collections implementing both the JavaFX observable contract and lirp's `AggregateCollectionRef` interface.

## Factory Functions

### fxAggregateList

```kotlin
fun <K : Comparable<K>, E : IdentifiableEntity<K>> fxAggregateList(
    initialIds: List<K> = emptyList(),
    dispatchToFxThread: Boolean = true,
    lazySnapshot: Boolean = false
): FxAggregateList<K, E>
```

Returns an `FxAggregateList` that implements `ObservableList<E>` and `AggregateCollectionRef<K, E>`. Use it as a property delegate:

```kotlin
@ToManyAggregates(onDelete = CascadeAction.DETACH)
val tracks by fxAggregateList<Int, Track>(initialTrackIds)
```

### fxAggregateSet

```kotlin
fun <K : Comparable<K>, E : IdentifiableEntity<K>> fxAggregateSet(
    initialIds: Set<K> = emptySet(),
    dispatchToFxThread: Boolean = true,
    lazySnapshot: Boolean = false
): FxAggregateSet<K, E>
```

Returns an `FxAggregateSet` that implements `ObservableSet<E>` and `AggregateCollectionRef<K, E>`. Per the JavaFX `SetChangeListener` contract, batch operations fire one `Change` per element.

```kotlin
@ToManyAggregates(onDelete = CascadeAction.DETACH)
val playlists by fxAggregateSet<Int, Playlist>(initialPlaylistIds)
```

### fxProjection

See [Projection Maps](Projection-Maps) for full documentation, usage examples, and Java interop.

## How Fx Collections Work

Each fx collection wraps a `MutableAggregateList` or `MutableAggregateSet` from lirp-core. The fx collection maintains a **local element cache** in parallel with the inner collection's backing ID store:

- **Mutations** update both the inner collection (for ID tracking and serialization) and the local cache (for element references and JavaFX `Change` snapshotting).
- **Read operations** (`get`, `size`, `iterator`) use the local cache, avoiding registry resolution overhead.
- **JavaFX `Change` objects** are constructed from the local cache snapshots taken before/after mutation.

When an entity using fx delegates is added to a repository, `RegistryBase.bindEntityRefs` detects the `FxObservableCollection` interface and recursively unwraps it to reach the inner mutable delegate for registry binding and collection emission callback injection.

## Lazy-Snapshot Mode

For collections with 10k+ entities, the default local element cache doubles memory consumption: the inner collection holds entity IDs, while the fx proxy holds a parallel list of entity references. Pass `lazySnapshot = true` to eliminate the cache entirely:

```kotlin
@ToManyAggregates(onDelete = CascadeAction.DETACH)
val items by fxAggregateList<Int, AudioItem>(lazySnapshot = true)
```

In lazy-snapshot mode:

- `size` returns `innerProxy.size` (ID count, no registry access)
- `get(index)` resolves the entity from the registry on each call
- `iterator()` snapshots `innerProxy.resolveAll()` at the time of the call
- `contains(element)` delegates to the inner proxy's ID-based check
- All mutation operations (`add`, `addAll`, `remove`, `removeAt`, `removeAll`, `retainAll`, `clear`, `set`, `setAll`) skip the local cache update
- `syncLocalCache()` is a no-op
- All `ListChangeListener.Change` / `SetChangeListener.Change` notifications fire identically to eager mode

**Trade-off:** Per-access registry lookups replace cache hits. For large collections where memory savings outweigh lookup latency, lazy-snapshot mode is the correct choice.

**Precondition:** The entity must be added to a repository before any structural access that resolves entities (`get`, `iterator`, `resolveAll`). This is the same precondition as all aggregate collection delegates; eager mode hides it by caching references at add-time.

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

![JavaFX notification dispatch](./images/fx-thread-dispatch.svg)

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

The `FxObservableCollection` interface (defined in `lirp-core`) enables `RegistryBase` to detect fx proxies without a circular dependency on `lirp-fx`. When `RegistryBase.bindEntityRefs` encounters a delegate that implements `FxObservableCollection`, it:

1. Calls `innerMutableProxy` to get the wrapped `MutableAggregateList` or `MutableAggregateSet`.
2. Recursively unwraps to reach the `AbstractMutableAggregateCollectionRefDelegate`.
3. Binds the registry and injects the collection emission callback.

This means fx proxies participate fully in lirp's aggregate lifecycle: cascade actions, registry binding, and collection change events all work identically to non-fx mutable delegates.

## Scalar Property Delegates

`lirp-fx` provides scalar property delegates that bridge individual lirp reactive properties with JavaFX property types. These delegates wrap standard JavaFX `Simple*Property` classes and do not represent aggregate references, so they require neither `@ToOneAggregate` nor `@ToManyAggregates` (see [Annotations Guide](#annotations-guide) below).

### Available Factory Functions

| Factory | Return Type | JavaFX Base |
|---------|-------------|-------------|
| `fxString(initialValue, dispatchToFxThread)` | `LirpStringProperty` | `SimpleStringProperty` |
| `fxInteger(initialValue, dispatchToFxThread)` | `LirpIntegerProperty` | `SimpleIntegerProperty` |
| `fxDouble(initialValue, dispatchToFxThread)` | `LirpDoubleProperty` | `SimpleDoubleProperty` |
| `fxFloat(initialValue, dispatchToFxThread)` | `LirpFloatProperty` | `SimpleFloatProperty` |
| `fxLong(initialValue, dispatchToFxThread)` | `LirpLongProperty` | `SimpleLongProperty` |
| `fxBoolean(initialValue, dispatchToFxThread)` | `LirpBooleanProperty` | `SimpleBooleanProperty` |
| `fxObject<T>(initialValue, dispatchToFxThread)` | `LirpObjectProperty<T>` | `SimpleObjectProperty<T?>` |

### Entity Declaration

Declare scalar delegates as `val` properties — each exposes a typed JavaFX property:

```kotlin
class MyEntity(override val id: Int, name: String, score: Double) :
    ReactiveEntityBase<Int, MyEntity>(), IdentifiableEntity<Int> {

    val nameProperty: StringProperty by fxString(name)
    val scoreProperty: DoubleProperty by fxDouble(score)
    val activeProperty: BooleanProperty by fxBoolean(false)
    val tagProperty: ObjectProperty<String?> by fxObject<String?>(null)

    override fun clone() = MyEntity(id, nameProperty.get(), scoreProperty.get())
}
```

### Dual Notification for Scalar Properties

When the entity is added to a repository, `RegistryBase.bindEntityRefs` detects each `FxScalarPropertyDelegate` in the entity's `delegateRegistry` (via the `FxScalarPropertyDelegate` cross-module interface defined in `lirp-core`) and injects a mutation callback. From that point, setting a value fires:

1. **JavaFX `ChangeListener` notifications** — all listeners registered on the property receive `(observable, oldValue, newValue)`.
2. **Lirp event on the entity's publisher** — no clone of the entity is taken. The per-property change is delivered as a `PropertyChanged` event carrying the immutable `oldValue`/`newValue` scalars captured synchronously at assignment time, alongside the `entity` reference.

```kotlin
entity.nameProperty.addListener { _, old, new ->
    println("Name changed: $old -> $new")
}

entity.subscribe { event ->
    when (event) {
        is PropertyChanged<*, *, *> ->
            println("${event.property.name}: ${event.oldValue} -> ${event.newValue}")
        else -> { /* AggregateMutationEvent (bubble-up / collection change) — inspect event.childEvent */ }
    }
}

entity.nameProperty.set("Updated")
// Both callbacks fire for this single mutation.
```

Setting a property on an entity that has **not** been added to a repository still updates the value and fires JavaFX `ChangeListener`s; no `PropertyChanged` event is emitted (no callback has been bound).

### withEventsDisabled Behavior

When event emission is suppressed (via `withEventsDisabled`), the mutation still executes and JavaFX `ChangeListener`s still fire, but no `PropertyChanged` event is emitted on the entity's publisher.

### RegistryBase Wiring

The `FxScalarPropertyDelegate` interface (defined in `lirp-core`, implemented by all `Lirp*Property` classes) has a single method:

```kotlin
fun bindMutationCallback(callback: (Any?, Any?, () -> Unit) -> Unit)
```

The two `Any?` parameters are the captured old and new scalar values. The JavaFX property delegates capture `oldValue = get()` **before** invoking `super.set(newValue)`, then thread both values into the callback.

`RegistryBase.bindEntityRefs` iterates the entity's `delegateRegistry`, detects instances of `FxScalarPropertyDelegate`, and calls `bindMutationCallback` with a lambda that wraps each `set()` call in `ReactiveEntityBase.emitFxScalarMutation`, threading the captured old/new values into the event path. There is no clone-before-mutation ordering — the immutable scalars captured at assignment time supply the `oldValue`/`newValue` carried by the emitted `PropertyChanged` event.

### Java Static Factory Access

Java callers use `FxProperties` for static factory access instead of top-level Kotlin functions:

```java
LirpStringProperty name  = FxProperties.fxString("default", true);
LirpIntegerProperty age  = FxProperties.fxInteger(0, true);
LirpDoubleProperty score = FxProperties.fxDouble(0.0, true);
LirpBooleanProperty active = FxProperties.fxBoolean(false, true);
LirpObjectProperty<String> tag = FxProperties.fxObject(null, true);

// Collection factories also available via FxProperties:
FxAggregateList<Integer, Track> tracks =
    FxProperties.fxAggregateList(List.of(), true);
```

Method names mirror the top-level Kotlin factory functions, using the `fx` prefix consistently.

## Annotations Guide

The `lirp-fx` delegates have different annotation requirements depending on whether they represent **aggregate references** (entity-to-entity relationships) or **reactive property wrappers** (scalar values).

### `@ToOneAggregate` / `@ToManyAggregates` — required for aggregate reference delegates only

Aggregate reference delegates must carry an aggregate annotation so KSP can generate the reference accessor. The annotation depends on the delegate's cardinality: scalar (to-one) references take `@ToOneAggregate`, collection (to-many) references take `@ToManyAggregates`.

| Delegate | Type | Annotation |
|----------|------|------------|
| `aggregate()` / `optionalAggregate()` | scalar entity reference | `@ToOneAggregate` |
| `aggregateList()` / `aggregateSet()` | read-only collection reference | `@ToManyAggregates` |
| `mutableAggregateList()` / `mutableAggregateSet()` | mutable collection reference | `@ToManyAggregates` |
| `fxAggregateList()` / `fxAggregateSet()` | JavaFX collection reference | `@ToManyAggregates` |
| `fxString()`, `fxInteger()`, `fxDouble()`, etc. | scalar property wrapper | None |
| `reactiveProperty()` | scalar property wrapper | None |

Applying `@ToManyAggregates` to a single (non-collection) reference is a compile error directing you to `@ToOneAggregate`, and vice versa. Without the matching annotation, the KSP processor does not generate the reference accessor, and `RegistryBase` throws `IllegalStateException` at runtime when binding the entity's references.

### `@PersistenceMapping` and `@PersistenceProperty` — SQL persistence only

These annotations are only relevant when using `SqlRepository`. They are not needed for `VolatileRepository`, `JsonFileRepository`, or any `lirp-fx` delegate.

- **`@PersistenceMapping`** — placed on the entity class to trigger SQL table definition generation. Convention-over-configuration infers the table name from the class name; use the `name` parameter to override.
- **`@PersistenceProperty`** — placed on individual properties to customize SQL column details (name, length, precision, scale, type). Optional — defaults are inferred from Kotlin types.