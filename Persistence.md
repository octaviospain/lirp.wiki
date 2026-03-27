# Persistence

lirp provides both in-memory, JSON file-backed, and SQL-backed repository implementations. All repositories are event publishers: they emit `CrudEvent`s on add/remove. JSON and SQL repositories additionally persist state automatically.

---

## Persistence Class Hierarchy

lirp organizes its persistence types in a clear layered hierarchy:

```
Repository<K, R> (interface, lirp-api)
  └── PersistentRepository<K, R> (interface, lirp-api)
        └── JsonRepository<K, R> (interface, lirp-api)

VolatileRepository<K, R> (class, lirp-core)
  └── PersistentRepositoryBase<K, R> (abstract class, lirp-core)
        ├── JsonFileRepository<K, R> (class, lirp-core)
        └── SqlRepository<K, R> (class, lirp-sql)
```

### PersistentRepository

`PersistentRepository<K, R>` extends `Repository<K, R>` with `Closeable` lifecycle management. It is the type discriminator between volatile (in-memory) and durable repositories — any repository that persists state beyond the JVM lifetime implements this interface.

### PersistentRepositoryBase

`PersistentRepositoryBase<K, R>` is the abstract foundation for all durable backends. It extends `VolatileRepository` and provides:

- **Entity mutation subscriptions:** Automatically subscribes to each entity's mutation events on `add()` and cancels the subscription on `remove()` or `close()`. Subclasses do not need to manage subscriptions themselves.
- **Closed lifecycle guard:** All mutating operations (`add`, `remove`, `removeAll`, `clear`) throw `IllegalStateException` after the repository is closed.
- **Dirty tracking:** An `AtomicBoolean dirty` flag is set to `true` on every mutation. After a successful persistence write, the flag is reset to `false`.
- **`flush()` hook:** Called by the base class after each mutation (and by entity subscriptions on property changes). Subclasses implement this to trigger their specific storage mechanism.

`JsonFileRepository` implements `flush()` to send a signal to its debounced serialization channel. `SqlRepository` performs a synchronous SQL UPDATE in the same hook.

The `close()` in `PersistentRepositoryBase` cancels all entity subscriptions and then calls `super.close()`. Subclasses that need additional cleanup (such as flushing pending writes) should perform that cleanup before calling `super.close()`.

---

## See Also

- **[SQL Persistence](SQL-Persistence)** — Setup, configuration, annotations, CRUD, dialects
- **[JSON Persistence](JSON-Persistence)** — VolatileRepository, JsonFileRepository, debounced writes, reactive primitives

---

**Previous: [DDD & Aggregates](DDD-and-Aggregates) | Next: [SQL Persistence](SQL-Persistence)**
