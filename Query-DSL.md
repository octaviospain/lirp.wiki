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

```kotlin
// Equality
repo.query { where { Product::category eq "electronics" } }

// Range
repo.query { where { Product::price gt 100.0 } }
repo.query { where { Product::stock gte 10 } }
repo.query { where { Product::age lt 18 } }
repo.query { where { Product::rating lte 3.0 } }
```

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

## Query Planner Strategies

The `QueryPlanner` selects one of three strategies based on the predicate structure and index metadata:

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

- **Single repository only** — no cross-repository joins or subqueries
- **No SQL aggregations** — `GROUP BY`, `SUM`, `AVG`, etc. are not supported; use raw SQL for analytics
- **In-memory evaluation** — all filtering and sorting happens in the JVM; the Query DSL does not generate SQL
- **`OR` / `NOT` conservative fallback** — these always use `SCAN_ONLY` or `INDEX_THEN_FILTER` even when children contain indexed equalities

---

## Related Pages

- [Core Concepts](Core-Concepts) — reactive entities and events
- [SQL Persistence](SQL-Persistence) — `SqlRepository` configuration and behaviour
- [Performance Benchmarks](Performance-Benchmarks) — query throughput numbers
