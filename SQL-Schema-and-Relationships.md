# SQL Schema and Relationships

This page covers the schema-level behaviour of `lirp-sql`: how `SqlRepository` creates tables on startup, how `@ToOneAggregate` and `@ToManyAggregates` references materialise as foreign keys and junction tables, the opt-in `SqlTableDef` capability interfaces that gate optimistic locking and FK/junction support, and the relationship-level dialect caveats. For column-level type mapping see [SQL Mappings](SQL-Mappings); for repository construction, CRUD, and lifecycle see [SQL Persistence](SQL-Persistence).

> On this page:
> - [Auto Table Creation](#auto-table-creation)
> - [Foreign Keys & Junction Tables](#foreign-keys--junction-tables)
> - [`SqlTableDef` Capability Interfaces](#sqltabledef-capability-interfaces)
> - [Dialect Notes](#dialect-notes)
>
> Related pages: [SQL Persistence](SQL-Persistence) · [SQL Mappings](SQL-Mappings) · [DDD & Aggregates](DDD-and-Aggregates) · [Transactional Boundaries](Transactional-Boundaries)

---

## Auto Table Creation

On initialization, `SqlRepository` calls `SchemaUtils.create(table)` — the table is created if it does not exist. This is idempotent (no-op if the table already exists). When the entity declares `@ToManyAggregates` collection references, junction tables are created in the same step (FK constraints are deferred — see [Foreign Keys & Junction Tables](#foreign-keys--junction-tables) below).

---

## Foreign Keys & Junction Tables

`@ToOneAggregate` and `@ToManyAggregates` references are persisted at the SQL layer as proper foreign-key constraints, not as encoded TEXT columns. The `onDelete` cascade declared on the annotation is the source of truth — KSP emits the corresponding SQL clause and `SqlRepository` enforces it through the database engine.

Two shapes of reference are supported:

- **Single-entity references** — `aggregate { scalarId }` and `optionalAggregate { scalarId }`. The scalar backing column carries an inline FK constraint (`REFERENCES … ON DELETE …`).
- **Collection references** — `aggregateList`, `aggregateSet`, `mutableAggregateList`, `mutableAggregateSet`. A dedicated **junction table** stores `(parent_id, item_id)` pairs (plus a `position` column for ordered collections), with FK constraints on both sides.

### Cascade-to-FK Mapping

| `CascadeAction` | SQL `ON DELETE` clause | Behaviour |
|---|---|---|
| `CASCADE` | `ON DELETE CASCADE` | Engine deletes referenced/junction rows when the parent row is deleted. |
| `RESTRICT` | `ON DELETE RESTRICT` | Engine rejects parent deletion while referencing rows exist; surfaces as a SQL exception. |
| `DETACH` | `ON DELETE SET NULL` | Engine clears the FK column. **Requires a nullable backing scalar** for single refs — KSP rejects `DETACH` on non-nullable properties at compile time with a clear error. |
| `NONE` | (no FK constraint emitted) | Plain column / junction table without engine-level integrity. App-side cascade still runs via `RegistryBase`. |

Single-entity refs default to `DETACH`; collection refs default to `NONE`. Both defaults are kept for source compatibility with pre-junction releases — pick `CASCADE` or `RESTRICT` deliberately if you want engine-level enforcement.

### Junction Table Layout

![Junction Table Layout](./images/junction-table.svg)

For an entity declaring

```kotlin
@PersistenceMapping(name = "playlists")
data class Playlist(
    override val id: Int,
    var name: String,
    var trackIds: List<Int> = emptyList(),
) : ReactiveEntityBase<Int, Playlist>() {
    @ToManyAggregates(onDelete = CascadeAction.CASCADE)
    @Transient
    val tracks by aggregateList<Int, Track> { trackIds }
    // …
}
```

KSP generates a `Playlist_Tracks_LirpJunctionTableDef` descriptor that materialises as a `playlist_tracks` table:

| Column | Type | Notes |
|---|---|---|
| `parent_id` | (PK type of `Playlist`) | Composite PK component; FK → `playlists(id)` `ON DELETE CASCADE` |
| `item_id` | (PK type of `Track`) | Composite PK component; FK → `tracks(id)` with the descriptor's `itemFkOnDelete` clause (`CASCADE` in this example) |
| `position` | `Int` | Present **only for `aggregateList` / `mutableAggregateList`**. Drives the load-time ordering. Omitted entirely for set-shaped collections. |

The parent-side FK is always `CASCADE` — junction rows are housekeeping. The item-side FK takes the `@ToManyAggregates.onDelete` value.

### Bulk Loading

`SqlRepository.loadFromStore()` issues **one query per junction descriptor in addition to the entity SELECT**, never per-entity:

1. `SELECT * FROM playlists` — load entities into the in-memory map.
2. For each junction descriptor: `SELECT * FROM playlist_tracks ORDER BY parent_id, position` — group by `parent_id` in-process, then call `tableDef.applyJunctionRows(entity, descriptor, ids)` once per parent.

The N+1 path is not exposed; LEFT JOIN against the parent table is also not used (measured as worse than the two-query approach). Junction rows whose `parent_id` is not in the entity result set are skipped silently — once `installJunctionForeignKeys()` has run, the FK's `ON DELETE CASCADE` keeps that case from arising in practice.

For entities without any `@ToManyAggregates` collection refs, `loadFromStore()` issues a single entity SELECT and is unchanged in behaviour.

### Junction-Row Synchronisation on Write

`writePending` keeps junction rows in sync with the entity's collection state:

- **`PendingInsert`** — after the parent INSERT, write one junction row per element of `accessor.idsOf(entity)`. Ordered collections include the positional index.
- **`PendingUpdate`** — wholesale replace: `DELETE FROM playlist_tracks WHERE parent_id = ?` followed by re-inserting the current state. This is the simplest correct strategy for both ordered and unordered collections; it's measured-acceptable up to ~50 items per parent. Diff-and-patch optimisation is deferred.
- **`PendingDelete`** — no explicit junction delete is issued; the parent-side FK's `ON DELETE CASCADE` reaps the rows.

Junction-only mutations (e.g., adding a track to a playlist) flow through the entity's collection delegate. The next flush replaces the parent's junction rows; the parent's `@Version` is **not** bumped by junction-only changes. Optimistic locking on the parent is unaffected by junction churn.

### Deferred FK Installation

Junction tables are created during `SqlRepository.init()` **without** their FK constraints. This avoids a chicken-and-egg problem: the referenced item table is owned by a different `SqlRepository` that may not yet exist when the parent repository's init runs.

Once every repository has been constructed, call `installJunctionForeignKeys()` on each parent-side repository (or once per repository in a startup hook):

```kotlin
val playlistRepo = PlaylistRepository(context)
val trackRepo = TrackRepository(context)

// All repositories now exist; install junction-table FK constraints
playlistRepo.installJunctionForeignKeys()
trackRepo.installJunctionForeignKeys()
```

The method is **idempotent** — calling it more than once is safe; duplicate-constraint errors from the underlying DDL are swallowed at debug log level.

The same `installJunctionForeignKeys()` step is what materialises engine-level enforcement of `CASCADE` / `RESTRICT` / `SET NULL` on collection deletes; before it runs, the junction tables exist but the engine does not enforce the cascade. App-side cascade (in `RegistryBase`) continues to run regardless.

---

## `SqlTableDef` Capability Interfaces

![SQL persistence architecture](./images/sql-architecture.svg)

`SqlTableDef<E>` declares only the mandatory row-mapping contract: `fromRow`, `toParams`,
`applyRow`, and `applyScalarRow`. Optional SQL features are expressed as opt-in capability
interfaces that `SqlRepository` discovers at runtime via `as?` casts:

| Interface | Purpose | `SqlRepository` gate |
|-----------|---------|---------------------|
| `VersionedTableDef<E>` | Optimistic-locking support — exposes `bumpVersion(entity, newVersion)` | versioned UPDATE / DELETE |
| `ForeignKeyAware` | Single-entity FK constraints — exposes `foreignKeys(): List<ForeignKeyDef>` | `installEntityForeignKeys()` |
| `JunctionAware<E>` | Junction-table collection references — exposes `junctionTableDefs`, `junctionAccessors`, and `applyJunctionRows` | `installJunctionForeignKeys()`, flush sync, bulk load |

**KSP-generated `_LirpTableDef` classes implement the correct sub-interfaces automatically** based
on the entity's annotations:

- `@Version` on a property → `VersionedTableDef<E>` is added to the supertype list.
- `@ToOneAggregate` scalar references with a non-`NONE` cascade → `ForeignKeyAware` is added.
- `@ToManyAggregates` collection references (`aggregateList` / `aggregateSet`) → `JunctionAware<E>` is added.

Codegen consumers are unaffected — the generated code already provides all required implementations.

**Hand-written `SqlTableDef` implementers** that need a capability must add the corresponding
interface to their class declaration and implement its members. The compiler enforces completeness:
omitting any required member is a compile error. For example, to add optimistic-locking support to
a hand-written table definition:

```kotlin
object MyEntityTableDef : SqlTableDef<MyEntity>, VersionedTableDef<MyEntity> {
    // ... fromRow / toParams / applyRow / applyScalarRow implementations ...

    override fun bumpVersion(entity: MyEntity, newVersion: Long) {
        entity.withEventsDisabled { entity.version = newVersion }
    }
}
```

For junction-table support, implement `JunctionAware<E>` and provide all three members
(`junctionTableDefs`, `junctionAccessors`, `applyJunctionRows`). The type system guarantees
co-presence — there is no runtime check for mismatched descriptor / accessor sizes.

The mandatory row-mapping methods (`fromRow`, `toParams`, `applyRow`, `applyScalarRow`) are
generated by KSP when `lirp-sql` is on the classpath; `ExposedTableInterpreter` reads the
`LirpTableDef` descriptor and builds a live Exposed `Table` with all columns and primary key
configured, providing the column-by-name lookups those methods use.

---

## Dialect Notes

| Dialect | Notes |
|---|---|
| PostgreSQL | All four cascade modes work as documented. Junction-table FKs install via `ALTER TABLE … ADD CONSTRAINT`. |
| MySQL 8 | Same. Inline `column REFERENCES …` short syntax in `CREATE TABLE` is silently ignored by MySQL — LIRP uses explicit `CONSTRAINT FOREIGN KEY` clauses. |
| MariaDB 11 | Same as MySQL 8. |
| SQLite | FK enforcement requires `PRAGMA foreign_keys = ON` per connection; the SQLite dialect adapter sets this automatically. SQLite does not support `ALTER TABLE ADD CONSTRAINT`, so junction-table FKs are emitted inline at `CREATE TABLE` time and `installJunctionForeignKeys()` is a no-op for SQLite repositories (the constraints are already in place). |

> **SQLite foreign-key enforcement is per-connection.**
>
> LIRP enables FK enforcement on the HikariCP connection pool it manages by setting
> `connectionInitSql = "PRAGMA foreign_keys = ON"` (see `SqliteRepository`). This guarantees
> that every connection vended by LIRP's pool enforces FK constraints.
>
> SQLite applies the PRAGMA **per connection**, so any connection opened **outside** LIRP's
> pool will NOT enforce FKs unless the consumer issues `PRAGMA foreign_keys = ON` on it
> themselves. This affects:
>
> - direct `DriverManager.getConnection(...)` calls against the same database file;
> - external CLI tools (`sqlite3`, database explorers, migration scripts);
> - other application code that opens its own SQLite connection alongside LIRP.
>
> LIRP's cascade semantics (`CascadeAction.CASCADE`, `RESTRICT`, `DETACH`) depend on the
> LIRP-owned connection path. If you mix LIRP with a parallel non-LIRP SQLite consumer,
> ensure that consumer also enables `PRAGMA foreign_keys = ON` to keep behaviour consistent.

See [Desktop & Embedded Setup](Desktop-Embedded-Setup) for the full SQLite configuration walkthrough.

---

**Previous: [SQL Mappings](SQL-Mappings) | Next: [JSON Persistence](JSON-Persistence)**

See also: [SQL Persistence](SQL-Persistence) · [DDD & Aggregates](DDD-and-Aggregates) · [Transactional Boundaries](Transactional-Boundaries)
