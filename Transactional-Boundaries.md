# Transactional Boundaries

This page explains what LIRP guarantees and does not guarantee for transactional consistency,
how to use optimistic locking via `@Version`, and how to coordinate mutations across multiple
aggregates using the saga/compensation pattern built on top of `CrudEvent` subscribers.

---

## What LIRP Guarantees

### 1. Single-Aggregate Atomicity

Every `SqlRepository` commits all collapsed pending operations for a single debounce flush in
one Exposed `transaction(db) { ... }`. Inserts, updates, deletes, and clears for the same
repository land together or not at all.

This gives each aggregate strong local consistency: you cannot observe a repository in a
partially-persisted state (assuming your database dialect honors transaction isolation, which
PostgreSQL, MySQL 8.0, and MariaDB 11 all do for single-table writes).

### 2. Event-Before-Persistence

`CrudEvent`s fire at the consumer call site — the moment you call `repo.add(entity)` or mutate
a `@reactiveProperty`, subscribers see the corresponding `Create`/`Update`/`Delete` event. SQL
persistence happens later, after the debounce window.

This is what LIRP calls **optimistic reads**: your UI reacts immediately to mutations without
waiting for disk. The tradeoff is that a failed persist (e.g., an optimistic lock conflict) is
reported via a subsequent `StandardCrudEvent.Conflict` event, not a synchronous exception. See
the next section for how to handle it.

### 3. Optimistic `@Version` Reads

Annotate a `Long` reactive property with `@Version` to opt into optimistic locking for that
entity. The library:

- Captures the entity's current version at mutation time.
- Emits `UPDATE ... WHERE id = ? AND version = ?` — zero rows affected means a concurrent writer
  got there first.
- Auto-reloads the canonical row from the database, swaps it into the in-memory entity via
  `withEventsDisabled`, and emits `StandardCrudEvent.Conflict` carrying the local and canonical
  states plus the expected/actual versions.
- Auto-bumps the version counter after every successful UPDATE — consumers never touch it.

The entire local mutation window between load and flush is treated atomically: a concurrent
writer who committed ANY change since load time will cause the entire window's UPDATE to fail,
exactly as if the mutations had been a single transaction.

---

## What LIRP Does Not Guarantee

### No Multi-Aggregate Transactions

Each `SqlRepository` transacts only over its own table. There is no `beginTransaction()` on a
`LirpContext` that spans two repositories. If your business rule requires "Order saved AND
Customer.orderCount bumped in one atomic step", LIRP does not provide that atomic step.

Instead, use the saga pattern: subscribe to one repository's `CrudEvent` stream and drive a
mutation on the other. If the second mutation fails (most commonly a `Conflict`), perform
compensation on the first. See [Cross-Aggregate Coordination (Sagas)](#cross-aggregate-coordination-sagas) below.

### No Distributed Saga Orchestration

LIRP does not ship with a saga DSL, state machine runner, workflow engine, or event-sourcing
scaffold. The design stance is that consumers know their domain best; LIRP provides the
building blocks (`CrudEvent` stream, `Conflict` event, `MutationEvent` on entities) and the
composition is yours.

### No Outbox Pattern

`CrudEvent`s are in-memory `SharedFlow` emissions — they do not survive process restart or crash
between repository flush and subscriber delivery. If your downstream system (search indexer,
reporting ETL, another service) requires a durable event log, subscribe to the repository
`CrudEvent` stream and write to your own outbox table in the same transaction as your local
work. The in-process event stream is a convenience for near-real-time consumers, not a system of
record.

### No Pessimistic Locking

LIRP does not issue `SELECT ... FOR UPDATE` or equivalent. Optimistic concurrency is the only
model. If two writers race, the loser observes a `Conflict` event and can retry with the fresh
state — no waiting, no held locks.

### No Configurable Conflict Policy

In v1, auto-reload is the only policy. Consumers cannot choose "leave stale", "evict", or "retry
N times" at the repository level. Per-subscriber logic can of course implement any of these on
top of the `Conflict` event.

---

## Optimistic Locking with @Version

### Declaring the Version Property

```kotlin
import net.transgressoft.lirp.entity.ReactiveEntityBase
import net.transgressoft.lirp.persistence.Version

class Order(override val id: Int, val customerId: Int) : ReactiveEntityBase<Int, Order>() {
    var status: String by reactiveProperty("PENDING")
    var total: java.math.BigDecimal by reactiveProperty(java.math.BigDecimal.ZERO)

    @Version
    var version: Long by reactiveProperty(0L)   // declared, never touched directly

    override val uniqueId: String get() = "order-$id"
    override fun clone() = Order(id, customerId).also {
        it.withEventsDisabled {
            it.status = status
            it.total = total
            it.version = version
        }
    }
}
```

**KSP enforces at compile time:**
- Exactly one `@Version` property per entity class.
- Non-nullable `kotlin.Long`.
- Declared with `var` (not `val`).
- Uses the `reactiveProperty` delegate.

Invalid declarations produce build errors with actionable messages.

**DDL impact:** adding `@Version` to an existing entity requires a schema migration — LIRP's
`SchemaUtils.create(table)` is `CREATE TABLE IF NOT EXISTS` and does not add columns to tables
that already exist. Use Flyway, Liquibase, or a one-off `ALTER TABLE ADD COLUMN version BIGINT NOT NULL DEFAULT 0`
before deploying the versioned code.

### Subscribing to Conflict Events

```kotlin
import net.transgressoft.lirp.event.StandardCrudEvent
import net.transgressoft.lirp.event.CrudEvent

val repo = SqlRepository(dataSource, Order_LirpTableDef)

repo.subscribeAsync { event ->
    when (event) {
        is StandardCrudEvent.Conflict<Int, Order> -> {
            val local = event.oldEntities.values.single()    // state we tried to persist
            val canonical = event.entities.values.single()   // state on disk (already swapped in-memory)
            println("Conflict on Order ${canonical.id}: expected v${event.expectedVersion}, found v${event.actualVersion}")
            // At this point, canonical state is already in the in-memory repo. Your
            // reactive UI has already observed the swap via the entity's MutationEvent.
        }
        // other CrudEvent branches as usual
        else -> {}
    }
}
```

**The `Conflict` event is the sole consumer-facing channel** for optimistic lock failures.
`OptimisticLockException` is caught internally by `PersistentRepositoryBase.flush()`; consumers
do not need to (and cannot) catch it at the mutation call site. This is intentional: LIRP's
optimistic-read / async-write model does not fit synchronous `try/catch` semantics.

### The Auto-Reload Recovery Flow

When a versioned UPDATE or DELETE affects zero rows:

1. The failing `PendingOp` is dropped (NOT re-enqueued — retrying with the same stale version
   would loop forever).
2. `SqlRepository` re-SELECTs the canonical row from the database in a fresh transaction.
3. The canonical state is applied to the in-memory entity instance via the KSP-generated
   `applyRow(entity, row, table)` method, wrapped in `entity.withEventsDisabled { ... }` so no
   new `PendingUpdate` is enqueued.
4. A `MutationEvent` is emitted after the swap (reactive subscribers of the entity observe the
   canonical state).
5. A `StandardCrudEvent.Conflict` event is emitted on the repository's `CrudEvent` stream,
   carrying both the attempted and canonical states.

**DELETE-conflict recovery:** if your `remove(entity)` call lost to a concurrent UPDATE, the
canonical row is re-fetched and re-inserted into in-memory state. The `Conflict` event is
emitted (not a `CrudEvent.Create`) — your delete intent was defeated, and that is what you
subscribed for.

**Row-deleted-by-third-writer edge case:** if the canonical SELECT returns no row (a third
writer deleted it between your UPDATE failure and our recovery SELECT), `Conflict` is still
emitted, with `actualVersion = -1L` as a sentinel. The in-memory entity is removed.

---

## Cross-Aggregate Coordination (Sagas)

LIRP does not orchestrate multi-aggregate transactions for you, but the `CrudEvent` stream on
every repository makes it straightforward to compose sagas with compensation.

### Pattern: Subscribe and Compensate

The following example coordinates two aggregates: `Order` and `Customer`. Creating an Order
should bump the Customer's `orderCount`. If the bump fails (Customer was concurrently modified),
we compensate by removing the Order.

```kotlin
class Customer(override val id: Int, val name: String) : ReactiveEntityBase<Int, Customer>() {
    var orderCount: Int by reactiveProperty(0)
    @Version var version: Long by reactiveProperty(0L)

    override val uniqueId: String get() = "customer-$id"
    override fun clone() = Customer(id, name).also {
        it.withEventsDisabled { it.orderCount = orderCount; it.version = version }
    }
}

fun wireOrderCustomerSaga(orderRepo: SqlRepository<Int, Order>, customerRepo: SqlRepository<Int, Customer>) {
    // Forward: when an Order is created, bump the associated Customer's orderCount.
    // subscribeAsync delivers on a coroutine so cross-aggregate mutations do not block the writer.
    orderRepo.subscribeAsync { event ->
        if (event is StandardCrudEvent.Create<Int, Order>) {
            val order = event.entities.values.single()
            val customer = customerRepo.findById(order.customerId).orElse(null) ?: return@subscribeAsync
            customer.orderCount += 1   // optimistic mutation; may Conflict later
        }
    }

    // Compensation: if the Customer bump hit a Conflict (concurrent writer got there first),
    // roll back the Order creation on our side.
    customerRepo.subscribeAsync { event ->
        if (event is StandardCrudEvent.Conflict<Int, Customer>) {
            val customer = event.entities.values.single()
            orderRepo.search { true }
                .filter { it.customerId == customer.id && it.version == 0L }
                .forEach { orderRepo.remove(it) }
        }
    }
}
```

### Correctness Considerations

- **Brief inconsistency window.** Between the Order's `CrudEvent.Create` and the Customer's
  confirmed update, the two aggregates are out of sync. LIRP is eventually consistent by design;
  consumers that cannot tolerate this window need a different tool.
- **Conflict idempotency.** The compensation subscriber must be idempotent. A user interacting
  with a UI might retry the Order creation, generating a second Order before the first
  Conflict's compensation runs.
- **Saga state marker.** The example uses `order.version == 0L` as a rough "freshly created"
  marker. For production sagas, a dedicated state field (`saga_status: PENDING | COMMITTED | COMPENSATED`)
  is more robust.
- **No durable replay.** The in-process `CrudEvent` stream is lost on crash. For durability,
  subscribe and log to your own outbox table — LIRP does not embed one (see Non-Guarantees).

---

## See Also

- [SQL Persistence — Optimistic Locking](SQL-Persistence#optimistic-locking) — detailed SQL-level semantics
- [DDD & Aggregates](DDD-and-Aggregates) — aggregate design and reference types
- [Core Concepts](Core-Concepts) — event system, reactive properties, repository contract
