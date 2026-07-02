# LIRP - Lightweight Reactive Persistence

A Kotlin/Java library where domain entities own their reactivity — property changes automatically notify subscribers, repositories persist transparently.

## What is LIRP?

LIRP is built around a single idea: **domain entities should not be passive data containers**. Inspired by Domain-Driven Design, entities in lirp carry identity and behavior, and they publish their own state changes without external wiring.

Unlike general-purpose reactive toolkits (Kotlin Flow, RxJava, EventBus) where you wire streams yourself, lirp operates at the domain level — **your domain objects _are_ the reactive infrastructure**. A property declared with `reactiveProperty()` automatically notifies every subscriber on assignment, with zero overhead for unobserved entities thanks to lazy publisher initialization.

Repositories are event publishers too: they emit `CrudEvent`s on add/remove and serve as entity factories through typed `create()` methods. Persistence backends include JSON file repositories and SQL repositories (via `lirp-sql` with JetBrains Exposed and HikariCP).

Built on Kotlin Coroutines and Kotlin Serialization. Targets **JVM 17+, Kotlin 2.4.0**.

---

## Installation

Add the dependencies and KSP plugin to your `build.gradle.kts`:

```kotlin
plugins {
    id("com.google.devtools.ksp") version "<ksp-version>"
}

dependencies {
    implementation("net.transgressoft:lirp-api:<version>")
    implementation("net.transgressoft:lirp-core:<version>")
    ksp("net.transgressoft:lirp-ksp:<version>")
}
```

**Requirements:** JVM 17+, Kotlin 2.4.0

The KSP plugin enables `@LirpRepository`, `@ToOneAggregate`, and `@ToManyAggregates` for zero-config repository registration and aggregate reference wiring.

---

## Your First Reactive Entity

Extend `ReactiveEntityBase` and declare observable properties with `by reactiveProperty(init)`. That's all it takes for a property to notify subscribers:

```kotlin
data class Product(override val id: Int, var name: String, initialPrice: Double = 0.0) : ReactiveEntityBase<Int, Product>() {
    var price: Double by reactiveProperty(initialPrice)

    override val uniqueId = "product-$id"
    override fun clone() = Product(id, name, price)
}
```

Two required overrides:
- `uniqueId` — a stable string key used for cross-repository operations
- `clone()` — captures entity state before a mutation for event payloads

---

## Your First Repository

Annotate with `@LirpRepository` for automatic registration. Expose a typed factory method to create entities:

```kotlin
@LirpRepository
class ProductRepository : VolatileRepository<Int, Product>("Products") {
    fun create(id: Int, name: String): Product {
        val product = Product(id, name)
        add(product)
        return product
    }
}
```

The `@LirpRepository` annotation (processed by the KSP plugin) registers `ProductRepository` in the default `LirpContext` at construction time — no manual registration needed.

Inner class repositories and entities are supported. KSP generates accessor classes using the JVM binary name (`$`-separated), which matches the runtime `Class.forName` lookup:

```kotlin
class MusicLibrary {
    @LirpRepository
    class TrackRepository : VolatileRepository<Int, Track>()

    data class Track(override val id: Int) : ReactiveEntityBase<Int, Track>() { ... }
}
```

Anonymous and local class entities are handled safely — LIRP skips accessor discovery for them rather than throwing a `ClassNotFoundException`.

---

## Subscribing to Changes

### Entity-level subscriptions

Observe a specific entity instance. The publisher is created lazily — zero overhead until the first `subscribe` call:

```kotlin
val repo = ProductRepository()
val product = repo.create(1, "Widget")

product.subscribe { event ->
    if (event is PropertyChanged<*, *, *>) {
        println("${event.property.name} changed: ${event.oldValue} -> ${event.newValue}")
    }
}

product.price = 29.99  // prints: price changed: 0.0 -> 29.99
```

### Repository-level subscriptions

Observe all CRUD operations across the entire collection:

```kotlin
repo.subscribe(CrudEvent.Type.CREATE) { event ->
    println("Added: ${event.entities.values}")
}

repo.subscribe(CrudEvent.Type.DELETE) { event ->
    println("Removed: ${event.entities.values}")
}
```

---

## Wiki Pages

| Page | Contents |
|------|----------|
| [Consuming LIRP](Consuming-LIRP) | Adding LIRP to a project — Gradle (SQL plugin or manual KSP) and Maven build paths, compatibility matrix, setup troubleshooting |
| [Architecture Overview](Architecture-Overview) | High-level map of how the modules fit together and how a mutation travels from a reactive property to a persistence backend |
| [Core Concepts](Core-Concepts) | Reactive entities, `reactiveProperty()` delegate, lazy publishers, event system, subscription patterns |
| [DDD & Aggregates](DDD-and-Aggregates) | `@ToOneAggregate`, `@ToManyAggregates`, `aggregate()`, `aggregateList()`, `aggregateSet()`, bubble-up, cascade, `@LirpRepository`, context scoping |
| [Persistence](Persistence) | Persistence abstraction overview, class hierarchy, `PersistentRepository`, `PersistentRepositoryBase` |
| [SQL Persistence](SQL-Persistence) | `SqlRepository`, configuration, CRUD, optimistic locking, dialect support |
| [SQL Mappings](SQL-Mappings) | Column types, custom converters, `@Embeddable`/`@Embedded`, `@ElementCollection`, `@PersistenceCreator`, `@Indexed`, UUID storage |
| [SQL Schema & Relationships](SQL-Schema-and-Relationships) | Auto table creation, foreign keys, junction tables, `SqlTableDef` capability interfaces, dialect notes |
| [Transactional Boundaries](Transactional-Boundaries) | The `transaction { }` block, atomicity guarantees and non-guarantees, `@Version` conflicts inside a transaction, cross-aggregate coordination |
| [Query DSL](Query-DSL) | Type-safe filtering, ordering, pagination with automatic index routing; cross-aggregate `via`; `explainQuery` / `queryWithDiagnostics` (EXPLAIN) diagnostics |
| [Soft Delete](Soft-Delete) | First-class `softDelete()`/`restore()`, default-exclude reads with `includeDeleted()`/`onlyDeleted()`, cascade modes, `SOFT_DELETE`/`RESTORE` events, KSP `deleted_at` column |
| [Projection Maps](Projection-Maps) | Read-only derived `Map<PK, List<E>>` views grouped by a secondary key; core and JavaFX projections, lifecycle and closing |
| [JSON Persistence](JSON-Persistence) | `VolatileRepository`, `JsonFileRepository`, debounced writes, polymorphic serialization, reactive primitives |
| [Kafka Integration](Kafka-Integration) | Transactional-outbox Kafka publishing — `KafkaOutboxSqlRepository`, outbox relay, serialization (CloudEvents) / topic SPIs, at-least-once + idempotency + dead-letter, and the inbound-consumption DIY pattern |
| [JavaFX Integration](JavaFX-Integration) | `lirp-fx` — `fxAggregateList()`/`fxAggregateSet()`, scalar FX delegates, read-only `ObservableMap` projections, FX-thread dispatch |
| [Java Interop](Java-Interop) | Full Java examples for entities, repositories, subscriptions, JSON persistence |
| [Desktop & Embedded Setup](Desktop-Embedded-Setup) | SQLite as a fourth dialect for desktop, embedded, and single-process scenarios |
| [Performance Benchmarks](Performance-Benchmarks) | JMH benchmark results across repository backends and operations |
| [Glossary](Glossary) | Canonical one-line definitions for every core LIRP term, each linked to its detailed page |

**Next:** [Core Concepts](Core-Concepts) · **Reference:** [Glossary](Glossary)
