# Performance Benchmarks

**Date:** 2026-04-14
**Configuration:** 2 warmup iterations, 3 measurement iterations, 1 fork (per JMH recommendation for initial profiling runs)

---

## Environment

| Attribute         | Value                                                       |
|-------------------|-------------------------------------------------------------|
| JVM               | OpenJDK 21.0.10 (build 21.0.10+7, mixed mode, sharing)     |
| OS                | Linux 6.19.11-arch1-1 (Arch Linux) x86_64                  |
| CPU               | 13th Gen Intel Core i7-13700                                |
| RAM               | 62 GB                                                       |
| Database          | H2 2.4.240 (in-memory, per-trial isolated)                  |
| JMH               | 1.37                                                        |
| JVM args          | `--add-opens` for JOL reflection access                     |

---

## Section 1 — Repository Microbenchmarks

### 1.1 VolatileRepository — add() Throughput

`VolatileRepository` uses `ConcurrentHashMap` for in-memory storage. Add throughput is effectively constant across entity counts, showing that the hash map overhead does not grow with collection size.

| Entity Count | add() ops/s |
|-------------|-------------|
| 100         | 267,050     |
| 1,000       | 242,882     |
| 10,000      | 271,877     |
| 50,000      | 271,234     |

### 1.2 VolatileRepository — findById() Latency (ns/op)

| Entity Count | Mean  | p50  | p95  | p99  |
|-------------|-------|------|------|------|
| 100         | 27 ns | 25   | 27   | 30   |
| 1,000       | 31 ns | 27   | 35   | 53   |
| 10,000      | 32 ns | 27   | 38   | 51   |
| 50,000      | 31 ns | 27   | 31   | 54   |

`findById` uses `ConcurrentHashMap.get` — O(1) with no performance degradation at higher entity counts.

### 1.3 SqlRepository — add() Throughput

`SqlRepository` stores entities in-memory immediately on `add()`. SQL writes are batched via the debounce pipeline (100 ms window). The add() throughput reflects in-memory enqueue time.

| Entity Count | add() ops/s |
|-------------|-------------|
| 100         | 92,579      |
| 1,000       | 89,716      |
| 10,000      | 92,151      |
| 50,000      | 95,293      |

### 1.4 SqlRepository — findById() Latency (ns/op)

| Entity Count | Mean  | p50  | p95  | p99  |
|-------------|-------|------|------|------|
| 100         | 32 ns | 27   | 39   | 47   |
| 1,000       | 32 ns | 27   | 31   | 51   |
| 10,000      | 40 ns | 27   | 31   | 95   |
| 50,000      | 31 ns | 28   | 31   | 46   |

### 1.5 SqlRepository — findByLabel() Latency (SQL WHERE lookup, ns/op)

This measures a direct SQL WHERE clause column lookup, which involves a full table scan in H2 without a secondary index. Note: lirp's `@Indexed` secondary indexes are O(1) in-memory lookups; this SQL path is used only in the benchmark because KSP-generated index accessors are unavailable in the benchmark module.

| Entity Count | Mean        | p50         | p95         | p99         |
|-------------|-------------|-------------|-------------|-------------|
| 100         | 15,234 ns   | 14,912      | 16,368      | 21,056      |
| 1,000       | 43,022 ns   | 41,856      | 46,016      | 60,800      |
| 10,000      | 363,264 ns  | 353,792     | 395,776     | 539,136     |
| 50,000      | 2,203,415 ns | 2,174,976  | 2,427,699   | 2,884,485   |

### 1.6 SqlRepository — mutationFlush Latency (µs/op)

`mutationFlush` measures: mutate one entity property + call `close()` (which triggers a synchronous batch flush to H2). This includes the full SQL write cost for all entities in the repository.

| Entity Count | Mean          | p50           | p95           | p99           |
|-------------|---------------|---------------|---------------|---------------|
| 100         | 778 µs        | 759           | 1,024         | 1,295         |
| 1,000       | 6,952 µs      | 7,111         | 8,289         | 9,415         |
| 10,000      | 71,268 µs     | 63,767        | 122,814       | 134,480       |
| 50,000      | 333,066 µs    | 313,000       | 431,489       | 431,489       |

### 1.7 JsonFileRepository — add() Throughput

| Entity Count | add() ops/s |
|-------------|-------------|
| 100         | 95,762      |
| 1,000       | 91,676      |
| 10,000      | 97,720      |
| 50,000      | 93,830      |

### 1.8 JsonFileRepository — mutationFlush Latency (µs/op)

`mutationFlush` measures: mutate one entity property + call `close()` (synchronous JSON file write). Full serialization and file I/O cost included.

| Entity Count | Mean       | p50        | p95        | p99        |
|-------------|------------|------------|------------|------------|
| 100         | 756 µs     | 735        | 932        | 1,542      |
| 1,000       | 7,398 µs   | 7,487      | 8,950      | 10,554     |
| 10,000      | 68,024 µs  | 66,978     | 85,538     | 89,784     |
| 50,000      | 351,955 µs | 341,049    | 462,422    | 462,422    |

### 1.9 CollapseBenchmark — Throughput (ops/s)

The collapse algorithm eliminates redundant `PendingOp` entries before SQL/JSON flush (`Insert+Update→Insert`, `Insert+Delete→no-op`, multiple `Update→single Update`).

| Entity Count | collapseOps ops/s |
|-------------|-------------------|
| 100         | 559,587           |
| 1,000       | 60,901            |
| 10,000      | 5,477             |
| 50,000      | 990               |

### 1.10 Initialization Time (ms, SingleShotTime)

Cold-start initialization — from constructor to all entities loaded and indexed in memory.

| Entity Count | VolatileRepository | SqlRepository | JsonFileRepository |
|-------------|-------------------|---------------|-------------------|
| 100         | 2.93 ms           | 5.47 ms       | 5.22 ms           |
| 1,000       | 12.00 ms          | 32.96 ms      | 24.29 ms          |
| 10,000      | 41.22 ms          | 81.31 ms      | 107.82 ms         |
| 50,000      | 212.45 ms         | 397.24 ms     | 407.72 ms         |

---

## Section 2 — Comparative Benchmarks

### 2.1 SqlRepository vs Direct JetBrains Exposed

Both sides use separate H2 in-memory databases. The lirp side uses the debounce pipeline; the Exposed side executes direct transactions.

**add() Throughput (ops/s):**

| Entity Count | SqlRepository | Direct Exposed | Overhead |
|-------------|---------------|----------------|----------|
| 100         | 94,869        | 66,976         | SqlRepo is ~42% faster (in-memory enqueue vs immediate transaction) |
| 1,000       | 86,498        | 69,779         | SqlRepo is ~24% faster |
| 10,000      | 85,693        | N/A (incomplete) | — |
| 50,000      | 82,675        | N/A (incomplete) | — |

> Note: Direct Exposed `add()` at 10K/50K entity counts did not complete within the benchmark window (H2 transaction overhead at scale). SqlRepository's in-memory enqueue model outperforms direct Exposed for add() because SQL writes are deferred.

**findById() Latency (ns/op, p50):**

| Entity Count | SqlRepository | Direct Exposed |
|-------------|---------------|----------------|
| 100         | 27 ns         | 13,040 ns      |
| 1,000       | 27 ns         | 15,456 ns      |
| 10,000      | 27 ns         | 12,880 ns      |
| 50,000      | 27 ns         | 12,832 ns      |

SqlRepository `findById` reads from the in-memory `ConcurrentHashMap` (O(1)). Direct Exposed `findById` executes a SQL `SELECT WHERE id = ?` per call — ~480x slower at p50.

### 2.2 SqlRepository vs Hibernate JPA

**add() Throughput (ops/s):**

| Entity Count | SqlRepository | JPA/Hibernate | Ratio     |
|-------------|---------------|---------------|-----------|
| 100         | 86,244        | 1,441         | ~60x faster |
| 1,000       | 85,486        | 1,170         | ~73x faster |
| 10,000      | 85,921        | 915           | ~94x faster |
| 50,000      | 84,360        | 237           | ~356x faster |

JPA `add()` commits a transaction per call via Hibernate `EntityManager.persist()` + `flush()`. SqlRepository enqueues in-memory and batches SQL writes — this is the fundamental architectural difference.

**findById() Latency (ns/op, p50):**

| Entity Count | SqlRepository | JPA/Hibernate |
|-------------|---------------|---------------|
| 100         | 26 ns         | 973 ns        |
| 1,000       | 27 ns         | 1,023 ns      |
| 10,000      | 27 ns         | 991 ns        |
| 50,000      | 29 ns         | 1,024 ns      |

JPA `findById` uses Hibernate first-level cache (L1 cache) after initial load — p50 ~1,000 ns vs SqlRepository's in-memory hash map at ~27 ns (~37x faster).

### 2.3 JsonFileRepository vs Raw kotlinx.serialization

**add() Latency (µs/op, p50):**

| Entity Count | JsonFileRepository | Raw Serialization |
|-------------|-------------------|-------------------|
| 100         | 9.7 µs            | 19.5 µs           |
| 1,000       | 10.1 µs           | 193.8 µs          |
| 10,000      | 10.2 µs           | 1,863.7 µs        |
| 50,000      | 10.5 µs           | 14,065.7 µs       |

`jsonRepoAdd` enqueues the entity in-memory (no file I/O during add). Raw serialization re-encodes and rewrites the entire JSON file on every add call — this grows linearly with entity count. At 50K entities, raw serialization is ~1,340x slower per add.

**mutationFlush Latency (µs/op, p50):**

| Entity Count | JsonFileRepository | Raw Serialization |
|-------------|-------------------|-------------------|
| 100         | 0.375 µs          | 19.0 µs           |
| 1,000       | 0.427 µs          | 196.6 µs          |
| 10,000      | 0.365 µs          | 1,959.9 µs        |
| 50,000      | 0.453 µs          | 15,564.8 µs       |

`jsonRepoMutationFlush` mutates one entity's property in memory and returns (the debounce timer handles the write asynchronously — no `close()` called here). Raw serialization always writes the full file. JsonFileRepository mutation latency is sub-microsecond; the file write cost is amortized across many mutations via the debounce pipeline.

---

## Section 3 — Memory Profiling

### 3.1 Peak Memory During Initialization (ms, SingleShotTime)

These measurements use `Runtime.getRuntime().totalMemory() - freeMemory()` delta between before and after loading all entities. The metric is the JMH iteration time (ms) which includes GC pressure; actual heap bytes allocated depend on subscriber count and entity size.

| Entity Count | 0 Subscribers | 1 Subscriber | 5 Subscribers | 10 Subscribers |
|-------------|--------------|--------------|---------------|----------------|
| 100         | 21.79 ms     | 35.08 ms     | 26.25 ms      | 28.68 ms       |
| 1,000       | 36.91 ms     | 29.61 ms     | 30.79 ms      | 30.85 ms       |
| 10,000      | 71.74 ms     | 81.95 ms     | 76.14 ms      | 72.13 ms       |
| 50,000      | 211.29 ms    | 205.32 ms    | 241.09 ms     | 229.02 ms      |

### 3.2 Heap Per Entity (JOL)

`MemoryProfilingBenchmark.heapPerEntityWithSubscribers` uses JOL `GraphLayout.parseInstance` to measure total reachable heap size of a single `BenchmarkEntity` with varying subscriber counts. The reported metric is JMH iteration time (ms); the actual heap bytes per entity are printed to stdout during the benchmark run and vary by subscriber count due to `FlowEventPublisher` and `SharedFlow` allocation.

Key observations from the benchmark design:
- With 0 subscribers, the entity publisher is never initialized (lazy init) — only the entity object itself and its backing field values are allocated
- With 1+ subscribers, `FlowEventPublisher` and its `SharedFlow` buffer are allocated on first subscription
- Additional subscribers add a `Job` entry per subscription but share the same `SharedFlow`

### 3.3 Dataset Size Recommendations

Based on the measured initialization times and throughput characteristics:

| Repository Type    | Practical Sweet Spot | Upper Bound   | Notes |
|-------------------|---------------------|---------------|-------|
| VolatileRepository | Up to 50K entities  | ~500K entities | Pure in-memory; limited by heap only |
| SqlRepository      | Up to 10K entities  | ~100K entities | Init time grows with row count and table scan |
| JsonFileRepository | Up to 10K entities  | ~50K entities  | Full-file rewrite on each flush; 50K = ~400ms flush |

For applications exceeding these bounds, consider SQL-level pagination or streaming — lirp is designed for bounded-context working sets that fit comfortably in heap.

---

## Section 4 — How to Run

Run all benchmarks (full production configuration: 5 warmup, 10 measurement, 1 fork):

```bash
gradle :lirp-benchmark:jmh
```

Run a specific benchmark class:

```bash
gradle :lirp-benchmark:jmh -Pjmh.includes='VolatileRepoBenchmark'
```

Run with reduced iterations for quick profiling:

```bash
gradle :lirp-benchmark:jmh -Pjmh.warmupIterations=2 -Pjmh.iterations=3 -Pjmh.fork=1
```

Results are saved to `lirp-benchmark/build/reports/jmh/results.json`.

> The benchmark module is **never published to Maven Central** and is **excluded from CI**. It is a local development tool only.
