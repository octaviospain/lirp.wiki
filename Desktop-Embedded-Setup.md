# Desktop & Embedded Setup

SQLite is supported as a fourth dialect alongside PostgreSQL, MySQL, and MariaDB. Use it for desktop apps, embedded scenarios, single-process CLI tools, or test ergonomics where shipping a client/server database is overkill. For server-side multi-tenant deployments, prefer one of the client/server dialects.

This page covers the SQLite-specific wiring: driver dependency, factory selection, the curated PRAGMA bundle, and the `:memory:` footgun. For the general build paths (Gradle plugin, manual KSP configuration, Maven), see the cross-link at the bottom of the page.

---

## Driver dependency

Add the SQLite JDBC driver to your runtime classpath alongside `lirp-sql`. The driver is **not** transitively bundled — every dialect is opt-in.

### Gradle (Kotlin DSL)

```kotlin
// build.gradle.kts
dependencies {
    implementation("net.transgressoft:lirp-sql:<version>")
    runtimeOnly("org.xerial:sqlite-jdbc:3.53.0.0")
}
```

### Gradle (Groovy DSL)

```groovy
// build.gradle
dependencies {
    implementation 'net.transgressoft:lirp-sql:<version>'
    runtimeOnly 'org.xerial:sqlite-jdbc:3.53.0.0'
}
```

### Maven

```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.53.0.0</version>
    <scope>runtime</scope>
</dependency>
```

---

## Choosing a factory

![SQLite factory selection](./images/sqlite-factory.svg)

`SqliteRepository` exposes two factory methods. Pick by lifecycle, not by performance — the file-backed path is the production envelope; `:memory:` exists for tests and scratch state.

| Factory | When to use |
|---------|-------------|
| `SqliteRepository.fileBacked(path, tableDef)` | Production desktop apps, embedded persistence, single-process CLI tools. Data must survive restart; single-writer multi-reader is acceptable under WAL. |
| `SqliteRepository.inMemory(tableDef)` | Unit and integration tests, throwaway in-process state, scratch buffers. Pinned to a single connection — see the footgun callout below. |

Both factories return `SqlRepository<K, R>` and participate in registries identically to PostgreSQL/MySQL/MariaDB instances. The only consumer-facing knob is `loadOnInit: Boolean = true`; pool size, schema, and PRAGMA contents are intentionally not exposed.

If you need a custom Hikari configuration (different pool size, listener hooks, custom metric registry), build your own `DataSource` and pass it to the standard `SqlRepository(dataSource, tableDef, ...)` constructor.

---

## PRAGMA bundle

Both factories apply this bundle on every connection — the PRAGMAs are encoded as JDBC URL query parameters, which `sqlite-jdbc` parses before the connection is opened, so the bundle is applied reliably regardless of how Hikari manages the pool.

- `PRAGMA foreign_keys = ON` — enforces `REFERENCES … ON DELETE …` constraints. SQLite ships with foreign key enforcement OFF; without this PRAGMA, FK clauses are silent suggestions and orphan rows are accepted without error.
- `PRAGMA journal_mode = WAL` — enables concurrent reads alongside a writer (latches at the file level on first write).
- `PRAGMA busy_timeout = 5000` — writers wait up to 5 seconds for SQLite's writer lock instead of immediately returning `SQLITE_BUSY`. Absorbs contention under realistic concurrent load.
- `PRAGMA synchronous = NORMAL` — pairs with WAL per the SQLite documentation's explicit recommendation; trades a tiny power-loss durability window for substantial write throughput.

The bundle is curated and locked: you cannot opt individual PRAGMAs out. If you need a different configuration, construct your own `DataSource` directly.

---

## Kotlin example

```kotlin
import net.transgressoft.lirp.persistence.sql.SqliteRepository
import java.nio.file.Path

val repo = SqliteRepository.fileBacked(Path.of("./app.db"), TrackTableDef)
// Use the registry as you would with any other SQL dialect.
repo.add(Track(id = 1L, title = "Time", durationMs = 423_000))
```

For tests:

```kotlin
import net.transgressoft.lirp.persistence.sql.SqliteRepository

val repo = SqliteRepository.inMemory(TrackTableDef)
// Fresh empty database; no file on disk; closes when the repository closes.
```

---

## Java example

```java
import net.transgressoft.lirp.persistence.sql.SqliteRepository;
import net.transgressoft.lirp.persistence.sql.SqlRepository;
import java.nio.file.Path;

SqlRepository<Long, Track> repo = SqliteRepository.fileBacked(
    Path.of("./app.db"), TrackTableDef.INSTANCE);
```

The `loadOnInit` parameter defaults to `true` and is exposed via `@JvmOverloads`, so the two-argument form is available to Java callers without further wiring.

---

## :memory: footgun

Each `:memory:` connection in the xerial driver is an independent private database. `SqliteRepository.inMemory()` pins `maximumPoolSize = 1` to mitigate this — **do not** wrap a `:memory:` URL in a custom multi-connection HikariCP pool. A second connection will see a brand-new empty database; schema vanishes; data is silently lost.

This applies regardless of the PRAGMA bundle: WAL mode is also a no-op on `:memory:` (SQLite ignores `journal_mode = WAL` for in-memory databases). The single-connection pin is the only safe configuration for `:memory:` use, which is why the factory locks it.

If you need shared in-memory state across connections, use a tempfile-backed database via `SqliteRepository.fileBacked(Files.createTempFile(...))` instead.

---

## WAL mode is per-database

`journal_mode = WAL` is a database-wide setting that latches into the file header on first write. Once latched, all connections — including future ones opened by other processes — open the file in WAL mode. Per-connection re-application is a harmless no-op that returns `wal`.

This means: setting WAL once is enough to keep it active. It also means: if a different tool opens the file with an explicit `journal_mode = DELETE`, the change persists at the file level. The PRAGMA bundle reasserts WAL on every connection LIRP opens, so external regressions self-heal as soon as LIRP's pool acquires a connection.

---

## See also

- [Consuming LIRP](Consuming-LIRP) — general build paths, plugin vs manual KSP, Maven setup, and the compatibility matrix.
- [SQL Persistence](SQL-Persistence) — repository semantics, write-batching, and runtime model shared across all four dialects.
- [Transactional Boundaries](Transactional-Boundaries) — write-batching debounce window and `@Version` optimistic locking.
