# Query DSL

LIRP provides a type-safe, Kotlin-native query DSL for filtering, ordering, and paginating entities directly from any `Repository`. The DSL is reflection-free (uses only compiler-synthesized `KProperty1` references) and automatically routes indexed equality checks through secondary indexes.

---

## Entry Point

Every `Repository` exposes the `query { }` extension in `lirp-core`:

```kotlin
val results = repo.query {
    where { category eq "books" }
    orderBy(price, Direction.ASC)
    limit(10)
}.toList()
```

The returned `Sequence<T>` is **lazy** — no evaluation occurs until a terminal operation (`toList`, `firstOrNull`, `count`, `any`, etc.).

---

## Predicates

### Leaf Operators

| Operator | Description | Indexable? |
|----------|-------------|------------|
| `prop eq value` | Equality | Yes (if `@Indexed`) |
| `prop gt value` | Greater than | No |
| `prop gte value` | Greater than or equal | No |
| `prop lt value` | Less than | No |
| `prop lte value` | Less than or equal | No |
| `prop isIn values` | Membership in a collection | No |

```kotlin
// Equality
repo.query { where { Product::category eq "electronics" } }

// Range
repo.query { where { Product::price gt 100.0 } }
repo.query { where { Product::stock gte 10 } }
repo.query { where { Product::age lt 18 } }
repo.query { where { Product::rating lte 3.0 } }

// Membership
repo.query { where { Product::category isIn listOf("books", "movies", "music") } }
```

The collection passed to `isIn` is frozen into a `Set` at call time, so membership checks are O(1) per entity. `prop isIn emptyList()` short-circuits to an empty result without scanning any entity. A `null` inside the collection matches `null` property values (this diverges from SQL's `IN` three-valued logic).

### Composite Operators

| Operator | Description |
|----------|-------------|
| `pred1 and pred2` | Logical AND (both must match) |
| `pred1 or pred2` | Logical OR (either must match) |
| `!pred` | Logical NOT (inverts match) |

```kotlin
// AND
repo.query {
    where {
        (Product::category eq "electronics") and (Product::price gt 100.0)
    }
}

// OR
repo.query {
    where {
        (Product::category eq "books") or (Product::category eq "movies")
    }
}

// NOT
repo.query {
    where {
        !(Product::category eq "toys")
    }
}

// Complex nesting
repo.query {
    where {
        (Product::category eq "electronics") and
            !(Product::price gt 500.0)
    }
}
```

> **Precedence:** Infix operators have fixed precedence. Wrap composite predicates in parentheses for clarity: `(a eq b) and (c gt d)`.

---

## Ordering

```kotlin
// Single property, ascending (default)
repo.query { orderBy(Product::price) }

// Single property, descending
repo.query { orderBy(Product::price, Direction.DESC) }

// Multiple properties — applied in declaration order
repo.query {
    orderBy(Product::category)
    orderBy(Product::price, Direction.DESC)
}
```

Null values are sorted **before** non-null values.

---

## Pagination

```kotlin
repo.query {
    orderBy(Product::price)
    offset(20)   // skip first 20
    limit(10)    // return at most 10
}.toList()
```

`offset` defaults to `0`. `limit` is optional (unlimited when absent).

---

## Soft-Deleted Entities

By default, queries exclude soft-deleted entities (those implementing `SoftDeletable` with a
non-null `deletedAt`). Two mutually-exclusive verbs override this:

```kotlin
// Default — soft-deleted entities excluded
repo.query { where { Track::genre eq "rock" } }.toList()

// Include soft-deleted alongside active
repo.query {
    where { Track::genre eq "rock" }
    includeDeleted()
}.toList()

// Only soft-deleted entities
repo.query { onlyDeleted() }.toList()
```

| Verb | Result set |
|------|------------|
| *(neither)* | Active entities only (default). |
| `includeDeleted()` | Active **and** soft-deleted entities. |
| `onlyDeleted()` | Soft-deleted entities only. |

Calling both `includeDeleted()` and `onlyDeleted()` on the same query throws
`IllegalStateException`. The planner honors these flags across both index and scan strategies, and
across [cross-aggregate `via` queries](#soft-delete-visibility-with-via). See
[Soft Delete](Soft-Delete) for the full feature, including `softDelete()` / `restore()`, cascade
behavior, events, and persistence.

---

## Query Planner Strategies

The `QueryPlanner` selects one of three strategies based on the predicate structure and index metadata:

![Query planner strategy selection](./images/query-planner-strategy.svg)

| Strategy | When selected | Behaviour |
|----------|---------------|-----------|
| `INDEX_ONLY` | Every leaf is an indexed `eq` | Retrieve directly from secondary indexes; zero re-filtering |
| `INDEX_THEN_FILTER` | Some leaves are indexed `eq`, others are not | Use indexes for equality leaves, then post-filter remaining predicates in-memory |
| `SCAN_ONLY` | No indexed equality leaves | Full in-memory scan with predicate evaluation |

```kotlin
// INDEX_ONLY — category is @Indexed
repo.query { where { Product::category eq "books" } }

// INDEX_THEN_FILTER — category is @Indexed, price is not
repo.query {
    where {
        (Product::category eq "books") and (Product::price gt 10.0)
    }
}

// SCAN_ONLY — no indexed properties in predicate
repo.query { where { Product::price gt 10.0 } }
```

Multi-index `AND` predicates intersect index result sets in-memory with short-circuit on empty:

```kotlin
// Both department and level are @Indexed
repo.query {
    where {
        (Employee::department eq "eng") and (Employee::level eq 5)
    }
}
```

`OR` and `NOT` nodes conservatively fall back to `SCAN_ONLY` or `INDEX_THEN_FILTER`.

---

## Cross-Aggregate Queries (`via`)

The `via` family of operators pivots a foreign-key property on the parent entity into a related child `Registry`, letting a query filter parents by predicates evaluated against their referenced children. The pivot does not produce SQL `JOIN`s — children are resolved through their registry, so the query reads through whatever persistence backend each repository is configured with (volatile, JSON, or SQL) and respects the in-memory-first read contract.

### When to use `via`

| Situation | Use `via` | Use something else |
|---|---|---|
| Filter parents by attributes on their referenced children | Yes | — |
| Join two repositories at the SQL layer | — | Raw SQL via `lirp-sql` Exposed transactions |
| Aggregate child counts / sums | — | Project to a list, aggregate in Kotlin |
| Walk a graph deeper than 3 hops | — | Denormalise into the parent, or split into two queries |

The `via` operators are designed for the common case in DDD aggregates: filter `Order` by attributes of its `Customer`, filter `Playlist` by attributes of its `Track`s, filter `Invoice` by whether any of its `LineItem`s match a condition. They are not a substitute for general-purpose joins or aggregations.

### Reference shapes

A `via` pivot depends on the shape of the foreign-key property on the parent:

| Parent property | Child step | Terminal operators |
|---|---|---|
| `KProperty1<TParent, K?>` (single id, nullable) | `ViaSingleStep` | `where { ... }` |
| `KProperty1<TParent, Collection<K>>` (list, set, etc.) | `ViaCollectionStep` | `anyMatch { ... }`, `allMatch { ... }`, `noneMatch { ... }` |

The compiler resolves the right pivot based on the property's return type. `K` must be `Comparable<K>` and must match the child registry's key type.

```kotlin
data class Order(val id: Long, val customerId: Long?, val itemIds: List<Long>, ...) : IdentifiableEntity<Long>
data class Customer(val id: Long, val city: String, ...) : IdentifiableEntity<Long>
data class LineItem(val id: Long, val price: Double, ...) : IdentifiableEntity<Long>

val customers: Registry<Long, Customer> = ...
val items: Registry<Long, LineItem> = ...

// Single-entity reference — exactly one child or none
orders.query {
    where { Order::customerId via customers where { Customer::city eq "Berlin" } }
}

// Collection reference — zero, one, or many children
orders.query {
    where { Order::itemIds via items anyMatch { LineItem::price gt 100.0 } }
}
```

### Terminal operators

| Operator | Semantics on collection refs | Empty-collection result | Null-id result (single refs) |
|---|---|---|---|
| `anyMatch { p }` | at least one resolved child satisfies `p` | `false` | — |
| `allMatch { p }` | every resolved child satisfies `p` | `true` (vacuously) | — |
| `noneMatch { p }` | no resolved child satisfies `p` | `true` (vacuously) | — |
| `where { p }` (single ref) | the referenced child satisfies `p` | — | `false` |

Children whose ids do not resolve in the child registry (i.e. `findById` returns empty) are treated as non-matching for `anyMatch` and as matching for `allMatch` — these match Kotlin standard-library collection semantics on `Collection.any` / `Collection.all`.

### Composition

`Via*` predicates are plain `Predicate<TParent>` values, so they compose with the leaf operators and with `and` / `or` / `!` exactly like any other predicate:

```kotlin
orders.query {
    where {
        (Order::status eq Status.OPEN) and
            (Order::customerId via customers where { Customer::city eq "Berlin" }) and
            (Order::itemIds via items anyMatch { LineItem::price gt 100.0 })
    }
}

// Multi-arm OR across via and non-via predicates
orders.query {
    where {
        (Order::priority gt 8) or
            (Order::customerId via customers where { Customer::tier eq Tier.GOLD })
    }
}
```

Internally, the planner normalises predicates by lifting `Via*` nodes out of `Or` arms with a union (deduplicated) and across `And` arms by intersecting result sets, which preserves correctness while letting hybrid `And(NonVia, Via*)` predicates pick up the planner's regular `INDEX_ONLY` / `INDEX_THEN_FILTER` routing for the non-`Via` arm.

### Soft-delete visibility with `via`

The [`includeDeleted()` / `onlyDeleted()`](#soft-deleted-entities) visibility verbs apply to `via` queries, not just direct predicates. A single visibility mode defines **one visible set** that is applied to **both** sides of the pivot — parent enumeration *and* child resolution — so the two sides always agree (strict mirror). This holds for all four operators (`anyMatch` / `allMatch` / `noneMatch` / `where`) and for multi-`via` compounds combined with `and` / `or` / `!`.

```kotlin
// onlyDeleted: only soft-deleted playlists that reference a soft-deleted track over 100.
// A soft-deleted playlist referencing only *active* tracks does NOT match — active children
// are invisible in this view.
val deletedHits = playlists.query {
    onlyDeleted()
    where { Playlist::trackIds via tracks anyMatch { Track::price gt 100.0 } }
}.toList()

// includeDeleted: parents drawn from {active ∪ soft-deleted}, children resolved the same way.
val allHits = playlists.query {
    includeDeleted()
    where { Playlist::trackIds via tracks anyMatch { Track::price gt 100.0 } }
}.toList()
```

Under `onlyDeleted()`, the vacuous-truth rules still mirror the Kotlin stdlib: `allMatch` / `noneMatch` over a parent whose flag-scoped (soft-deleted) child set is empty match vacuously (`true`). Negation (`!`) of a `via` arm under a flag complements against the flag-scoped parent set, so child resolution stays flag-scoped on the negated side too.

The default (no-flag) `via` path is unchanged — it resolves children active-only through `findById`, the fast path described below. Both planner strategies source children from the same flag-scoped sequence, so `HASH_JOIN` and `PER_PARENT_LOOP` return identical result sets under every visibility mode.

### Planner strategies for `via`

For a top-level single-`Via*` arm, the planner picks one of two strategies per query based on a fresh cardinality sample (it does not cache the choice — data shifts between queries are respected):

| Strategy | Selected when | Behaviour |
|---|---|---|
| `PER_PARENT_LOOP` | parents are few, or child predicate is unselective | iterate parents, call `parentProp.get(parent)`, resolve children via `findById`, evaluate child predicate |
| `HASH_JOIN` | the child predicate is selective enough that the matching child set is small | evaluate the child predicate once over `childRegistry`, build a `Set<K>` of matching child ids, then scan parents and intersect with `parentProp.get(parent)` |

The crossover point is roughly `matchingChildCount < parentSize × avgRefsPerParent` and is computed from a sample of up to 100 parents. Empty parent registries always fall back to `PER_PARENT_LOOP`. Multi-`Via*` compound arms always use `PER_PARENT_LOOP` (hash-join is only safe for a single pivot).

### Live-read invariant and DETACH

Every `Via*` predicate re-reads the parent's foreign-key property on every `matches()` invocation — there is no snapshot taken at construction. This is the contract that makes `@ToOneAggregate(onDelete = DETACH)` work transparently across cross-aggregate queries:

```kotlin
val before = playlists.query {
    where { Playlist::trackIds via tracks anyMatch { Track::price gt 100.0 } }
}.toList()

tracks.remove(expensiveTrack)  // DETACH cascade reconciles parent.trackIds

val after = playlists.query {
    where { Playlist::trackIds via tracks anyMatch { Track::price gt 100.0 } }
}.toList()
// `after` reflects the post-DETACH state immediately — no cache invalidation required
```

The live-read also holds **mid-iteration**: a parent's foreign-key collection mutated between two yields of the same lazy `Sequence<TParent>` is observed on the next yield without re-running the planner.

### Depth limit

`Via*` chains are guarded by a runtime depth-3 limit, enforced at predicate construction:

```kotlin
// OK — depth 1
Order::customerId via customers where { Customer::city eq "Berlin" }

// OK — depth 2 (one Via* inside another)
Playlist::trackIds via tracks anyMatch {
    Track::albumId via albums where { Album::genre eq "jazz" }
}

// Fails at construction time — depth 4 exceeds MAX_VIA_DEPTH=3
playlists.trackIds via tracks anyMatch {
    Track::albumId via albums where {
        Album::labelId via labels where {
            Label::countryId via countries where { Country::iso eq "DE" }
        }
    }
}
```

Deeper chains are intentionally rejected: their evaluation cost grows multiplicatively with each pivot, and a deeper graph is usually a sign that the model should denormalise (project a child attribute onto the parent) or that the query should be split into two phases with intermediate Kotlin processing.

### Empty / null edge cases at a glance

```kotlin
// Empty trackIds list — anyMatch is false, allMatch and noneMatch are true (vacuously)
val emptyPlaylist = Playlist(id = 1, trackIds = emptyList())

playlists.query { where { Playlist::trackIds via tracks anyMatch { ... } } }
    .toList()  // does NOT contain emptyPlaylist

playlists.query { where { Playlist::trackIds via tracks allMatch { ... } } }
    .toList()  // CONTAINS emptyPlaylist (vacuous true)

// Null customerId — where is false
val anonymousOrder = Order(id = 1, customerId = null, ...)
orders.query { where { Order::customerId via customers where { ... } } }
    .toList()  // does NOT contain anonymousOrder

// Stale id pointing at a removed child — treated as non-matching
val danglingOrder = Order(id = 2, customerId = 999L, ...)  // customer 999 removed
orders.query { where { Order::customerId via customers where { Customer::city eq "Berlin" } } }
    .toList()  // does NOT contain danglingOrder
```

### Java interop

The `via` infix operators are Kotlin-only. Java consumers should resolve children through the child `Repository` directly and filter parents with the existing `Repository.search(Predicate)`:

```java
Set<Long> berlinCustomerIds = customers.search(c -> "Berlin".equals(c.getCity()))
    .stream().map(Customer::getId).collect(Collectors.toSet());

Set<Order> berlinOrders = orders.search(o ->
    o.getCustomerId() != null && berlinCustomerIds.contains(o.getCustomerId())
);
```

This is the same shape the `HASH_JOIN` strategy uses internally — it just doesn't get the live-read invariant for free.

### Limitations specific to `via`

- Single repository per pivot — `via` cannot pivot to a query result; the right-hand side must be a `Registry` instance
- Children must implement `IdentifiableEntity<K>` and live in a single registry; sharded child stores are out of scope
- Cardinality sampling caps at 100 parents and reads the live `childRegistry.findById`; for very large registries the sample cost dominates short queries, in which case `PER_PARENT_LOOP` is usually the right manual choice (issue a follow-up if you need a planner hint API)
- `Via*` predicates inside `Or` arms expand by union and inside `And` arms by intersection at planning time — extremely wide disjunctions may produce large intermediate sets; prefer a denormalised `@Indexed` field when the disjunction is hot-path

---

## Query Diagnostics (EXPLAIN)

The query planner's decisions — which strategy it chose, which predicate leaves hit an index and how selective they were, how much residual post-filtering remains, and how long planning and execution took — are exposed through two opt-in diagnostic verbs on any `Registry`. They mirror SQL's `EXPLAIN` and `EXPLAIN ANALYZE`:

| Verb | Executes the query? | Returns | Timing |
|------|---------------------|---------|--------|
| `explainQuery { }` | No — plan only | `QueryDiagnostic` | `planningTimeNs` only; `executionTimeNs` is always `null` |
| `queryWithDiagnostics { }` | Yes — eager `toList()` | `DiagnosedQuery<T>` (results + diagnostic) | both `planningTimeNs` and `executionTimeNs` |

The existing `query { }` extension is unchanged — there is no new flag or parameter on it, and callers who do not opt in pay nothing. The diagnostic types live in `lirp-api` (package `net.transgressoft.lirp.persistence.query`), so consumers can depend on the contract without pulling in `lirp-core`.

### The diagnostic snapshot

```kotlin
data class QueryDiagnostic(
    val strategy: Strategy,                 // INDEX_ONLY | INDEX_THEN_FILTER | SCAN_ONLY
    val indexHits: List<IndexHit>,          // one entry per predicate leaf resolved through an index
    val postFilterPredicateCount: Int,      // leaves NOT pushed to an index — residual in-memory work
    val viaStrategy: ViaStrategy?,          // non-null only for cross-aggregate `via` queries
    val planningTimeNs: Long,               // System.nanoTime() planning duration
    val executionTimeNs: Long?              // non-null only from queryWithDiagnostics
)

data class IndexHit(
    val propertyName: String,               // the entity property (e.g. "category")
    val indexName: String,                  // the storage index name (may differ for custom names)
    val type: IndexHitType,                 // EXACT | MULTI | RANGE
    val selectivity: Int?                   // see the selectivity table below
)

data class DiagnosedQuery<T>(
    val results: Sequence<T>,               // the materialised results, wrapped as a Sequence
    val diagnostic: QueryDiagnostic
)
```

`IndexHit.selectivity` is interpreted by `type`:

| `IndexHitType` | Produced by | `selectivity` meaning |
|----------------|-------------|------------------------|
| `EXACT` | `prop eq value` on an `@Indexed` property | `null` — the candidate count is not computed at plan time |
| `MULTI` | `prop isIn values` on an `@Indexed` property | number of distinct values probed (one index lookup per value) |
| `RANGE` | a range comparison resolved through a sorted index | number of candidate entities the index slice returned |

### `explainQuery` — plan without executing

```kotlin
val diagnostic: QueryDiagnostic = repo.explainQuery {
    where { Product::category eq "books" }
}

println(diagnostic.strategy)              // INDEX_ONLY
println(diagnostic.indexHits)             // [IndexHit(propertyName=category, indexName=category, type=EXACT, selectivity=null)]
println(diagnostic.postFilterPredicateCount)  // 0
println(diagnostic.executionTimeNs)       // null — nothing was executed
```

The result sequence is **never consumed** by `explainQuery`, so no entity iteration occurs and no `READ` events fire. (One nuance: a cross-aggregate `via` plan is not strictly zero-cost — choosing between `PER_PARENT_LOOP` and `HASH_JOIN` samples parent keys and inspects the child registry — but the result sequence is still not materialised.)

### `queryWithDiagnostics` — execute and measure

```kotlin
val result: DiagnosedQuery<Product> = repo.queryWithDiagnostics {
    where { Product::category eq "books" }
    orderBy(Product::price, Direction.ASC)
}

result.results.forEach { println(it.name) }          // the actual matches
println("Strategy:  ${result.diagnostic.strategy}")
println("Planning:  ${result.diagnostic.planningTimeNs} ns")
println("Execution: ${result.diagnostic.executionTimeNs} ns")
```

`results` wraps an already-materialised `List<T>`, so iterating it more than once is safe and replays the same elements — uniform with the lazy `Sequence` returned by `query { }`.

### A complete worked example

This walks an indexed repository through a mixed `INDEX_THEN_FILTER` query and prints the full breakdown.

```kotlin
import net.transgressoft.lirp.persistence.query.*

data class Product(
    val id: Long,
    @Indexed val category: String,   // pushed to a secondary index
    val price: Double,               // not indexed
    val name: String
) : IdentifiableEntity<Long>

val repo: Registry<Long, Product> = /* a VolatileRepository, JsonFileRepository, or SqlRepository */
repo.add(Product(1, "books", 12.0, "Clean Code"))
repo.add(Product(2, "books", 45.0, "DDIA"))
repo.add(Product(3, "electronics", 999.0, "Laptop"))

// "books" is indexed (eq) but price is not — the planner uses the index for
// category, then post-filters price in memory.
val diagnostic = repo.explainQuery {
    where {
        (Product::category eq "books") and (Product::price gt 20.0)
    }
}

println("strategy ............ ${diagnostic.strategy}")               // INDEX_THEN_FILTER
println("post-filter leaves .. ${diagnostic.postFilterPredicateCount}") // 1  (price > 20.0)
println("planning ............ ${diagnostic.planningTimeNs} ns")
diagnostic.indexHits.forEach {
    println("index hit ........... ${it.propertyName} via ${it.indexName} (${it.type}, selectivity=${it.selectivity})")
    // category via category (EXACT, selectivity=null)
}

// Same query, but now actually run it and measure execution:
val analyzed = repo.queryWithDiagnostics {
    where {
        (Product::category eq "books") and (Product::price gt 20.0)
    }
    orderBy(Product::price, Direction.DESC)
}

println("results ............. ${analyzed.results.map { it.name }.toList()}")  // [DDIA]
println("execution ........... ${analyzed.diagnostic.executionTimeNs} ns")
println("ms .................. ${analyzed.diagnostic.executionTimeNs!! / 1_000_000.0}")
```

For a cross-aggregate query, `viaStrategy` reports the join strategy the planner picked (see [Planner strategies for `via`](#planner-strategies-for-via)):

```kotlin
val viaDiag = orders.explainQuery {
    where { Order::customerId via customers where { Customer::city eq "Berlin" } }
}
println(viaDiag.viaStrategy)   // PER_PARENT_LOOP or HASH_JOIN, depending on the cardinality sample
```

### Out of scope

The diagnostics API reports what the planner decided — it does **not** recommend optimizations, auto-tune indexes, re-order results differently from `query { }`, or surface SQL-pushdown diagnostics. It is a read-only observability surface over the in-memory planner.

> **Migration note (3.1.0):** `ViaStrategy` moved from `lirp-core` to the `lirp-api` package `net.transgressoft.lirp.persistence.query` alongside `Strategy`. If you imported `ViaStrategy` from its old `lirp-core` location, update the import; no behavior changed.

---

## Event Emission

By default, `query { }` does **not** emit `READ` events. When `activateEvents(READ)` is active, a `StandardCrudEvent.Read` fires on **every** terminal operation:

```kotlin
repo.activateEvents(CrudEvent.Type.READ)

val page1 = repo.query { limit(10) }.toList()  // emits Read(page1)
val page2 = repo.query { offset(10); limit(10) }.toList()  // emits Read(page2)
val count = repo.query { }.count()  // emits Read(all)
```

Disable with `deactivateEvents(CrudEvent.Type.READ)`.

---

## Java Interop

The Query DSL is Kotlin-only in v1. Java consumers should use the `Repository` search methods directly:

```java
// Java — use Repository.search with a Predicate
Set<Product> books = repo.search(p -> "books".equals(p.getCategory()));
```

A future phase may add KSP-generated static accessor classes (e.g., `Product_`) exposing type-safe property references for Java.

---

## Limitations

- **Single repository per pivot** — `via` can chain across repositories but cannot join two queries' result sets; raw cross-repo joins should be handled at the SQL level
- **No SQL aggregations** — `GROUP BY`, `SUM`, `AVG`, etc. are not supported; use raw SQL for analytics
- **In-memory evaluation** — all filtering, sorting, and `via` resolution happens in the JVM; the Query DSL does not generate SQL
- **`OR` / `NOT` conservative fallback** — these always use `SCAN_ONLY` or `INDEX_THEN_FILTER` even when children contain indexed equalities
- **`via` depth limited to 3** — deeper chains are rejected at predicate construction; denormalise or split the query

---

## Related Pages

- [Core Concepts](Core-Concepts) — reactive entities and events
- [DDD & Aggregates](DDD-and-Aggregates) — `@ToOneAggregate`, `@ToManyAggregates`, cascade modes, and the foreign-key shapes that `via` pivots on
- [SQL Persistence](SQL-Persistence) — `SqlRepository` configuration and behaviour
- [Performance Benchmarks](Performance-Benchmarks) — query throughput numbers
