# Architecture Overview

This page provides visual maps of the key structural relationships in lirp. All diagrams are rendered natively by GitHub.

---

## Entity Class Hierarchy

lirp's entity model is a three-level interface chain, with `ReactiveEntityBase` as the concrete implementation base:

```mermaid
classDiagram
    LirpEntity <|-- IdentifiableEntity
    IdentifiableEntity <|-- ReactiveEntity
    ReactiveEntity <|.. ReactiveEntityBase

    class LirpEntity {
        <<interface>>
    }

    class IdentifiableEntity {
        <<interface>>
        +id: K
        +uniqueId: String
    }

    class ReactiveEntity {
        <<interface>>
        +changes: SharedFlow
        +lastDateModified: LocalDateTime
        +isClosed: Boolean
        +subscribe(action) LirpEventSubscription
        +emitAsync(event)
        +clone() ReactiveEntity
        +close()
    }

    class ReactiveEntityBase {
        <<abstract>>
        #mutateAndPublish(newVal, oldVal, setter)
    }
```

- **`LirpEntity`** — marker interface with no members. Tags a class as a lirp entity.
- **`IdentifiableEntity`** — adds `id` (typed key) and `uniqueId` (string identifier unique across repositories). Also extends `Cloneable`.
- **`ReactiveEntity`** — adds pub-sub lifecycle: `subscribe`, `emitAsync`, `changes` Flow, `isClosed`, `close()`. Also implements `Flow.Publisher`. Publishers are lazily initialized — zero overhead for unobserved entities.
- **`ReactiveEntityBase`** — the abstract base class you extend. `mutateAndPublish` is the one-liner that property setters call to notify subscribers and capture before/after snapshots.

---

## Event Flow

When a property changes on a reactive entity, the mutation travels from the setter through the publisher to all registered subscribers:

```mermaid
sequenceDiagram
    participant E as Product Entity
    participant P as FlowEventPublisher
    participant S as Subscriber

    E->>E: product.price = 29.99
    E->>E: mutateAndPublish(newVal, oldVal, setter)
    Note over E: captures clone() as oldEntity<br/>applies setter<br/>creates MutationEvent
    E->>P: emitAsync(MutationEvent)
    P->>S: event delivered via SharedFlow
    S->>S: action(event)
    Note over S: event.oldEntity.price == 0.0<br/>event.newEntity.price == 29.99
```

`FlowEventPublisher` uses Kotlin `SharedFlow` under the hood. Emission is fire-and-forget (`emitAsync`) and runs on the configured coroutine scope. Subscribers receive events asynchronously on their own coroutines — a slow or throwing subscriber does not block other subscribers.

---

## Module Dependency

lirp is split into two Gradle modules with a strict API/implementation boundary:

```mermaid
flowchart LR
    subgraph lirp-api ["lirp-api (contracts)"]
        LirpEntity
        IdentifiableEntity
        ReactiveEntity
        Repository
        Registry
        CrudEvent
        MutationEvent
        AggregateMutationEvent
    end

    subgraph lirp-core ["lirp-core (implementations)"]
        ReactiveEntityBase
        VolatileRepository
        JsonFileRepository
        FlexibleJsonFileRepository
        FlowEventPublisher
        AggregateRefDelegate
        LirpContext
    end

    lirp-core --> lirp-api
```

- **`lirp-api`** — pure interfaces, no dependencies beyond Kotlin stdlib and coroutines. Consumers who only need the API contracts depend on this module.
- **`lirp-core`** — concrete implementations. Depends on `lirp-api`, `kotlinx-serialization`, and `kotlin-logging`. Application code that needs repositories and entities depends on this module.

---

## Repository Lifecycle

Every repository follows the same lifecycle from construction to close:

```mermaid
flowchart TD
    C[Constructor] --> R[Register in LirpContext]
    R --> A[add / create entities]
    A --> M[mutateAndPublish on entity]
    M --> P[Persist to JSON / emit CrudEvent]
    P --> M
    A --> RM[remove / removeAll / clear]
    RM --> E[Emit DELETE CrudEvent]
    E --> CL[close]
    CL --> D[Deregister from LirpContext]
    CL --> F[Flush pending JSON write]
```

For `VolatileRepository`, the JSON persist step is absent — mutations emit events only. For `JsonFileRepository`, the persist step is a debounced write: multiple mutations within the debounce window coalesce into one file write. On `close()`, the repository deregisters from its `LirpContext` so the entity type slot becomes available for a new instance.

---

## Aggregate Reference Resolution

When an entity declares a `@ReactiveEntityRef` field, `AggregateRefDelegate` resolves the reference by querying the appropriate registry from `LirpContext`:

```mermaid
sequenceDiagram
    participant P as OrderItem
    participant D as AggregateRefDelegate
    participant Ctx as LirpContext
    participant R as ProductRepository

    P->>D: item.product.resolve()
    D->>Ctx: registryFor(Product::class)
    Ctx->>D: ProductRepository
    D->>R: findById(productId)
    R->>D: Optional<Product>
    D->>P: Optional<Product>
```

Resolution is always live — there is no cache. If the referenced entity is removed from its repository between two `resolve()` calls, the second call returns `Optional.empty()`. This prevents stale references at the cost of one map lookup per resolution.

When an entity with bubble-up configured is added to a repository, `AggregateRefDelegate` wires a subscription on the referenced entity. Mutations on the referenced entity propagate as `AggregateMutationEvent` to the owning entity's subscribers. Bubble-up is single-level: an `AggregateMutationEvent` does not forward transitively to further ancestors.

---

**Previous: [Java Interop](Java-Interop)**
