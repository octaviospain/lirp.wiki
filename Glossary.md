# Glossary

Canonical definitions for the domain terms used across the LIRP wiki. Each entry links to the page where the concept is detailed.

---

### Aggregate / Aggregate root
A DDD cluster of entities treated as a single consistency boundary, accessed through a root entity. In LIRP the root holds references to its members and owns their cascade and bubble-up behaviour. See [DDD & Aggregates](DDD-and-Aggregates).

### `@ToOneAggregate`
Annotation placed on a scalar foreign-key property to declare a single-entity (to-one) reference. KSP generates a `ReactiveEntityReference` accessor and, at the SQL layer, an inline foreign-key constraint. See [DDD & Aggregates](DDD-and-Aggregates) and [SQL Schema & Relationships](SQL-Schema-and-Relationships).

### `@ToManyAggregates`
Annotation placed on a collection delegate (`aggregateList`, `aggregateSet`, and their `mutable*` / `fx*` variants) to declare a to-many reference. Materialises as a junction table at the SQL layer. Applying it to a non-collection reference is a compile error directing you to `@ToOneAggregate`. See [DDD & Aggregates](DDD-and-Aggregates).

### Cascade mode (`CascadeAction`)
The delete-propagation policy on an aggregate reference: `CASCADE` (delete referenced rows), `RESTRICT` (reject deletion while references exist), `DETACH` (clear the reference / SET NULL), `NONE` (no engine-level constraint). See [DDD & Aggregates](DDD-and-Aggregates) and [SQL Schema & Relationships](SQL-Schema-and-Relationships).

### Bubble-up
Propagation of a child entity's mutation events to the parent aggregate's subscribers, enabled with `bubbleUp = true` on an aggregate annotation. See [DDD & Aggregates](DDD-and-Aggregates).

### Reactive property
A delegated property declared as `var x by reactiveProperty(initial)` that emits a `MutationEvent` to the entity's subscribers on assignment, with no overhead until first observed. See [Core Concepts](Core-Concepts).

### Reactive entity
A domain object extending `ReactiveEntityBase<K, R : ReactiveEntity<K, R>>` whose properties are reactive and whose lifecycle integrates with repositories. `R` is the recursive self-type (the entity refers to its own concrete type). See [Core Concepts](Core-Concepts).

### `MutationEvent`
The entity-level event emitted when a reactive property changes (`PropertyChanged`) or a child mutation bubbles up (`AggregateMutationEvent`). Delivered to entity-level subscribers. See [Core Concepts](Core-Concepts).

### `StandardCrudEvent`
The repository-level event emitted on Create, Update, Delete, SoftDelete, Restore, and Conflict. Delivered to repository-level subscribers. See [Core Concepts](Core-Concepts) and [Transactional Boundaries](Transactional-Boundaries).

### Repository
The persistence-facing collection that holds entities in memory and synchronises them to a backend. Concrete forms: `VolatileRepository` (in-memory only), `JsonFileRepository`, `SqlRepository`. See [Persistence](Persistence).

### Registry
The internal entity store and reference-binding machinery (`RegistryBase`) shared by all repositories — backs reads with a `ConcurrentHashMap` and wires aggregate references to their target registries. See [Persistence](Persistence).

### `LirpContext`
The runtime scope that resolves aggregate references to the repositories that own their target entities. Provides test isolation between independent contexts. See [Core Concepts](Core-Concepts).

### Debounce / write pipeline
The background coroutine that batches persistence writes, flushing after an idle window (default 100 ms; `JsonFileRepository` overrides it to 300 ms) or a maximum interval (max 1 s). Reads never wait on it; an uncommitted mutation can be lost on a crash before flush. See [Persistence](Persistence).

### Optimistic locking
Concurrency control via a `@Version` property: UPDATE/DELETE are version-guarded, and a stale write surfaces as a `Conflict` event carrying the canonical state instead of overwriting. See [Transactional Boundaries](Transactional-Boundaries).

### `Conflict` event
A `StandardCrudEvent.Conflict` emitted when an optimistic-locking version check fails, carrying the current persisted state so the caller can reconcile. See [Transactional Boundaries](Transactional-Boundaries).

### Projection map
A read-only `Map<PK, List<E>>` derived view that groups a source collection by a secondary key. Holds no IDs and requires no aggregate annotation. Variants: `projection` / `registryProjection` (core) and `fxProjection` / `registryFxProjection` (JavaFX). See [Projection Maps](Projection-Maps).

### Soft delete
A reversible delete that marks an entity deleted rather than removing it, emitting `SoftDelete` / `Restore` events and remaining filterable through cross-aggregate `via()` queries. See [Soft Delete](Soft-Delete).

### Junction table
The SQL table that stores `(parent_id, item_id)` pairs (plus `position` for ordered collections) materialising a `@ToManyAggregates` reference, with foreign keys on both sides. See [SQL Schema & Relationships](SQL-Schema-and-Relationships).

### KSP (Kotlin Symbol Processing)
The compile-time processor that reads LIRP annotations and generates per-entity table definitions, reference accessors, and repository registration — the convention-over-configuration codegen layer. See [Consuming LIRP](Consuming-LIRP).

---

See also: [Home](Home) · [Core Concepts](Core-Concepts) · [DDD & Aggregates](DDD-and-Aggregates) · [Persistence](Persistence)
