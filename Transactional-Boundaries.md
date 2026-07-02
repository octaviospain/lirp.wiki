# Transactional Boundaries

This page explains what LIRP guarantees and does not guarantee for transactional consistency,
how to group mutations into an explicit atomic boundary with the `transaction { }` block,
how to use optimistic locking via `@Version`, and how to coordinate mutations across multiple
aggregates using the saga/compensation pattern built on top of `CrudEvent` subscribers.

---

## The `transaction { }` Block

By default LIRP persists through a debounced, asynchronous write pipeline — mutations are
collapsed and flushed in the background (see [What LIRP Guarantees](#what-lirp-guarantees)).
When you need an **explicit atomic boundary** — a group of mutations that commit together or
not at all, with both the database **and** in-memory entity state rolled back on failure —
wrap them in a `transaction { }` block.

```kotlin
suspend fun <K : Comparable<K>, R : ReactiveEntity<K, R>> transaction(
    repo: PersistentRepositoryBase<K, R>,
    onError: (TransactionErrorContext<K, R>.() -> Unit)? = null,
    block: suspend (PersistentRepositoryBase<K, R>) -> Unit
)
```

All mutations to entities belonging to `repo` that happen inside `block` are captured and
committed as a single transaction at block close. On success, the buffered mutation events are
released (collapsed) to subscribers. On failure, in-memory state is restored to the values
captured before the block ran, and the buffered events are discarded silently.

```kotlin
import net.transgressoft.lirp.persistence.transaction

transaction(orderRepo) { repo ->
    val order = repo.findById(42).get()
    order.status = "SHIPPED"
    order.total = BigDecimal("99.00")
}
// Committed atomically. One collapsed UPDATE event per changed property is released
// to subscribers only after the commit succeeds.
```

`transaction` is a `suspend` function — call it from a coroutine. It works identically across
`VolatileRepository`, `JsonFileRepository`, and `SqlRepository`; only the commit mechanism differs
(see [Store Support](#store-support) below).

### Commit Sequence

1. The repository's debounce timer is cancelled.
2. The flush lock is acquired and held for the entire pre-flush + block + commit window.
3. Any already-pending ops are drained to the store (pre-flush), so the block starts from a
   consistent baseline. A failure here aborts before the block runs.
4. Snapshots are captured and event buffering is installed on every currently loaded entity.
5. `block` executes; property-change events are buffered instead of published.
6. **On success** the store commits the buffer atomically, then the collapsed deferred events are
   released to subscribers.
7. **On failure** in-memory state is reverted from the snapshots *before* the caller observes the
   error, and the buffered events are discarded.

### Error Handling: `onError` vs. Typed Exception

- When `onError` is **provided**, it runs after rollback with the failure details and **no
  exception propagates**.
- When **omitted**, a `LirpTransactionException` — or a `TransactionConflictException` for
  `@Version` conflicts — is thrown after in-memory rollback completes.

```kotlin
transaction(orderRepo, onError = {
    // 'this' is TransactionErrorContext<Int, Order>
    if (conflicts.isNotEmpty()) {
        val info = conflicts.single()
        log.warn { "conflict: attempted=${info.entity}, canonical=${info.canonical}, dbVersion=${info.version}" }
    } else {
        log.error(throwable) { "transaction rolled back" }
    }
}) { repo ->
    repo.findById(42).get().status = "SHIPPED"
}
```

`TransactionErrorContext<K, R>` carries:

| Member | Meaning |
|--------|---------|
| `throwable: Throwable` | The failure that triggered the rollback. |
| `conflicts: List<ConflictInfo<K, R>>` | The `@Version` conflicts; empty for any non-conflict failure. |

`ConflictInfo<K, R>` carries:

| Member | Meaning |
|--------|---------|
| `entity: R` | The value attempted **inside** the block (pre-rollback), not the restored pre-block value. |
| `canonical: R?` | The database's canonical state; `null` if the row was concurrently deleted. |
| `version: Long?` | The canonical version, or a sentinel (`-1`/`null`) when the row was concurrently deleted. |

### `@Version` Conflicts Inside a Transaction

Unlike the debounce flush (which auto-reloads and emits `StandardCrudEvent.Conflict`), a versioned
UPDATE/DELETE that affects zero rows inside a `transaction { }` rolls the whole block back: the
in-memory entity is restored to its pre-block value and a `TransactionConflictException` carrying
`ConflictInfo` is thrown (or delivered to `onError`). `ConflictInfo.entity` holds what you tried
to write; `ConflictInfo.canonical` holds what is actually on disk — so you can retry against the
fresh state.

### Nesting

- A nested `transaction` on the **same** repository flattens into the outer transaction — the
  outer block owns commit and rollback; the inner block runs directly in the existing buffer.
- A nested `transaction` on a **different** repository throws `LirpTransactionException`
  immediately. Only single-participant transactions are supported (plus the same-DataSource
  cascade described below).

### Cross-Aggregate Cascade (Same DataSource)

When entities in the transaction cascade to child `SqlRepository` instances that share the
**same `DataSource`**, the child operations join the parent's single JDBC transaction
automatically — giving you true cross-aggregate atomicity (parent rollback leaves no orphan child
rows). A cascade to a different store type (`JsonFileRepository`, `VolatileRepository`) or to a
`SqlRepository` backed by a *different* `DataSource` cannot be made atomic and fails fast with a
`LirpTransactionException` **before any commit is attempted**.

### Store Support

| Store | Commit mechanism |
|-------|------------------|
| `VolatileRepository` | In-memory commit (no persistence); full event-collapse and in-memory rollback semantics still apply. |
| `JsonFileRepository` | Durable atomic commit: serialize to a sibling `.tmp` file, then `Files.move(ATOMIC_MOVE, REPLACE_EXISTING)`. A crash or I/O error leaves the original file intact. |
| `SqlRepository` | A single Exposed `transaction(db) { }` over the captured buffer — one JDBC connection commit. |

### Block Contract

Keep the block short-lived. The flush lock is held for its entire duration, stalling the debounce
flush pipeline for that repository. Long-running or blocking operations inside the block risk
pipeline starvation.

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

### No Arbitrary Multi-Aggregate Transactions

The [`transaction { }` block](#the-transaction---block) gives you an atomic boundary over a
**single repository**, and it will atomically cascade into child `SqlRepository` instances that
share the **same `DataSource`**. What it does **not** provide is a general transaction that spans
two unrelated repositories, repositories backed by **different** `DataSource`s, or a mix of store
types (SQL + JSON). There is no `beginTransaction()` on a `LirpContext` that enrolls arbitrary
repositories. Attempting to cascade across a heterogeneous or different-DataSource boundary fails
fast rather than committing partially.

For those cross-boundary cases — "Order saved in store A AND Customer.orderCount bumped in store
B" — use the saga pattern: subscribe to one repository's `CrudEvent` stream and drive a mutation
on the other. If the second mutation fails (most commonly a `Conflict`), perform compensation on
the first. See [Cross-Aggregate Coordination (Sagas)](#cross-aggregate-coordination-sagas) below.

### No Distributed Saga Orchestration

LIRP does not ship with a saga DSL, state machine runner, workflow engine, or event-sourcing
scaffold. The design stance is that consumers know their domain best; LIRP provides the
building blocks (`CrudEvent` stream, `Conflict` event, `MutationEvent` on entities) and the
composition is yours.

### Durable Event Delivery

LIRP ships a transactional outbox in the `lirp-kafka` module (`KafkaOutboxSqlRepository`) for
durable, at-least-once delivery of domain events to Kafka. Entity mutations are co-inserted into
the `lirp_kafka_outbox` table in the same JDBC commit that persists the entity row, and a
background relay publishes them to Kafka with mark-sent-after-ACK semantics. See
[Kafka Integration](Kafka-Integration) for architecture, setup, and delivery semantics.

The in-process `CrudEvent` `SharedFlow` is a separate mechanism — it emits immediately in memory
and is useful for near-real-time in-process consumers (UI reactivity, projections). It does not
survive process restart or a crash between repository flush and subscriber delivery. For
downstream systems that require a durable event log (search indexers, reporting ETLs, other
services), use the `lirp-kafka` transactional outbox rather than the in-process stream.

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

![Cross-aggregate saga with compensation](./images/saga-compensation.svg)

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
- **No durable replay via the in-process stream.** The in-process `CrudEvent` stream is lost on
  crash or restart. For durable replay, use LIRP's built-in transactional outbox:
  `lirp-kafka` / `KafkaOutboxSqlRepository` writes events atomically with entity rows and
  delivers them to Kafka with at-least-once semantics. See [Kafka Integration](Kafka-Integration).

---

## See Also

- [SQL Persistence — Optimistic Locking](SQL-Persistence#optimistic-locking) — detailed SQL-level semantics
- [DDD & Aggregates](DDD-and-Aggregates) — aggregate design and reference types
- [Core Concepts](Core-Concepts) — event system, reactive properties, repository contract
