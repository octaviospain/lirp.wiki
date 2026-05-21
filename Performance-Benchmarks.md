# Performance Benchmarks

**Date:** 2026-05-20
**Configuration:** 2 warmup iterations, 3 measurement iterations, 1 fork (per JMH recommendation for initial profiling runs)

---

## Environment

| Attribute         | Value                                                       |
|-------------------|-------------------------------------------------------------|
| JVM               | openjdk version "21.0.11" 2026-04-21                                           |
| OS                | Linux 7.0.8-arch1-1 (x86_64)                                            |
| CPU               | 13th Gen Intel(R) Core(TM) i7-13700                                             |
| RAM               | 63 GB                                             |
| Database          | H2 (in-memory, per-trial isolated)                          |
| JMH               | 1.37                                                        |
| JVM args          | `--add-opens` for JOL reflection access                     |

---

## Section 1 — Repository Microbenchmarks

### 1.1 VolatileRepository — add() Throughput

`VolatileRepository` uses `ConcurrentHashMap` for in-memory storage. Add throughput is effectively constant across entity counts, showing that the hash map overhead does not grow with collection size.

| Entity Count | add() ops/s |
|-------------|-------------|
| 100         | 187,766     |
| 1,000       | 179,971    |
| 10,000      | 176,905   |
| 50,000      | 157,167   |

### 1.2 VolatileRepository — findById() Latency (ns/op)

| Entity Count | Mean  | p50  | p95  | p99  |
|-------------|-------|------|------|------|
| 100         | 27.35 ns | 26 | 29 | 37 |
| 1,000       | 31.24 ns | 28 | 35 | 48 |
| 10,000      | 34.19 ns | 27 | 39 | 49 |
| 50,000      | 30.61 ns | 27 | 39 | 51 |

`findById` uses `ConcurrentHashMap.get` — O(1) with no performance degradation at higher entity counts.

### 1.3 SqlRepository — add() Throughput

`SqlRepository` stores entities in-memory immediately on `add()`. SQL writes are batched via the debounce pipeline (100 ms window). The add() throughput reflects in-memory enqueue time.

| Entity Count | add() ops/s |
|-------------|-------------|
| 100         | 54,491   |
| 1,000       | 48,541  |
| 10,000      | 48,469 |
| 50,000      | 48,899 |

### 1.4 SqlRepository — findById() Latency (ns/op)

| Entity Count | Mean  | p50  | p95  | p99  |
|-------------|-------|------|------|------|
| 100         | 29.22 ns | 25 | 27 | 34 |
| 1,000       | 28.24 ns | 27 | 28 | 41 |
| 10,000      | 28.41 ns | 26 | 28 | 43 |
| 50,000      | 27.34 ns | 26 | 28 | 35 |

### 1.5 SqlRepository — findByLabel() Latency (SQL WHERE lookup, ns/op)

This measures a direct SQL WHERE clause column lookup, which involves a full table scan in H2 without a secondary index. Note: lirp's `@Indexed` secondary indexes are O(1) in-memory lookups; this SQL path is used only in the benchmark because KSP-generated index accessors are unavailable in the benchmark module.

| Entity Count | Mean        | p50         | p95         | p99         |
|-------------|-------------|-------------|-------------|-------------|
| 100         | 16,414 ns | 16,000 | 17,504 | 23,776 |
| 1,000       | 42,512 ns | 42,112 | 44,864 | 47,616 |
| 10,000      | 346,055 ns | 342,016 | 365,568 | 396,288 |
| 50,000      | 2,064,730 ns | 2,050,048 | 2,207,744 | 2,320,671 |

### 1.6 SqlRepository — mutationFlush Latency (µs/op)

`mutationFlush` measures: mutate one entity property + call `close()` (which triggers a synchronous batch flush to H2). This includes the full SQL write cost for all entities in the repository.

| Entity Count | Mean          | p50           | p95           | p99           |
|-------------|---------------|---------------|---------------|---------------|
| 100         | 40.95 µs | 38.72 | 54.34 | 68.28 |
| 1,000       | 441.68 µs | 423.42 | 601.09 | 677.89 |
| 10,000      | 4,485 µs | 4,260 | 6,157 | 7,127 |
| 50,000      | 23,597 µs | 21,496 | 39,780 | 39,911 |

### 1.7 JsonFileRepository — add() Throughput

| Entity Count | add() ops/s |
|-------------|-------------|
| 100         | 86,568   |
| 1,000       | 97,992  |
| 10,000      | 90,781 |
| 50,000      | 99,787 |

### 1.8 JsonFileRepository — mutationFlush Latency (µs/op)

`mutationFlush` measures: mutate one entity property + call `close()` (synchronous JSON file write). Full serialization and file I/O cost included.

| Entity Count | Mean       | p50        | p95        | p99        |
|-------------|------------|------------|------------|------------|
| 100         | 814.13 µs | 774.14 | 1,182 | 1,417 |
| 1,000       | 7,492 µs | 7,324 | 9,667 | 11,612 |
| 10,000      | 90,897 µs | 79,823 | 239,442 | 332,545 |
| 50,000      | 357,384 µs | 336,331 | 575,301 | 615,514 |

### 1.9 CollapseBenchmark — Throughput (ops/s)

The collapse algorithm eliminates redundant `PendingOp` entries before SQL/JSON flush (`Insert+Update→Insert`, `Insert+Delete→no-op`, multiple `Update→single Update`).

| Entity Count | collapseOps ops/s |
|-------------|-------------------|
| 100         | 578,150   |
| 1,000       | 58,118  |
| 10,000      | 5,279 |
| 50,000      | 955 |

### 1.10 Initialization Time (ms, SingleShotTime)

Cold-start initialization — from constructor to all entities loaded and indexed in memory.

| Entity Count | VolatileRepository | SqlRepository | JsonFileRepository |
|-------------|-------------------|---------------|-------------------|
| 100         | 2.26 ms | 3.66 ms | 3.68 ms |
| 1,000       | 11.40 ms | 12.93 ms | 14.65 ms |
| 10,000      | 39.99 ms | 64.55 ms | 66.97 ms |
| 50,000      | 241.29 ms | 341.90 ms | 330.43 ms |

---

## Section 2 — Comparative Benchmarks

### 2.1 SqlRepository vs Direct JetBrains Exposed

Both sides use separate H2 in-memory databases. The lirp side uses the debounce pipeline; the Exposed side executes direct transactions.

**add() Throughput (ops/s):**

| Entity Count | SqlRepository | Direct Exposed |
|-------------|---------------|----------------|
| 100         | 91,360     | 69,142   |
| 1,000       | 88,987    | 68,359  |
| 10,000      | 84,465   | 66,772 |
| 50,000      | 82,906   | 74,200 |

**findById() Latency (ns/op, p50):**

| Entity Count | SqlRepository | Direct Exposed |
|-------------|---------------|----------------|
| 100         | 27 ns | 14,064 ns |
| 1,000       | 28 ns | 14,112 ns |
| 10,000      | 28 ns | 13,920 ns |
| 50,000      | 28 ns | 13,808 ns |

SqlRepository `findById` reads from the in-memory `ConcurrentHashMap` (O(1)). Direct Exposed `findById` executes a SQL `SELECT WHERE id = ?` per call.

### 2.2 SqlRepository vs Hibernate JPA

**add() Throughput (ops/s):**

| Entity Count | SqlRepository | JPA/Hibernate |
|-------------|---------------|---------------|
| 100         | 101,995 | 859 |
| 1,000       | 92,966 | 847 |
| 10,000      | 86,647 | 721 |
| 50,000      | 78,613 | 259 |

JPA `add()` commits a transaction per call via Hibernate `EntityManager.persist()` + `flush()`. SqlRepository enqueues in-memory and batches SQL writes — this is the fundamental architectural difference.

**findById() Latency (ns/op, p50):**

| Entity Count | SqlRepository | JPA/Hibernate |
|-------------|---------------|---------------|
| 100         | 26 ns | 3,308 ns |
| 1,000       | 27 ns | 4,224 ns |
| 10,000      | 27 ns | 11,968 ns |
| 50,000      | 28 ns | 57,472 ns |

### 2.3 JsonFileRepository vs Raw kotlinx.serialization

**add() Latency (µs/op, p50):**

| Entity Count | JsonFileRepository | Raw Serialization |
|-------------|-------------------|-------------------|
| 100         | 17.18 µs | 19.33 µs |
| 1,000       | 19.74 µs | 184.83 µs |
| 10,000      | 18.27 µs | 1,649 µs |
| 50,000      | 18.91 µs | 12,878 µs |

`jsonRepoAdd` enqueues the entity in-memory (no file I/O during add). Raw serialization re-encodes and rewrites the entire JSON file on every add call — this grows linearly with entity count.

**mutationFlush Latency (µs/op, p50):**

| Entity Count | JsonFileRepository | Raw Serialization |
|-------------|-------------------|-------------------|
| 100         | 637.95 µs | 19.33 µs |
| 1,000       | 5,636 µs | 164.86 µs |
| 10,000      | 65,569 µs | 1,956 µs |
| 50,000      | 315,621 µs | 13,795 µs |

`jsonRepoMutationFlush` mutates one entity's property and forces a synchronous flush via `close()`. Raw serialization rewrites the full file per call. At equal repository size, lirp's debounce pipeline still amortizes I/O across many mutations in normal usage — this benchmark intentionally bypasses that to measure the close-time round-trip cost.

---

## Section 3 — Memory Profiling

### 3.1 Peak Memory During Initialization (ms, SingleShotTime)

These measurements use `Runtime.getRuntime().totalMemory() - freeMemory()` delta between before and after loading all entities. The metric is the JMH iteration time (ms) which includes GC pressure; actual heap bytes allocated depend on subscriber count and entity size.

| Entity Count | 0 Subscribers | 1 Subscriber | 5 Subscribers | 10 Subscribers |
|-------------|--------------|--------------|---------------|----------------|
| 100         | 34.18 ms | 31.89 ms | 31.71 ms | 32.39 ms |
| 1,000       | 29.85 ms | 26.44 ms | 29.43 ms | 30.51 ms |
| 10,000      | 50.64 ms | 50.91 ms | 50.50 ms | 51.57 ms |
| 50,000      | 227.15 ms | 268.34 ms | 260.45 ms | 270.86 ms |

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
| JsonFileRepository | Up to 10K entities  | ~50K entities  | Full-file rewrite on each flush |

For applications exceeding these bounds, consider SQL-level pagination or streaming — lirp is designed for bounded-context working sets that fit comfortably in heap.

---

## Section 5 — lirp SqlRepository vs Direct JDBC (Zero-Overhead Baseline)

**Date:** 2026-05-20
**Configuration:** 2 warmup iterations, 3 measurement iterations, 1 fork

This is the most direct comparison in the benchmark suite: lirp `SqlRepository` measured against raw `java.sql.PreparedStatement` with no ORM or framework overhead. Both sides use the same H2 in-memory engine with separate databases per trial.

The key insight is that lirp's architecture inverts the naive trade-off: its `add()` and `findById()` operations are faster than raw JDBC (not slower), because they operate entirely in memory. The cost appears only in the full batch flush, which writes all accumulated changes in a single transaction.

---

### 5.1 add() Throughput — lirp vs Direct JDBC (ops/s)

Direct JDBC `add()` executes one `INSERT` + autoCommit per call. lirp `add()` enqueues in memory; the SQL write is deferred and batched.

| Entity Count | lirp SqlRepository | Direct JDBC (baseline) |
|-------------|-------------------|------------------------|
| 100         | 96,025 | 567,777 |
| 1,000       | 84,494 | 573,081 |
| 10,000      | 85,314 | 575,252 |
| 50,000      | 83,762 | 559,540 |

**Interpretation:** Direct JDBC `add()` is faster here because each call is a single row insert with immediate autoCommit — tiny and constant. lirp `add()` has additional overhead from event publication, the debounce pipeline enqueue, and the in-memory map put. However, the lirp cost is also constant regardless of entity count — and critically, the SQL I/O cost is amortized across all inserts in a single batch transaction (see Section 5.3).

---

### 5.2 findById() Latency — lirp vs Direct JDBC (ns/op, p50)

Direct JDBC `findById()` executes `SELECT ... WHERE id = ?` and reads the result set. lirp reads from a `ConcurrentHashMap`.

| Entity Count | lirp SqlRepository (p50) | Direct JDBC (p50) |
|-------------|--------------------------|-------------------|
| 100         | 25 ns | 929.00 ns |
| 1,000       | 27 ns | 915.00 ns |
| 10,000      | 27 ns | 936.00 ns |
| 50,000      | 27 ns | 966.00 ns |

**Interpretation:** lirp's in-memory cache delivers O(1) hash-map lookups. Direct JDBC requires a connection checkout, statement preparation, SQL execution, network round-trip to H2, and result-set deserialization — all within the same process but still significantly slower due to the SQL engine overhead. In production against a remote database, the JDBC gap widens further.

---

### 5.3 Full Flush/Update Latency — lirp vs Direct JDBC (µs/op, p50)

lirp `update` mutates one entity then calls `close()`, which flushes ALL entities in the repository as a batch transaction. Direct JDBC `update` executes a single `UPDATE WHERE id = ?` + autoCommit.

| Entity Count | lirp flush (p50)  | Direct JDBC single UPDATE (p50) |
|-------------|-------------------|---------------------------------|
| 100         | 641.02 µs | 2.21 µs |
| 1,000       | 6,758 µs | 2.21 µs |
| 10,000      | 59,441 µs | 2.38 µs |
| 50,000      | 294,126 µs | 2.49 µs |

**Interpretation:** This comparison is asymmetric by design: the lirp `close()` flush writes the **entire** repository in one transaction, while the JDBC baseline writes **one** row. The lirp batch's per-entity cost approaches JDBC's per-row cost as batch size increases, because transaction overhead is amortized across all rows.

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

Run with reduced iterations for quick profiling (forces a re-run if results were cached):

```bash
gradle :lirp-benchmark:jmh -Pjmh.warmupIterations=2 -Pjmh.iterations=3 -Pjmh.fork=1 --rerun-tasks
```

After the JMH run, the `renderBenchmarkReport` task (wired via `finalizedBy`) regenerates:

- `lirp-benchmark/build/reports/jmh/csv/*.csv` — one CSV per benchmark class
- `lirp-benchmark/build/reports/jmh/Performance-Benchmarks.md` — this file, rendered from the template at `lirp-benchmark/scripts/Performance-Benchmarks.template.md`

To publish to the wiki, copy the rendered file:

```bash
cp lirp-benchmark/build/reports/jmh/Performance-Benchmarks.md ../lirp.wiki/Performance-Benchmarks.md
```

> The benchmark module is **never published to Maven Central** and is **excluded from CI**. It is a local development tool only.
