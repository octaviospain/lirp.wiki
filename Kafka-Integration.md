# Kafka Integration

`lirp-kafka` publishes domain mutations to Kafka via the transactional-outbox pattern with zero
per-event wiring — you extend one class and start the relay. LIRP owns publishing; consuming the
published events is an application concern.

> **Availability:** the `lirp-kafka` module ships with LIRP **3.2.0**.

> On this page:
> - [Architecture](#architecture)
> - [Setup](#setup)
> - [Relay Configuration](#relay-configuration)
> - [Serialization & Topic SPIs](#serialization--topic-spis)
> - [Delivery Semantics](#delivery-semantics)
> - [Inbound Consumption (Application-Side DIY Pattern)](#inbound-consumption-application-side-diy-pattern)
> - [See Also](#see-also)
>
> Related pages: [SQL Persistence](SQL-Persistence) · [Transactional Boundaries](Transactional-Boundaries) · [Core Concepts](Core-Concepts)

---

## Architecture

The publishing pipeline has four stages:

```
mutation → transactional outbox → relay → Kafka → consumer
```

![Kafka transactional-outbox relay sequence](images/kafka-outbox-relay.svg)

**Mutation:** a domain entity property change or a `transaction { }` block calls into the
repository's write path. `KafkaOutboxSqlRepository` intercepts that write and co-inserts one row
into the `lirp_kafka_outbox` table inside the **same JDBC commit** that persists the entity rows.
The insert happens on two paths:

- **Explicit `transaction { }` path** (`onAfterEntityWritesInTransaction`) — captures all
  mutation events buffered during the block (property-changed, batch-changed, plus CRUD codes).
  This is the lower-latency path: the outbox row is visible as soon as the transaction commits,
  with no debounce delay.
- **Debounced write-pending path** (`onAfterEntityWritesInWritePending`) — captures CRUD codes
  only (no deferred mutation events are available outside a `transaction { }` block). Fires when
  the sliding-window debounce flushes pending ops to the database.

A rolled-back transaction leaves no outbox rows — atomicity is guaranteed at the JDBC level.
Only SQL-backed repositories participate in the transactional outbox. `JsonFileRepository` and
`VolatileRepository` cannot guarantee atomic outbox writes and are explicitly unsupported.

**Relay:** a background coroutine (`OutboxRelay`) polls `lirp_kafka_outbox` for unsent rows,
publishes each one via `KafkaEventPublisher`, and marks it as sent only after the broker
acknowledges. This mark-sent-after-ACK step is what provides the at-least-once guarantee.

**Kafka:** the relay routes each row to a topic (resolved via `TopicResolver`), keyed by
aggregate id for per-aggregate ordering.

**Consumer:** any Kafka consumer — LIRP ships no consumer abstraction; see
[Inbound Consumption](#inbound-consumption-application-side-diy-pattern) below.

---

## Setup

### 1. Dependencies

```kotlin
dependencies {
    implementation("net.transgressoft:lirp-sql:<version>")
    implementation("net.transgressoft:lirp-kafka:<version>")
    ksp("net.transgressoft:lirp-ksp:<version>")

    // Your JDBC driver
    runtimeOnly("org.postgresql:postgresql:<version>")
    // Kafka client
    implementation("org.apache.kafka:kafka-clients:<version>")
}
```

### 2. Declare a Kafka-backed repository

Extend `KafkaOutboxSqlRepository<K, R>` instead of `SqlRepository<K, R>`. The constructor
signature is identical — pass the `DataSource` and the KSP-generated table definition:

```kotlin
import net.transgressoft.lirp.kafka.KafkaOutboxSqlRepository
import net.transgressoft.lirp.persistence.LirpRepository
import java.util.UUID
import javax.sql.DataSource

@LirpRepository
class VehicleRepository(dataSource: DataSource) :
    KafkaOutboxSqlRepository<UUID, Vehicle>(dataSource, Vehicle_LirpTableDef) {

    fun register(tenantId: UUID, vin: String): Vehicle =
        Vehicle(UUID.randomUUID(), tenantId).apply { this.vin = vin }.also(::add)

    // Atomic path: outbox row committed with entity in the same transaction
    suspend fun registerAtomically(tenantId: UUID, vin: String): Vehicle {
        val vehicle = Vehicle(UUID.randomUUID(), tenantId).apply { this.vin = vin }
        transaction(this) { repo -> repo.add(vehicle) }
        return vehicle
    }
}
```

The `lirp_kafka_outbox` table is created automatically at construction time (idempotent —
`CREATE TABLE IF NOT EXISTS`).

### 3. Start the relay

```kotlin
import net.transgressoft.lirp.kafka.LirpKafkaConfig

val dataSource: DataSource = /* your HikariDataSource */
val kafka = LirpKafkaConfig.create("kafka-broker:9092")

// Start the outbox relay — begins draining the outbox in the background
kafka.startRelay(dataSource)

// ... use repositories, process events ...

// Stop the relay and release broker connections
kafka.close()
```

`LirpKafkaConfig` is `AutoCloseable`. Wrap it in a `use { }` block or call `close()` explicitly
when the application shuts down. `close()` stops the relay and releases the underlying Kafka
producer connection.

### Lifecycle in context

A typical application composition root:

```kotlin
class FleetApplication(
    private val dataSource: DataSource,
    bootstrapServers: String
) : AutoCloseable {

    val vehicles = VehicleRepository(dataSource)   // extends KafkaOutboxSqlRepository
    private val kafka = LirpKafkaConfig.create(bootstrapServers)

    fun start() {
        kafka.startRelay(dataSource)
    }

    override fun close() {
        kafka.close()       // stop relay first, then close repositories
        vehicles.close()
    }
}
```

---

## Relay Configuration

Pass a `KafkaOutboxConfig` to `startRelay` to tune delivery characteristics:

```kotlin
import net.transgressoft.lirp.kafka.KafkaOutboxConfig

kafka.startRelay(
    dataSource,
    config = KafkaOutboxConfig(
        pollIntervalMs    = 500L,     // ms between poll cycles (default)
        batchSize         = 100,      // rows per cycle (default)
        maxRetries        = 5,        // delivery attempts before dead-letter (default)
        retryBaseDelayMs  = 1_000L,   // exponential backoff base (default)
        retryMaxDelayMs   = 60_000L   // backoff cap (default)
    )
)
```

All defaults are exposed as `KafkaOutboxConfig.DEFAULT`.

| Property | Default | Notes |
|---|---|---|
| `pollIntervalMs` | 500 | Lower → less latency, more DB load. Must be positive. |
| `batchSize` | 100 | Rows fetched per poll cycle. Must be positive. |
| `maxRetries` | 5 | After this many retriable failures the row is dead-lettered. 0 = dead-letter on first failure. |
| `retryBaseDelayMs` | 1 000 | Base for exponential backoff. Must be ≤ `retryMaxDelayMs`. |
| `retryMaxDelayMs` | 60 000 | Backoff cap; jitter of ±20% is applied to reduce thundering-herd effects. |

**Poll loop:** each cycle fetches up to `batchSize` unsent rows. Each row is processed inside its
own Exposed transaction: publish → mark-sent-after-ACK. On supported dialects (PostgreSQL, MySQL,
MariaDB), the row is claimed with `FOR UPDATE SKIP LOCKED`, so concurrent relay instances skip
rows already claimed by another instance without blocking.

**Dead-letter:** rows that exhaust `maxRetries` retriable failures, or that hit a non-retriable
exception, are moved to the `lirp_kafka_dead_letter` table. Supply an `onDeadLetter` callback to
`startRelay` for custom alerting:

```kotlin
kafka.startRelay(
    dataSource,
    onDeadLetter = LirpErrorHandler { cause, ctx ->
        log.error(cause) { "Dead-lettered event: ${ctx.repository}" }
    }
)
```

---

## Serialization & Topic SPIs

### `LirpEventSerializer`

Controls how each event envelope is encoded to Kafka record bytes and headers. Implement
`LirpEventSerializer` and pass it to `startRelay`:

```kotlin
interface LirpEventSerializer {
    fun serialize(envelope: LirpEventEnvelope): SerializedEvent
    fun deserialize(value: ByteArray, headers: Map<String, ByteArray>): LirpEventEnvelope
}
```

The **default implementation** is `CloudEventsBinarySerializer`, which encodes events as
[CloudEvents v1.0 binary content mode](https://cloudevents.io/): CloudEvents attributes are
carried as Kafka record headers with the `ce_` prefix, and the entity field snapshot is the raw
record value (plain JSON, readable without a CloudEvents SDK).

Headers produced on each published record:

| Header | Value |
|---|---|
| `ce_specversion` | `"1.0"` |
| `ce_id` | Outbox row UUID — the idempotency key for consumer-side deduplication |
| `ce_source` | `"lirp/{aggregateType}"` |
| `ce_type` | `"{aggregateType}.{eventTypeCode}"` |
| `ce_subject` | Aggregate instance id |
| `ce_time` | ISO-8601 UTC capture timestamp |
| `content-type` | `"application/json"` |

`LirpEventEnvelope` is the public wire contract handed to serializer plugins. Consumer-side
serializer plugins for Avro or Protobuf receive a structured `LirpEventEnvelope` rather than an
opaque byte array and can implement their own `LirpEventSerializer` without modifying LIRP.

### `TopicResolver`

Controls which Kafka topic each event is routed to. `TopicResolver` is a `fun interface` —
pass a lambda directly:

```kotlin
import net.transgressoft.lirp.kafka.spi.TopicResolver

kafka.startRelay(
    dataSource,
    topicResolver = TopicResolver { envelope -> "my-company.${envelope.aggregateType}.v1" }
)
```

The **default** resolver returns `"${aggregateType}.events"` — e.g.
`"vehicles.events"` for a `Vehicle` entity whose table name is `vehicles`.

---

## Delivery Semantics

**At-least-once delivery.** The relay marks a row as sent only after the Kafka broker
acknowledges the record. A crash between publish and mark-sent leaves the row with `sent_at = NULL`,
so it is picked up and redelivered on the next relay start. Events are never lost; duplicates can
occur in the crash-between-publish-and-mark window.

**Idempotent apply.** Use the `ce_id` header (the outbox row UUID) as the idempotency key on the
consumer side. If the same `ce_id` arrives twice, discard the duplicate.

**Per-aggregate ordering.** Records are keyed by `aggregateId` so the Kafka producer routes all
events for a given aggregate to the same partition, preserving per-aggregate ordered delivery.

**Redelivery.** Retriable Kafka client errors increment a retry counter and schedule the next
attempt via exponential backoff (base × 2^retryCount, capped at `retryMaxDelayMs`, ±20% jitter).

**Dead-letter.** Rows that exhaust `maxRetries` retriable failures or hit a non-retriable error
are moved to `lirp_kafka_dead_letter`. The optional `onDeadLetter` callback is invoked on each
move.

---

## Inbound Consumption (Application-Side DIY Pattern)

LIRP does not ship an inbound consumer abstraction. Consuming events from Kafka is an application
concern — the consuming service decides its consumption framework, offset strategy, and error
handling. This section documents the recommended application-side pattern.

### Recommended pattern: apply-then-commit

The mirror of the relay's mark-sent-after-ACK is **apply-then-commit**: apply the Kafka record as
a LIRP mutation inside a `transaction { }` block, then commit the Kafka offset **only after** the
applying transaction commits. This prevents the offset from advancing past a record that failed
to apply.

```kotlin
import org.apache.kafka.clients.consumer.KafkaConsumer
import net.transgressoft.lirp.persistence.transaction
import java.time.Duration
import java.util.Properties

// Build a plain KafkaConsumer — no LIRP-specific consumer class needed
val props = Properties().apply {
    put("bootstrap.servers", "kafka-broker:9092")
    put("group.id", "fleet-consumer")
    put("key.deserializer", "org.apache.kafka.common.serialization.StringDeserializer")
    put("value.deserializer", "org.apache.kafka.common.serialization.ByteArrayDeserializer")
    put("enable.auto.commit", "false")   // manual offset control
}
val consumer = KafkaConsumer<String, ByteArray>(props)
consumer.subscribe(listOf("vehicles.events"))

while (running) {
    val records = consumer.poll(Duration.ofMillis(200))
    for (record in records) {
        val ceId = record.headers().lastHeader("ce_id")?.value()?.toString(Charsets.UTF_8)
        val aggregateId = record.key()
        val payloadJson = record.value().toString(Charsets.UTF_8)

        // Skip already-applied events (idempotent apply keyed off ce_id)
        if (appliedEventIds.contains(ceId)) continue

        // Apply the event as a LIRP mutation inside transaction { }
        transaction(vehicleRepo) {
            val id = UUID.fromString(aggregateId)
            val existing = vehicleRepo.findById(id).orElse(null)
            if (existing != null) {
                // parse payloadJson and apply fields to existing
            } else {
                // parse payloadJson and add new entity
            }
        }

        appliedEventIds.add(ceId)
    }

    // Commit Kafka offsets only after all records in this batch have been applied
    consumer.commitSync()
}
```

Key points:

- **Idempotent apply** keyed off `ce_id` (the outbox row UUID in the `ce_id` header) guards
  against duplicate delivery. Use a durable set (e.g. a database table) rather than an in-memory
  set in production.
- **`transaction { }`** wraps each mutation so the applying database write and the LIRP
  in-memory state update are atomic. See [Transactional Boundaries](Transactional-Boundaries)
  for the full `transaction { }` contract.
- **`commitSync()` after apply** ensures the offset does not advance past a record that failed.
  If the applying transaction rolls back, the record is re-received on the next poll.
- **Per-key ordering** is provided by Kafka partitioning (the relay keys by aggregate id), so a
  single-consumer group processes events for the same aggregate in order.

### Alternative: established Kafka framework

If the consumer service already uses a framework such as Spring Kafka, call LIRP mutations from
its listener methods — the same `transaction { }` boundary and idempotency rules apply:

```kotlin
// Spring Kafka example — handler called by the framework per record
@KafkaListener(topics = ["vehicles.events"])
fun onVehicleEvent(record: ConsumerRecord<String, ByteArray>) {
    val ceId = record.headers().lastHeader("ce_id")?.value()?.toString(Charsets.UTF_8)
    if (appliedEventIds.contains(ceId)) return

    transaction(vehicleRepo) {
        // apply payload to repository
    }

    appliedEventIds.add(ceId)
}
```

Use `MANUAL_IMMEDIATE` or `MANUAL` ack mode and ack only after the applying transaction commits.

---

## See Also

- [SQL Persistence](SQL-Persistence) — `SqlRepository` setup, CRUD, optimistic locking
- [Transactional Boundaries](Transactional-Boundaries) — `transaction { }` block, atomicity guarantees
- [Core Concepts](Core-Concepts) — reactive entities, event system, subscription patterns
