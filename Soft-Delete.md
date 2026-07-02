# Soft Delete

This page explains LIRP's first-class soft-delete feature: how to mark an entity as deleted
without erasing it, how default reads exclude soft-deleted entities, how to opt back in with the
Query DSL, how cascade modes are honored, and how soft delete is persisted across SQL and JSON.

Soft delete marks an entity as logically deleted by stamping a `deletedAt` timestamp, while
keeping the row in the database and the instance resident in memory. The entity disappears from
default reads but can be restored, and its foreign-key references stay intact. This contrasts with
`remove()`, which remains the **hard-delete** primitive that erases the row.

---

## Making an Entity Soft-Deletable

Implement `MutableSoftDeletable` (which extends `SoftDeletable`) and back `deletedAt` with a
reactive property:

```kotlin
import net.transgressoft.lirp.entity.MutableSoftDeletable
import net.transgressoft.lirp.entity.ReactiveEntityBase
import java.time.Instant

class Track(override val id: Int, val title: String) :
    ReactiveEntityBase<Int, Track>(), MutableSoftDeletable {

    var genre: String by reactiveProperty("")

    override var deletedAt: Instant? by reactiveProperty(null)

    override val uniqueId: String get() = "track-$id"
    override fun clone() = Track(id, title).also {
        it.withEventsDisabled {
            it.genre = genre
            it.deletedAt = deletedAt
        }
    }
}
```

| Interface | Role |
|-----------|------|
| `SoftDeletable` | Read-only contract: exposes `val deletedAt: Instant?`. An entity is soft-deleted when `deletedAt` is non-null. |
| `MutableSoftDeletable` | Adds `override var deletedAt: Instant?` so the framework can set/clear the timestamp without reflection. |

`softDelete()` / `restore()` require `MutableSoftDeletable`. An entity that only implements the
read-only `SoftDeletable` participates in default-exclude reads but cannot be mutated through the
soft-delete API.

---

## The `softDelete` / `restore` API

```kotlin
fun softDelete(entity: T): Boolean
fun restore(entity: T): Boolean
```

```kotlin
val repo = TrackRepository()
val track = repo.create(1, "Bohemian Rhapsody")

repo.softDelete(track)   // deletedAt = now; excluded from default reads, still in memory
repo.findById(1)         // Optional.empty

repo.restore(track)      // deletedAt = null; visible again
repo.findById(1)         // Optional[Track(1)]
```

| Method | Effect | Returns `false` when |
|--------|--------|----------------------|
| `softDelete(entity)` | Sets `deletedAt` to the current instant, deindexes the entity, runs cascade, emits `SOFT_DELETE`. | Entity not present, or already soft-deleted. |
| `restore(entity)` | Clears `deletedAt` to `null`, reindexes the entity, emits `RESTORE`. | Entity not present, or not soft-deleted. |

Both operations are atomic with respect to concurrent callers: the check-then-act transition is
guarded per entity, so racing `softDelete` / `restore` / `remove` calls cannot double-emit events
or corrupt secondary-index state.

`remove()` is unaffected — it is still a hard delete that erases the entity entirely and emits a
`DELETE` event. Soft delete is a separate, non-destructive operation.

---

## Default-Exclude Reads

Once an entity is soft-deleted it is excluded from **every** read surface by default:

```kotlin
repo.softDelete(track)

repo.findById(1)                 // empty
repo.contains(1)                 // false
repo.size()                      // does not count it
repo.forEach { ... }             // iteration skips it
repo.search { true }             // omits it
repo.findFirst { ... }           // omits it
repo.findByUniqueId("track-1")   // empty
repo.findByIndex(Track::genre, "rock")  // omits it
repo.query { ... }               // omits it
```

The exclusion is fail-closed and applied uniformly across iteration, id/unique-id lookup,
predicate search, index lookups, the Query DSL, and projections — there is no read entry point
that silently leaks soft-deleted entities.

---

## Opting Back In via the Query DSL

The Query DSL exposes two mutually-exclusive verbs to override the default exclusion:

```kotlin
// Default: soft-deleted entities excluded
val active = repo.query { where { Track::genre eq "rock" } }.toList()

// Include soft-deleted alongside active
val all = repo.query {
    where { Track::genre eq "rock" }
    includeDeleted()
}.toList()

// Only soft-deleted entities
val deleted = repo.query { onlyDeleted() }.toList()
```

| Verb | Result set |
|------|------------|
| *(neither)* | Active entities only (default). |
| `includeDeleted()` | Active **and** soft-deleted entities. |
| `onlyDeleted()` | Soft-deleted entities only. |

`includeDeleted()` and `onlyDeleted()` are mutually exclusive — calling both on the same query
throws `IllegalStateException`. The query planner routes these flags through its index/scan
strategies consistently, so the opt-in is honored regardless of whether a query resolves through
an index or a full scan.

### Cross-aggregate `via` queries

Visibility flags extend to cross-aggregate [`via`](Query-DSL#cross-aggregate-queries-via) queries. A single visibility mode defines **one visible set** applied to **both** parent enumeration and child resolution (strict mirror): under `onlyDeleted()`, a soft-deleted parent referencing only *active* children does not match, because those active children are invisible in that view.

```kotlin
// Soft-deleted playlists that reference a soft-deleted track priced over 100.
val deletedHits = playlists.query {
    onlyDeleted()
    where { Playlist::trackIds via tracks anyMatch { Track::price gt 100.0 } }
}.toList()
```

This applies to all four via operators (`anyMatch` / `allMatch` / `noneMatch` / `where`) and to multi-`via` compounds combined with `and` / `or` / `!`; the default (no-flag) path remains active-only. See [Soft-delete visibility with `via`](Query-DSL#soft-delete-visibility-with-via) for the full semantics, including the `onlyDeleted` vacuous-truth rules.

---

## Cascade Behavior

`softDelete` honors the cascade mode declared on every aggregate reference — both scalar
(`@ToOneAggregate`) and collection (`@ToManyAggregates`) references:

| Cascade mode | Soft-delete behavior |
|--------------|----------------------|
| `CASCADE` | Propagates soft deletion to each referenced child. |
| `RESTRICT` | Blocks (throws) when at least one referenced child is still active (`deletedAt == null`). |
| `DETACH` | Leaves referenced children unchanged. |
| `NONE` | Leaves referenced children unchanged. |

All `RESTRICT` checks are evaluated **before** any `CASCADE` mutation, so a `RESTRICT` decision
reflects the pre-cascade state of children rather than a state already mutated by a cascade pass
earlier in the same operation. This mirrors the semantics of the hard-delete cascade.

---

## Events

`softDelete` and `restore` emit dedicated events on the repository's `CrudEvent` stream:

| Operation | Event | `CrudEvent.Type` |
|-----------|-------|------------------|
| `softDelete(entity)` | `StandardCrudEvent.SoftDelete` | `SOFT_DELETE` (410) |
| `restore(entity)` | `StandardCrudEvent.Restore` | `RESTORE` (420) |

Both are subtypes of the existing `CrudEvent` sealed hierarchy, so existing subscribers continue
to compile — but an exhaustive `when` over `CrudEvent` / `StandardCrudEvent` must add branches for
the new subtypes (see [Migration](#migration-breaking-change)).

```kotlin
repo.subscribe(CrudEvent.Type.SOFT_DELETE) { event ->
    println("Soft-deleted: ${event.entities.values}")
}
repo.subscribe(CrudEvent.Type.RESTORE) { event ->
    println("Restored: ${event.entities.values}")
}
```

`CrudEvent` also exposes convenience predicates `isSoftDelete()` and `isRestore()`.

---

## Persistence

Soft delete and restore flow through the existing debounced write pipeline — no new write-path
configuration is required.

| Store | Behavior |
|-------|----------|
| `SqlRepository` | `softDelete` persists as an `UPDATE` setting `deleted_at` to the current instant; `restore` sets it back to `NULL`. The row is never deleted. |
| `JsonFileRepository` | `deletedAt` is serialized as part of the entity and round-trips on reload. |
| `VolatileRepository` | In-memory only; the timestamp lives on the resident instance. |

**Load is unfiltered.** On reload, an `SqlRepository` reads *all* rows — including soft-deleted
ones — into memory (`SELECT *` with no `deleted_at IS NULL` predicate), and the default-exclude
read layer hides them from default reads. This keeps soft-deleted entities resident so they remain
restorable and their foreign-key references stay valid.

**`@Version` interaction.** For entities with an optimistic-locking `@Version` property, both
`softDelete` and `restore` increment the version on each persisted operation, exactly like any
other update. See [Transactional Boundaries](Transactional-Boundaries#optimistic-locking-with-version).

### KSP `deleted_at` column injection

For entities annotated with `@PersistenceMapping` that implement `SoftDeletable`, the KSP
processor automatically injects a nullable `deleted_at` column into the generated
`<Entity>_LirpTableDef` — no manual table annotation is needed:

```kotlin
@PersistenceMapping
class Track(override val id: Int, val title: String) :
    ReactiveEntityBase<Int, Track>(), MutableSoftDeletable {
    override var deletedAt: Instant? by reactiveProperty(null)
    // ...
}
// Generated Track_LirpTableDef includes a nullable `deleted_at` timestamp column.
```

The column is detected through the full transitive supertype graph, so implementing
`SoftDeletable` through an abstract base class is recognized as well.

> **Existing tables:** LIRP creates tables with `CREATE TABLE IF NOT EXISTS` and does not add
> columns to tables that already exist. Adding soft delete to an already-deployed entity requires
> a schema migration — e.g. `ALTER TABLE track ADD COLUMN deleted_at TIMESTAMP NULL` — before
> deploying the soft-deletable code.

---

## Projections

Core and JavaFX registry projections react to soft delete and restore automatically: a
`SOFT_DELETE` removes the entity from its projection bucket, and a `RESTORE` re-adds it. Read-only
projection maps therefore reflect the default-exclude view without any extra wiring. See
[Projection Maps](Projection-Maps) and [JavaFX Integration](JavaFX-Integration).

---

## Semantics at a Glance

| | `remove()` (hard delete) | `softDelete()` |
|--|--------------------------|----------------|
| Row in database | Erased | Kept, `deleted_at` set |
| Instance in memory | Evicted | Resident (restorable) |
| Foreign-key references | Broken | Intact |
| Visible in default reads | No (gone) | No (excluded) |
| Recoverable | No | Yes, via `restore()` |
| Event | `DELETE` | `SOFT_DELETE` / `RESTORE` |

---

## Migration (Breaking Change)

_Applies to 3.1.0._

`StandardCrudEvent.SoftDelete` and `StandardCrudEvent.Restore` are new subtypes of the sealed
`CrudEvent` hierarchy. Any **exhaustive** `when` expression over `CrudEvent` or `StandardCrudEvent`
will no longer compile until it handles the new cases:

```kotlin
when (event) {
    is StandardCrudEvent.Create<*, *> -> ...
    is StandardCrudEvent.Update<*, *> -> ...
    is StandardCrudEvent.Delete<*, *> -> ...
    is StandardCrudEvent.SoftDelete<*, *> -> ...   // new
    is StandardCrudEvent.Restore<*, *> -> ...      // new
    else -> ...
}
```

Add the two branches (or an `else`) to restore exhaustiveness.

---

## See Also

- [Core Concepts](Core-Concepts) — reactive entities, the event system, repository contract
- [Query DSL](Query-DSL) — filtering, ordering, pagination; `includeDeleted()` / `onlyDeleted()`
- [DDD & Aggregates](DDD-and-Aggregates) — aggregate references and cascade modes
- [SQL Persistence](SQL-Persistence) — `SqlRepository`, `@Version` optimistic locking
- [Transactional Boundaries](Transactional-Boundaries) — atomic boundaries and `@Version` conflicts
