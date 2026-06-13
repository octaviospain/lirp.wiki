# Performance Benchmarks

**Date:** 2026-06-13
**Configuration:** 2 warmup iterations, 3 measurement iterations, 1 fork (per JMH recommendation for initial profiling runs)

---

> **Δ vs prev** compares each table's first data column against the previously published numbers. For throughput (ops/s) higher is better; for latency, memory, and init time lower is better — `(better)`/`(worse)` already account for the metric's direction.

## Environment

| Attribute         | Value                                                       |
|-------------------|-------------------------------------------------------------|
| JVM               | openjdk version "21.0.11" 2026-04-21                                           |
| OS                | Linux 7.0.11-arch1-1 (x86_64)                                            |
| CPU               | 13th Gen Intel(R) Core(TM) i7-13700                                             |
| RAM               | 63 GB                                             |
| Database          | H2 (in-memory, per-trial isolated)                          |
| JMH               | 1.37                                                        |
| JVM args          | `--add-opens` for JOL reflection access                     |

---

## Section 1 — Repository Microbenchmarks

### 1.1 VolatileRepository — add() Throughput

`VolatileRepository` uses `ConcurrentHashMap` for in-memory storage. Add throughput is effectively constant across entity counts, showing that the hash map overhead does not grow with collection size.

| Entity Count | add() ops/s | Δ vs prev |
|-------------|-------------|------------|
| 100         | 570,964     | +204.1% (better) |
| 1,000       | 617,136    | +242.9% (better) |
| 10,000      | 601,103   | +239.8% (better) |
| 50,000      | 616,706   | +292.4% (better) |

### 1.2 VolatileRepository — findById() Latency (ns/op)

| Entity Count | Mean  | p50  | p95  | p99  | Δ vs prev |
|-------------|-------|------|------|------|------------|
| 100         | 27.78 ns | 26 | 36 | 39 | +1.6% (worse) |
| 1,000       | 27.32 ns | 25 | 28 | 40 | -12.5% (better) |
| 10,000      | 26.62 ns | 25 | 27 | 39 | -22.1% (better) |
| 50,000      | 26.28 ns | 24 | 27 | 40 | -14.1% (better) |

`findById` uses `ConcurrentHashMap.get` — O(1) with no performance degradation at higher entity counts.

### 1.3 SqlRepository — add() Throughput

`SqlRepository` stores entities in-memory immediately on `add()`. SQL writes are batched via the debounce pipeline (100 ms window). The add() throughput reflects in-memory enqueue time.

| Entity Count | add() ops/s | Δ vs prev |
|-------------|-------------|------------|
| 100         | 97,533   | +79.0% (better) |
| 1,000       | 87,058  | +79.3% (better) |
| 10,000      | 84,974 | +75.3% (better) |
| 50,000      | 93,983 | +92.2% (better) |

### 1.4 SqlRepository — findById() Latency (ns/op)

| Entity Count | Mean  | p50  | p95  | p99  | Δ vs prev |
|-------------|-------|------|------|------|------------|
| 100         | 25.66 ns | 25 | 26 | 30 | -12.2% (better) |
| 1,000       | 26.63 ns | 24 | 26 | 29 | -5.7% (better) |
| 10,000      | 24.77 ns | 24 | 26 | 29 | -12.8% (better) |
| 50,000      | 24.97 ns | 24 | 26 | 29 | -8.7% (better) |

### 1.5 SqlRepository — findByLabel() Latency (SQL WHERE lookup, ns/op)

This measures a direct SQL WHERE clause column lookup, which involves a full table scan in H2 without a secondary index. Note: lirp's `@Indexed` secondary indexes are O(1) in-memory lookups; this SQL path is used only in the benchmark because KSP-generated index accessors are unavailable in the benchmark module.

| Entity Count | Mean        | p50         | p95         | p99         | Δ vs prev |
|-------------|-------------|-------------|-------------|-------------|------------|
| 100         | 11,416 ns | 11,216 | 11,584 | 14,560 | -30.4% (better) |
| 1,000       | 42,017 ns | 41,600 | 43,968 | 49,600 | -1.2% (better) |
| 10,000      | 387,476 ns | 384,512 | 399,360 | 449,772 | +12.0% (worse) |
| 50,000      | 1,924,165 ns | 1,912,832 | 1,966,080 | 2,223,964 | -6.8% (better) |

### 1.6 SqlRepository — mutationFlush Latency (µs/op)

`mutationFlush` measures: mutate one entity property + call `close()` (which triggers a synchronous batch flush to H2). This includes the full SQL write cost for all entities in the repository.

| Entity Count | Mean          | p50           | p95           | p99           | Δ vs prev |
|-------------|---------------|---------------|---------------|---------------|------------|
| 100         | 47.03 µs | 43.01 | 56.51 | 69.38 | +14.8% (worse) |
| 1,000       | 420.07 µs | 413.70 | 489.78 | 597.79 | -4.9% (better) |
| 10,000      | 3,915 µs | 3,865 | 4,357 | 5,771 | -12.7% (better) |
| 50,000      | 21,253 µs | 20,218 | 28,298 | 28,770 | -9.9% (better) |

### 1.7 JsonFileRepository — add() Throughput

| Entity Count | add() ops/s | Δ vs prev |
|-------------|-------------|------------|
| 100         | 141,290   | +63.2% (better) |
| 1,000       | 149,075  | +52.1% (better) |
| 10,000      | 155,346 | +71.1% (better) |
| 50,000      | 147,535 | +47.8% (better) |

### 1.8 JsonFileRepository — mutationFlush Latency (µs/op)

`mutationFlush` measures: mutate one entity property + call `close()` (synchronous JSON file write). Full serialization and file I/O cost included.

| Entity Count | Mean       | p50        | p95        | p99        | Δ vs prev |
|-------------|------------|------------|------------|------------|------------|
| 100         | 559.51 µs | 555.01 | 590.85 | 667.02 | -31.3% (better) |
| 1,000       | 5,900 µs | 5,849 | 6,341 | 6,824 | -21.2% (better) |
| 10,000      | 60,364 µs | 59,965 | 65,136 | 67,709 | -33.6% (better) |
| 50,000      | 326,164 µs | 314,573 | 384,670 | 406,847 | -8.7% (better) |

### 1.9 CollapseBenchmark — Throughput (ops/s)

The collapse algorithm eliminates redundant `PendingOp` entries before SQL/JSON flush (`Insert+Update→Insert`, `Insert+Delete→no-op`, multiple `Update→single Update`).

| Entity Count | collapseOps ops/s |
|-------------|-------------------|
| 100         | —   |
| 1,000       | —  |
| 10,000      | — |
| 50,000      | — |

### 1.10 Initialization Time (ms, SingleShotTime)

Cold-start initialization — from constructor to all entities loaded and indexed in memory.

| Entity Count | VolatileRepository | SqlRepository | JsonFileRepository | Δ vs prev |
|-------------|-------------------|---------------|-------------------|------------|
| 100         | 1.13 ms | 4.38 ms | 3.42 ms | -50.0% (better) |
| 1,000       | 4.17 ms | 11.31 ms | 15.73 ms | -63.4% (better) |
| 10,000      | 17.28 ms | 54.40 ms | 63.06 ms | -56.8% (better) |
| 50,000      | 73.98 ms | 287.71 ms | 334.36 ms | -69.3% (better) |

---

## Section 2 — Comparative Benchmarks

### 2.1 SqlRepository vs Direct JetBrains Exposed

Both sides use separate H2 in-memory databases. The lirp side uses the debounce pipeline; the Exposed side executes direct transactions.

**add() Throughput (ops/s):**

| Entity Count | SqlRepository | Direct Exposed | Δ vs prev |
|-------------|---------------|----------------|------------|
| 100         | 157,665     | 150,791   | +72.6% (better) |
| 1,000       | 151,223    | 153,840  | +69.9% (better) |
| 10,000      | 150,418   | 159,878 | +78.1% (better) |
| 50,000      | 144,750   | 159,538 | +74.6% (better) |

**findById() Latency (ns/op, p50):**

| Entity Count | SqlRepository | Direct Exposed | Δ vs prev |
|-------------|---------------|----------------|------------|
| 100         | 25 ns | 7,760 ns | -7.4% (better) |
| 1,000       | 24 ns | 7,784 ns | -14.3% (better) |
| 10,000      | 25 ns | 7,160 ns | -10.7% (better) |
| 50,000      | 24 ns | 7,896 ns | -14.3% (better) |

SqlRepository `findById` reads from the in-memory `ConcurrentHashMap` (O(1)). Direct Exposed `findById` executes a SQL `SELECT WHERE id = ?` per call.

### 2.2 SqlRepository vs Hibernate JPA

**add() Throughput (ops/s):**

| Entity Count | SqlRepository | JPA/Hibernate | Δ vs prev |
|-------------|---------------|---------------|------------|
| 100         | 161,936 | 795 | +58.8% (better) |
| 1,000       | 149,811 | 801 | +61.1% (better) |
| 10,000      | 144,829 | 689 | +67.1% (better) |
| 50,000      | 149,127 | 227 | +89.7% (better) |

JPA `add()` commits a transaction per call via Hibernate `EntityManager.persist()` + `flush()`. SqlRepository enqueues in-memory and batches SQL writes — this is the fundamental architectural difference.

**findById() Latency (ns/op, p50):**

| Entity Count | SqlRepository | JPA/Hibernate | Δ vs prev |
|-------------|---------------|---------------|------------|
| 100         | 25 ns | 2,192 ns | -3.8% (better) |
| 1,000       | 24 ns | 3,020 ns | -11.1% (better) |
| 10,000      | 25 ns | 8,784 ns | -7.4% (better) |
| 50,000      | 24 ns | 53,440 ns | -14.3% (better) |

### 2.3 JsonFileRepository vs Raw kotlinx.serialization

**add() Latency (µs/op, p50):**

| Entity Count | JsonFileRepository | Raw Serialization | Δ vs prev |
|-------------|-------------------|-------------------|------------|
| 100         | 9.98 µs | 23.78 µs | -41.9% (better) |
| 1,000       | 9.82 µs | 196.86 µs | -50.3% (better) |
| 10,000      | 10.51 µs | 2,294 µs | -42.5% (better) |
| 50,000      | 10.30 µs | 16,007 µs | -45.5% (better) |

`jsonRepoAdd` enqueues the entity in-memory (no file I/O during add). Raw serialization re-encodes and rewrites the entire JSON file on every add call — this grows linearly with entity count.

**mutationFlush Latency (µs/op, p50):**

| Entity Count | JsonFileRepository | Raw Serialization | Δ vs prev |
|-------------|-------------------|-------------------|------------|
| 100         | 522.24 µs | 27.87 µs | -18.1% (better) |
| 1,000       | 4,973 µs | 250.88 µs | -11.8% (better) |
| 10,000      | 50,463 µs | 2,572 µs | -23.0% (better) |
| 50,000      | 260,571 µs | 16,155 µs | -17.4% (better) |

`jsonRepoMutationFlush` mutates one entity's property and forces a synchronous flush via `close()`. Raw serialization rewrites the full file per call. At equal repository size, lirp's debounce pipeline still amortizes I/O across many mutations in normal usage — this benchmark intentionally bypasses that to measure the close-time round-trip cost.

---

## Section 3 — Memory Profiling

### 3.1 Peak Memory During Initialization (ms, SingleShotTime)

These measurements use `Runtime.getRuntime().totalMemory() - freeMemory()` delta between before and after loading all entities. The metric is the JMH iteration time (ms) which includes GC pressure; actual heap bytes allocated depend on subscriber count and entity size.

| Entity Count | 0 Subscribers | 1 Subscriber | 5 Subscribers | 10 Subscribers | Δ vs prev |
|-------------|--------------|--------------|---------------|----------------|------------|
| 100         | 33.79 ms | 36.01 ms | 34.22 ms | 31.51 ms | -1.1% (better) |
| 1,000       | 31.49 ms | 32.94 ms | 29.92 ms | 30.48 ms | +5.5% (worse) |
| 10,000      | 40.95 ms | 39.56 ms | 32.90 ms | 36.74 ms | -19.1% (better) |
| 50,000      | 105.63 ms | 114.91 ms | 110.77 ms | 110.23 ms | -53.5% (better) |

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

## Section 4 — lirp SqlRepository vs Direct JDBC (Zero-Overhead Baseline)

**Date:** 2026-06-13
**Configuration:** 2 warmup iterations, 3 measurement iterations, 1 fork

This is the most direct comparison in the benchmark suite: lirp `SqlRepository` measured against raw `java.sql.PreparedStatement` with no ORM or framework overhead. Both sides use the same H2 in-memory engine with separate databases per trial.

The key insight is that lirp's architecture inverts the naive trade-off on the read path: `findById()` is faster than raw JDBC because it serves from an in-memory `ConcurrentHashMap`. On the write path, raw JDBC `add()` is faster per call (a single autocommit INSERT is tiny), but lirp amortizes I/O across the full batch flush at `close()` — see Section 4.3.

---

### 4.1 add() Throughput — lirp vs Direct JDBC (ops/s)

Direct JDBC `add()` executes one `INSERT` + autoCommit per call. lirp `add()` enqueues in memory; the SQL write is deferred and batched.

| Entity Count | lirp SqlRepository | Direct JDBC (baseline) | Δ vs prev |
|-------------|-------------------|------------------------|------------|
| 100         | 152,754 | 517,171 | n/a |
| 1,000       | 148,334 | 515,705 | n/a |
| 10,000      | 139,923 | 522,573 | n/a |
| 50,000      | 144,273 | 513,951 | n/a |

**Interpretation:** Direct JDBC `add()` is faster here because each call is a single row insert with immediate autoCommit — tiny and constant. lirp `add()` has additional overhead from event publication, the debounce pipeline enqueue, and the in-memory map put. However, the lirp cost is also constant regardless of entity count — and critically, the SQL I/O cost is amortized across all inserts in a single batch transaction (see Section 4.3).

---

### 4.2 findById() Latency — lirp vs Direct JDBC (ns/op, p50)

Direct JDBC `findById()` executes `SELECT ... WHERE id = ?` and reads the result set. lirp reads from a `ConcurrentHashMap`.

| Entity Count | lirp SqlRepository (p50) | Direct JDBC (p50) | Δ vs prev |
|-------------|--------------------------|-------------------|------------|
| 100         | 25 ns | 956.00 ns | n/a |
| 1,000       | 24 ns | 963.00 ns | n/a |
| 10,000      | 24 ns | 1,008 ns | n/a |
| 50,000      | 24 ns | 983.00 ns | n/a |

**Interpretation:** lirp's in-memory cache delivers O(1) hash-map lookups. Direct JDBC requires a connection checkout, statement preparation, SQL execution, network round-trip to H2, and result-set deserialization — all within the same process but still significantly slower due to the SQL engine overhead. In production against a remote database, the JDBC gap widens further.

---

### 4.3 Full Flush/Update Latency — lirp vs Direct JDBC (µs/op, p50)

lirp `update` mutates one entity then calls `close()`, which flushes ALL entities in the repository as a batch transaction. Direct JDBC `update` executes a single `UPDATE WHERE id = ?` + autoCommit.

| Entity Count | lirp flush (p50)  | Direct JDBC single UPDATE (p50) | Δ vs prev |
|-------------|-------------------|---------------------------------|------------|
| 100         | 514.05 µs | 2.22 µs | n/a |
| 1,000       | 4,678 µs | 2.32 µs | n/a |
| 10,000      | 48,628 µs | 2.40 µs | n/a |
| 50,000      | 253,362 µs | 2.55 µs | n/a |

**Interpretation:** This comparison is asymmetric by design: the lirp `close()` flush writes the **entire** repository in one transaction, while the JDBC baseline writes **one** row. The lirp batch's per-entity cost approaches JDBC's per-row cost as batch size increases, because transaction overhead is amortized across all rows.

---

## Section 5 — How to Run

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

To show how this run compares against the currently published numbers, render with `--baseline`
pointing at the wiki copy before overwriting it. Every numeric table gains a `Δ vs prev` column
labelled `(better)`/`(worse)` according to the metric's direction (throughput higher-is-better;
latency, memory, and init time lower-is-better):

```bash
python3 lirp-benchmark/scripts/render_benchmark_results.py \
  --results lirp-benchmark/build/reports/jmh/results.json \
  --baseline ../lirp.wiki/Performance-Benchmarks.md \
  --out ../lirp.wiki/Performance-Benchmarks.md
```

> The benchmark module is **never published to Maven Central** and is **excluded from CI**. It is a local development tool only.