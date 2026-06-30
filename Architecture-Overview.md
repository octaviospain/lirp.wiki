# Architecture Overview

A high-level map of how LIRP's modules fit together and how a mutation travels from a reactive property to a persistence backend. Each area links to the page where it is detailed.

> On this page:
> - [Module Boundaries](#module-boundaries)
> - [Persistent Repository Pipeline](#persistent-repository-pipeline)
> - [Where to Go Next](#where-to-go-next)

---

## Module Boundaries

`lirp-api` holds pure interfaces and annotations with no internal dependencies; every other module depends downward from it. `lirp-core` provides the reactive entity machinery and in-memory repositories; `lirp-sql` and `lirp-fx` are backend/UI bridges; `lirp-ksp` generates the per-entity glue at compile time.

![Module dependency boundary](./images/module-dependency.svg)

See the [Module overview table](https://github.com/octaviospain/lirp/blob/master/README.md#module-overview) for the role of each module.

---

## Persistent Repository Pipeline

All repositories are in-memory-first: reads are served from a `ConcurrentHashMap` and never round-trip. Writes are enqueued and flushed by a debounced background coroutine, so persistence is optimistic — a crash between enqueue and flush loses uncommitted mutations.

![Persistent repository architecture](./images/persistent-repository-architecture.svg)

The debounce window, flush triggers, and error-recovery path are detailed in [Persistence](Persistence).

---

## Where to Go Next

| Area | Diagram lives in | Page |
|------|------------------|------|
| Entity class hierarchy | embedded | [Core Concepts](Core-Concepts) |
| Property mutation → publisher → subscribers | embedded | [Core Concepts](Core-Concepts) |
| Repository lifecycle (constructor → `close()`) | embedded | [Core Concepts](Core-Concepts) |
| Aggregate reference resolution | embedded | [Core Concepts](Core-Concepts) |
| Optimistic-lock conflict recovery | embedded | [SQL Persistence](SQL-Persistence) |
| Query planner strategy selection | embedded | [Query DSL](Query-DSL) |
| Cross-aggregate saga with compensation | embedded | [Transactional Boundaries](Transactional-Boundaries) |
| Projection map architecture | embedded | [Projection Maps](Projection-Maps) |
| Junction-table layout | embedded | [SQL Schema & Relationships](SQL-Schema-and-Relationships) |

New to LIRP? Start at [Home](Home), then [Core Concepts](Core-Concepts). Unsure of a term? See the [Glossary](Glossary).

---

See also: [Core Concepts](Core-Concepts) · [Persistence](Persistence) · [Glossary](Glossary)
