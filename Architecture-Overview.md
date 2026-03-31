# Architecture Overview

This page provides visual maps of the key structural relationships in lirp. Diagrams are rendered from [D2 sources](https://github.com/Transgressoft/lirp/tree/master/d2) and published as SVGs.

---

## Entity Class Hierarchy

lirp's entity model is a three-level interface chain, with `ReactiveEntityBase` as the concrete implementation base:

![Entity Class Hierarchy](./images/entity-hierarchy.svg)

- **`LirpEntity`** — marker interface with no members. Tags a class as a lirp entity.
- **`IdentifiableEntity`** — adds `id` (typed key) and `uniqueId` (string identifier unique across repositories). Also extends `Cloneable`.
- **`ReactiveEntity`** — adds pub-sub lifecycle: `subscribe`, `emitAsync`, `changes` Flow, `isClosed`, `close()`. Also implements `Flow.Publisher`. Publishers are lazily initialized — zero overhead for unobserved entities.
- **`ReactiveEntityBase`** — the abstract base class you extend. `mutateAndPublish` is the one-liner that property setters call to notify subscribers and capture before/after snapshots.

---

## Event Flow

When a property changes on a reactive entity, the mutation travels from the setter through the publisher to all registered subscribers:

![Event Flow](./images/event-flow.svg)

`FlowEventPublisher` uses Kotlin `SharedFlow` under the hood. Emission is fire-and-forget (`emitAsync`) and runs on the configured coroutine scope. Subscribers receive events asynchronously on their own coroutines — a slow or throwing subscriber does not block other subscribers.

---

## Module Dependency

lirp is split into two Gradle modules with a strict API/implementation boundary:

![Module Dependency](./images/module-dependency.svg)

- **`lirp-api`** — pure interfaces, no dependencies beyond Kotlin stdlib and coroutines. Consumers who only need the API contracts depend on this module.
- **`lirp-core`** — concrete implementations. Depends on `lirp-api`, `kotlinx-serialization`, and `kotlin-logging`. Application code that needs repositories and entities depends on this module.

---

## Repository Lifecycle

Every repository follows the same lifecycle from construction to close:

![Repository Lifecycle](./images/repository-lifecycle.svg)

For `VolatileRepository`, the JSON persist step is absent — mutations emit events only. For `JsonFileRepository`, the persist step is a debounced write: multiple mutations within the debounce window coalesce into one file write. On `close()`, the repository deregisters from its `LirpContext` so the entity type slot becomes available for a new instance.

---

## Aggregate Reference Resolution

When an entity declares a `@Aggregate` field, `AggregateRefDelegate` resolves the reference by querying the appropriate registry from `LirpContext`:

![Aggregate Reference Resolution](./images/aggregate-resolution.svg)

Resolution is always live — there is no cache. If the referenced entity is removed from its repository between two `resolve()` calls, the second call returns `Optional.empty()`. This prevents stale references at the cost of one map lookup per resolution.

When an entity with bubble-up configured is added to a repository, `AggregateRefDelegate` wires a subscription on the referenced entity. Mutations on the referenced entity propagate as `AggregateMutationEvent` to the owning entity's subscribers. Bubble-up is single-level: an `AggregateMutationEvent` does not forward transitively to further ancestors.

---

**Previous: [Java Interop](Java-Interop)**
