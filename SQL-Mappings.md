# SQL Mappings

This page is the mapping reference for `lirp-sql`: how Kotlin types become SQL columns. It covers the supported column types, how properties are excluded or deferred, custom `ColumnConverter`s for domain types, `@Embeddable` value objects, `@ElementCollection`, the `@PersistenceCreator` factory redirect, construction-free mapping of entities with non-public constructors, the `@Indexed` secondary-index annotation, and the per-dialect UUID storage contract. For repository construction, CRUD, and lifecycle see [SQL Persistence](SQL-Persistence); for foreign keys and junction tables see [SQL Schema and Relationships](SQL-Schema-and-Relationships).

> On this page:
> - [Supported Column Types](#supported-column-types)
> - [Column exclusion and deferral](#column-exclusion-and-deferral)
> - [Custom column converters](#custom-column-converters)
> - [Default column converters](#default-column-converters)
> - [Embeddable value objects](#embeddable-value-objects)
> - [Element collections](#element-collections)
> - [`@PersistenceCreator`](#persistencecreator)
> - [Construction-free mapping of non-public entities](#construction-free-mapping-of-non-public-entities)
> - [`@Indexed`](#indexed)
> - [UUID storage across dialects](#uuid-storage-across-dialects)
>
> Related pages: [SQL Persistence](SQL-Persistence) · [SQL Schema and Relationships](SQL-Schema-and-Relationships) · [Core Concepts](Core-Concepts)

---

## Supported Column Types

| Kotlin type | ColumnType |
|------------|------------|
| `Int` | `ColumnType.IntType` |
| `Long` | `ColumnType.LongType` |
| `String` (no length) | `ColumnType.TextType` |
| `String` (with `@PersistenceProperty(length = N)`) | `ColumnType.VarcharType(N)` |
| `Boolean` | `ColumnType.BooleanType` |
| `Double` | `ColumnType.DoubleType` |
| `Float` | `ColumnType.FloatType` |
| `java.util.UUID` | `ColumnType.UuidType` |
| `java.time.LocalDate` | `ColumnType.DateType` |
| `java.time.LocalDateTime` | `ColumnType.DateTimeType` |
| `java.math.BigDecimal` | `ColumnType.DecimalType(precision, scale)` |
| Any `enum class` | `ColumnType.EnumType(fqn)` |

Properties with types outside this list either resolve to a [built-in default converter](#default-column-converters) (several common JDK value types — `java.nio.file.Path`, `java.time.Duration`, `java.net.URI`, … — are mapped automatically) or, for any other domain type, are routed through a [custom column converter](#custom-column-converters). A type that matches neither triggers a KSP error at compile time — no silent schema mismatches at runtime.

> Declaring an entity with `UUID` as its ID type, and the trade-offs vs `Int`/`Long`, are covered in [Core Concepts — Entity ID Types](Core-Concepts#entity-id-types).

---

## Column exclusion and deferral

A single eligibility decision determines whether each property becomes a column, shared between the top-level entity scan and the `@Embeddable` leaf scan so both agree on the persisted set. A property is **excluded** when it is:

- annotated `@PersistenceIgnore`;
- annotated `@Transient` — both `kotlin.jvm.Transient` and `kotlinx.serialization.Transient` count, so an entity that mixes lirp persistence annotations with `kotlinx.serialization` (e.g. a JavaFX entity whose `Property` mirrors are `@Transient`) never maps those mirrors as columns;
- an `@ToOneAggregate` or `@ToManyAggregates` reference (persisted as an FK scalar or junction table, not a plain column);
- a `private` backing field, or a computed property with no backing field and no delegate.

Delegate-backed reactive properties (`var x by reactiveProperty(init)`) **are** persisted — the delegate is a backing form, not an exclusion signal.

**Multi-round deferral.** During KSP's multi-round processing a property's type can be an *error type* — not yet resolved because its declaring symbol is still being generated in the same build. Rather than dropping such a property (which would silently omit a column if resolution order is unlucky), the processor returns the entity as *unprocessed* so KSP re-invokes it in a later round once the type resolves. A type that is **still** unresolvable after the final round fails the build with a targeted diagnostic naming the entity, property, and type — never a silently-missing column. This deferral is distinct from intentional exclusion: excluded properties are dropped immediately and silently; unresolved properties are retried.

---

## Custom column converters

When a property's Kotlin type is not directly representable in the table above, declare a `ColumnConverter<D, S>` `object` that maps the entity-facing domain type `D` to a persistence-facing scalar `S`, and reference it from `@PersistenceProperty(converter = …)`. The KSP processor walks the converter's supertype to derive the column shape from `sqlType` and emits symmetric `fromRow` / `toParams` code that routes values through `toSql` / `fromSql`. Implementations are required to be Kotlin `object` declarations so generated code can reference them as singletons without instantiation.

```kotlin
package net.transgressoft.lirp.persistence

interface ColumnConverter<D, S : Any> {
    val sqlType: ColumnType
    fun toSql(value: D): S
    fun fromSql(raw: S): D
}
```

### Worked example

```kotlin
import java.net.URI
import java.nio.file.Path
import java.nio.file.Paths
import java.time.Duration

object PathConverter : ColumnConverter<Path, String> {
    override val sqlType = ColumnType.TextType
    override fun toSql(value: Path): String = value.toUri().toString()
    override fun fromSql(raw: String): Path = Paths.get(URI(raw))
}

object DurationConverter : ColumnConverter<Duration, String> {
    override val sqlType = ColumnType.TextType
    override fun toSql(value: Duration): String = value.toString()      // ISO-8601: "PT10M30S"
    override fun fromSql(raw: String): Duration = Duration.parse(raw)
}

@PersistenceMapping
data class AudioItem(
    override val id: Int,
    @PersistenceProperty(converter = PathConverter::class) val path: Path,
    @PersistenceProperty(converter = PathConverter::class) val backupPath: Path?,   // nullable round-trips end-to-end
    @PersistenceProperty(converter = DurationConverter::class) val length: Duration
) : ReactiveEntityBase<Int, AudioItem>()
```

`SqlRepository<Int, AudioItem>` now reads and writes `Path` and `Duration` values transparently. Nullable converter-routed columns store / restore `null` exactly like any other nullable column.

### Supported `S` types

`S` must resolve to one of the persistence-facing primitives the column-type machinery recognises:

| `S` | Backing `ColumnType` (base, before any hint refinement) |
|-----|---------------------------------------------------------|
| `kotlin.String` | `ColumnType.TextType` |
| `kotlin.Int`, `kotlin.Short`, `kotlin.Byte` | `ColumnType.IntType` |
| `kotlin.Long` | `ColumnType.LongType` |
| `kotlin.Boolean` | `ColumnType.BooleanType` |
| `kotlin.Double`, `kotlin.Float` | `ColumnType.DoubleType` |
| `java.math.BigDecimal` | `ColumnType.DecimalType(p, s)` (precision/scale come from the converter's `sqlType`) |
| `java.util.UUID` | `ColumnType.UuidType` |
| `java.time.LocalDate` | `ColumnType.DateType` |
| `java.time.LocalDateTime` | `ColumnType.DateTimeType` |

An `S` outside this list fails KSP at compile time with the offending FQN and the supported list — no silent runtime `ClassCastException`.

### Hint refinement

`@PersistenceProperty(length = N)`, `precision`, `scale`, and `type` hints **refine** the converter's `sqlType` when the underlying base supports it:

| Base `sqlType` from the converter | Hint set | Resulting column type |
|-----------------------------------|----------|-----------------------|
| `TextType` | `length = N` | `VarcharType(N)` |
| `IntType` / `LongType` / `DoubleType` / `DecimalType(_, _)` | `precision = p`, `scale = s` | `DecimalType(p, s)` (overrides the converter's declared precision/scale, if any) |
| any | `type = "JSONB"` (or any non-empty type hint) | explicit override wins; the converter's `sqlType` is ignored |

Refinements that don't apply to the base (`length` on `IntType`, `precision` on `BooleanType`, etc.) fail KSP with a property-FQN-bearing message — one converter object can serve multiple column shapes without forcing a typed-subclass-per-length pattern, but contradictory hints surface as build errors instead of silent drops.

### Where converters cannot be applied

Converters apply only to scalar `@PersistenceProperty` fields. KSP rejects converters on:

- The primary key column (`override val id` or any column resolved as PK) — domain-typed IDs are out of scope.
- `@Version` columns — optimistic locking requires the canonical numeric scalar type.
- `@ToOneAggregate` single-ref FK scalar columns — the FK column type is dictated by the referenced entity's primary-key type.

Each rejection emits a distinct KSP error naming the offending property FQN.

### KSP-time validation

In addition to the target restrictions above, the processor verifies at compile time that:

- The class referenced by `converter = ...` is a Kotlin `object` (not a regular class, abstract class, sealed parent, or interface).
- The `S` type parameter resolves to one of the primitives listed above.

Both failures surface as `logger.error()` diagnostics that name the converter FQN and the property FQN, so mistakes are caught before any row is read.

### JSON persistence

`ColumnConverter` is currently consumed by the SQL persistence path only. JSON-backed entities (`JsonFileRepository`) continue to rely on `kotlinx.serialization` (`KSerializer<T>`) for non-scalar fields — a converter declared on an entity that is also persisted to JSON will not automatically apply to the JSON round-trip until a consumer-supplied `KSerializer` is provided for the same domain type.

---

## Default column converters

Several common JDK value types are mapped **automatically** — without a `@PersistenceProperty(converter = …)` annotation and without any registration. When a scalar property's declared type matches one of the types below and carries no explicit converter, KSP binds the built-in converter exactly as if you had annotated the property by hand: the same `sqlType` refinement, `fromSql` on read, and `toSql` on write. The converters ship in `lirp-api` (`net.transgressoft.lirp.persistence`) as `object` singletons, so they are on every consumer's compile classpath.

| Kotlin / JDK type | Built-in converter | Stored as |
|-------------------|--------------------|-----------|
| `java.nio.file.Path` | `PathColumnConverter` | `TEXT` (URI form) |
| `java.time.Duration` | `DurationColumnConverter` | `BIGINT` (nanoseconds) |
| `java.time.Instant` | `InstantColumnConverter` | `TEXT` (ISO-8601) |
| `java.time.OffsetDateTime` | `OffsetDateTimeColumnConverter` | `TEXT` (ISO-8601) |
| `java.net.URI` | `UriColumnConverter` | `TEXT` |
| `java.net.URL` | `UrlColumnConverter` | `TEXT` |
| `java.math.BigInteger` | `BigIntegerColumnConverter` | `TEXT` (base-10) |

```kotlin
@PersistenceMapping
data class AudioItem(
    override val id: Int,
    val path: Path,          // → TEXT, via PathColumnConverter
    val length: Duration,    // → BIGINT nanoseconds, via DurationColumnConverter
    val homepage: URI?       // → nullable TEXT, via UriColumnConverter (null preserved)
) : ReactiveEntityBase<Int, AudioItem>() {
    override val uniqueId get() = "$id"
    override fun clone() = copy()
}
```

No converter declaration, no `@PersistenceProperty` — `SqlRepository<Int, AudioItem>` reads and writes these columns transparently.

### Overriding a default

A consumer-supplied converter for the same type **always wins**. Declare `@PersistenceProperty(converter = MyPathConverter::class)` on the property and the built-in is bypassed entirely — the defaults are a zero-config baseline you can opt out of per column.

```kotlin
@PersistenceMapping
data class AudioItem(
    override val id: Int,
    @PersistenceProperty(converter = PlainPathConverter::class) val path: Path   // built-in PathColumnConverter not used here
) : ReactiveEntityBase<Int, AudioItem>()
```

### Hint refinement and embedded leaves

`length` / `precision` / `scale` hints refine a default-converter column exactly as they refine an [explicit converter](#hint-refinement): `@PersistenceProperty(length = 1024) val path: Path` stores the path in `VARCHAR(1024)` instead of `TEXT`.

Default converters also apply to bare scalar **leaves inside an [`@Embeddable`](#embeddable-value-objects)**: `@Embedded val media: Media`, where `Media` has a `Path` field, flattens to a `media_path TEXT` column without any annotation on the leaf.

### Where defaults do not apply

- Like explicit converters, defaults are suppressed on the **primary-key**, **`@Version`**, and **`@ToOneAggregate` FK** columns, whose scalar type is dictated by their role rather than a value mapping.
- Types lirp already maps natively — `LocalDate`, `LocalDateTime`, `UUID`, `BigDecimal` — have **no** built-in converter; they go through the [direct type-inference](#supported-column-types) path instead, so they are intentionally absent from the table above.
- Like all `ColumnConverter`s, the defaults are consumed by the SQL persistence path only — see [JSON persistence](#json-persistence) below.

### Round-trip semantics

- **`Path`** is stored in its URI form (`Path.toUri()`), so absolute paths round-trip across operating systems; a reloaded value equals `Paths.get(original.toUri())` (separators are canonicalised) rather than the original instance.
- **`Duration`** is stored as a nanosecond `BIGINT`, lossless for any duration up to roughly ±292 years and free of the floating-point error a fractional-seconds mapping would introduce.
- **`URL`** reads back through `URI(raw).toURL()` to avoid the deprecated blocking `URL(String)` constructor; compare persisted URLs by their string form, since `URL.equals` triggers host resolution.
- **`Instant`**, **`OffsetDateTime`**, **`URI`**, and **`BigInteger`** round-trip losslessly through their canonical string forms.

---

## Embeddable value objects

Structured value objects that own no identity of their own (`Artist(name, countryCode)`, `Album(title, performer, year, label)`, addresses, monetary amounts, …) can be persisted by **flattening their scalar fields into prefixed columns** of the containing entity's table, following the Hibernate `@Embeddable` / JPA `@Embedded` convention. No junction table, no FK round-trip — just plain columns.

Two annotations drive the feature:

```kotlin
package net.transgressoft.lirp.persistence

@Target(AnnotationTarget.CLASS)
@Retention(AnnotationRetention.BINARY)
annotation class Embeddable

@Target(AnnotationTarget.PROPERTY, AnnotationTarget.VALUE_PARAMETER)
@Retention(AnnotationRetention.BINARY)
annotation class Embedded(val prefix: String = "")
```

`@Embeddable` marks the value-object class; `@Embedded` marks the embedding point on a parent `@PersistenceMapping` entity (or on another `@Embeddable` for recursive nesting).

### Worked example

```kotlin
@Embeddable
data class Artist(val name: String, val countryCode: String)

@Embeddable
data class Label(val name: String, val countryCode: String)

@Embeddable
data class Album(
    val title: String,
    @Embedded val performer: Artist,
    val isCompilation: Boolean,
    val year: Short?,
    @Embedded val label: Label
)

@PersistenceMapping
class CatalogItem(
    override val id: Long,
    var title: String,
    @Embedded val album: Album
) : ReactiveEntityBase<Long, CatalogItem>() {
    override val uniqueId get() = "catalog-$id"
    override fun clone() = CatalogItem(id, title, album)
}
```

KSP generates a `catalog_item` table with the following flattened columns (default prefix derivation: `${propertyNameSnakeCase}_`):

| Column | Source |
|--------|--------|
| `id` | `CatalogItem.id` |
| `title` | `CatalogItem.title` |
| `album_title` | `Album.title` |
| `album_performer_name` | `Album.performer.name` |
| `album_performer_country_code` | `Album.performer.countryCode` |
| `album_is_compilation` | `Album.isCompilation` |
| `album_year` | `Album.year` (nullable) |
| `album_label_name` | `Album.label.name` |
| `album_label_country_code` | `Album.label.countryCode` |

Round-tripping a `CatalogItem` reconstructs the nested `Album` (with its nested `Artist` / `Label`) through positional constructor calls — generated `fromRow` reads each scalar leaf and assembles the value-object tree bottom-up. Equality on `data class`es makes round-trip assertions trivial.

### Default vs explicit prefix

When `@Embedded` is used without arguments, the prefix is the property name in snake_case, with a trailing `_`:

- `@Embedded val albumArtist: Artist` → columns `album_artist_name`, `album_artist_country_code`
- `@Embedded val artist: Artist` → columns `artist_name`, `artist_country_code`

Explicit non-empty prefixes override the default verbatim:

```kotlin
@PersistenceMapping
class Track(
    override val id: Long,
    @Embedded(prefix = "main_") val primary: Artist,         // main_name, main_country_code
    @Embedded(prefix = "feat_") val featured: Artist         // feat_name, feat_country_code
) : ReactiveEntityBase<Long, Track>()
```

Setting `prefix = ""` is equivalent to omitting the argument — the auto-derived prefix is used.

### Body-declared reactive embedded properties

`@Embedded` works with the canonical reactive entity idiom — body-declared reactive properties using the `var ... by reactiveProperty(...)` pattern. This allows embedded value objects to compose seamlessly with LIRP's reactivity model:

```kotlin
@PersistenceMapping
class Album(override val id: Long) : ReactiveEntityBase<Long, Album>() {
    var title: String by reactiveProperty("")
    
    @Embedded
    var artist: Artist by reactiveProperty(Artist("", ""))
    
    override val uniqueId get() = "album-$id"
    override fun clone() = Album(id).also {
        it.title = title
        it.artist = artist
    }
}
```

Body-declared embedded properties behave like scalar reactive properties: mutations emit `MutationEvent`s and are enqueued to the SQL write pipeline. When rows are loaded from the database, the embedded value objects are reconstructed through the property setter without emitting events (loaded-state isolation).

**Constructor parameters remain supported.** Both idioms coexist: constructor `@Embedded val` parameters (immediate availability) and body-declared `@Embedded var` reactive properties (event-emitting mutations) generate the same flattened columns.

Constraints:
- Body-declared `@Embedded` must be a mutable `var` property, **not** a read-only `val`.
- Constructor `@Embedded` parameters accept both `val` and `var`.
- Custom getters/setters are not supported; use plain delegated properties.

### Recursive nesting

`@Embeddable` types can themselves `@Embed` other `@Embeddable` types to arbitrary depth. Prefixes concatenate top-down:

```kotlin
@Embeddable data class Leaf(val value: String)
@Embeddable data class Mid(@Embedded val leaf: Leaf)
@Embeddable data class Top(@Embedded val mid: Mid)

@PersistenceMapping
class ThreeLevel(
    override val id: Long,
    @Embedded val top: Top
) : ReactiveEntityBase<Long, ThreeLevel>()
```

Generates a single column `top_mid_leaf_value`.

### Composition with `@PersistenceProperty(converter = …)`

Scalar leaves inside an `@Embeddable` may carry `@PersistenceProperty(converter = …)`. The converter mechanism (including hint refinement, `S`-type validation, and the `object`-singleton requirement) applies identically to embedded leaves:

```kotlin
@Embeddable
data class Media(
    val name: String,
    @PersistenceProperty(converter = PathConverter::class) val path: Path
)

@PersistenceMapping
class MediaEntity(
    override val id: Long,
    @Embedded val media: Media
) : ReactiveEntityBase<Long, MediaEntity>()
```

Generates `media_name TEXT` and `media_path TEXT` (the `path` column type comes from `PathConverter.sqlType`, prefixed by `media_`).

A leaf whose type matches a [built-in default converter](#default-column-converters) (a bare `Path`, `Duration`, `URI`, …) is auto-bound inside an `@Embeddable` too — no `@PersistenceProperty` annotation on the leaf is required.

### Cross-module usage

`@Embeddable` types can be defined in a separate module or library and used from a `@PersistenceMapping` entity in a different module without any extra configuration. KSP reads the annotations from the compiled class metadata at the embedding site, so cross-module embeddables flatten, nest, and compose with converters the same way same-module ones do.

```kotlin
// In module :domain-types (compiled separately, no KSP processor)
@Embeddable
data class MonetaryAmount(
    val amount: BigDecimal,
    val currency: String,
    @PersistenceIgnore val displayLabel: String? = null   // nullable → safe to ignore
)

// In module :app (depends on :domain-types, has KSP configured)
@PersistenceMapping
data class Order(
    override val id: Int,
    @Embedded val total: MonetaryAmount
) : ReactiveEntityBase<Int, Order>() { /* ... */ }
```

All annotations that work same-module (`@PersistenceIgnore`, `@PersistenceProperty(converter = …)`, recursive `@Embedded`) work identically cross-module.

**`@PersistenceIgnore` on cross-module constructor parameters.** When an `@Embeddable` is compiled in a separate module, KSP sees `@PersistenceIgnore` on the constructor parameter rather than on the synthesized property. This is handled automatically — the annotation is resolved at the embedding site and the field is excluded from the generated table definition.

**Compile-time guard for non-nullable ignored parameters.** `@PersistenceIgnore` on a constructor parameter that is **non-nullable and has no default value** is rejected at compile time:

```kotlin
@Embeddable
data class Bad(
    val name: String,
    @PersistenceIgnore val internalTag: String   // ← KSP error: non-nullable, no default
)

@Embeddable
data class Good(
    val name: String,
    @PersistenceIgnore val internalTag: String? = null   // ← fine: nullable
)
```

The generated `fromRow` reconstructs the embeddable via its constructor, passing `null` for ignored parameters. A non-nullable parameter with no default cannot accept `null`, so KSP rejects it with a clear diagnostic rather than producing code that fails to compile or panics at runtime. Make the parameter nullable or give it a default value.

### Constraints and validation

`@Embeddable` is intentionally constrained for v1. KSP enforces these at compile time:

| Rule | Diagnostic |
|------|-----------|
| `@Embeddable` must be a concrete `data class` with a primary constructor. | `@Embeddable must be a concrete data class` (covers non-`data class` declarations, abstract / sealed / interface / object, and missing primary constructor). |
| `@Embedded` must reference an `@Embeddable` type. | `@Embedded property must reference an @Embeddable type` |
| `@Embedded` must reference a class. | `@Embedded property must reference a class` (rejects type aliases, generic parameters, etc.). |
| `@Embedded` must be a constructor `val`/`var` or a body-declared `var` reactive property. | Body-declared `@Embedded` requires `var x by reactiveProperty(...)` — read-only `val` is rejected. `@Embedded must be on a val/var constructor parameter or a reactive var property (not val)`. |
| Flattened column names must be globally unique within the `@PersistenceMapping` entity table. | `Column name collision: 'X' is produced by multiple properties: …` — the diagnostic prints the full entity-rooted access path for every colliding property (e.g. `home.street` vs `work.street`), checked transitively across all nesting levels. |
| `@PersistenceIgnore` on a non-nullable, no-default constructor parameter inside an `@Embeddable`. | `@PersistenceIgnore on a non-nullable @Embeddable constructor parameter without a default is not supported: …` — make the parameter nullable or add a default value. |

The collision check is the safety net for sibling `@Embedded` properties that share the same value-object type without disambiguating prefixes — use explicit `prefix = "home_"` / `prefix = "work_"` to keep them distinct.

### Out of scope (v1)

These are deferred to follow-up work and are **not** supported:

- **Nullable `@Embedded` value objects** (e.g. `@Embedded val maybe: Address?` with the Hibernate "all flattened columns null ⇒ the embedded is null" convention).
- **`@Indexed` propagation** to flattened columns.
- **Polymorphic `@Embeddable`** via `@DiscriminatorColumn` (`SINGLE_TABLE` strategy).
- A targeted diagnostic for an `@Embeddable` class that is never consumed by any `@Embedded` property.

Scalar leaves *inside* an `@Embeddable` may still be nullable themselves (`val year: Short?` in the worked example) — only the embedded composite is required to be non-null in v1.

### JSON persistence

Like `ColumnConverter`, `@Embeddable` / `@Embedded` is currently consumed by the SQL persistence path only. JSON-backed entities (`JsonFileRepository`) continue to rely on `kotlinx.serialization` — `@Embeddable` `data class`es serialise transparently as nested JSON objects when the parent entity has `@Serializable` applied, so no JSON-side annotation is required.

---

## Element collections

`@ElementCollection` persists a bounded collection of *value elements* — elements that have no
independent identity (unlike `@ToManyAggregates` references, which warrant junction tables and foreign-key
semantics). The collection is stored as a single JSON-array `TEXT` column on the entity's own table,
with each element routed through a consumer-supplied [`ColumnConverter`](#custom-column-converters).

```kotlin
@JvmInline
value class Genre(val name: String)

object GenreConverter : ColumnConverter<Genre, String> {
    override val sqlType = ColumnType.TextType
    override fun toSql(value: Genre) = value.name
    override fun fromSql(raw: String) = Genre(raw)
}

@PersistenceMapping
data class AudioItem(
    override val id: Int,
    @ElementCollection(elementConverter = GenreConverter::class)
    val genres: Set<Genre> = emptySet()
) : ReactiveEntityBase<Int, AudioItem>() {
    override val uniqueId get() = "$id"
    override fun clone() = copy()
}
```

KSP generates a single `genres TEXT NOT NULL` column. On write, the collection is encoded as a JSON
array of the converter's scalar `S` representation (`["rock","jazz"]`); on read it is decoded and
mapped back through `fromSql`. The empty collection round-trips as the literal `[]` — the column is
never `NULL`.

### Supported declaration forms

`@ElementCollection` accepts any writable target:

- **Constructor parameter** (`val` or `var`) — populated via the entity's primary constructor.
- **Body-declared reactive property** — `var x: List<E> by reactiveProperty(initial)`, the canonical
  reactive-entity idiom. Populated via the property setter on row reload, the same path scalar
  reactive properties use.

A body-declared read-only `val` is **not** supported — the generated `fromRow` must reassign the
field after construction, which a `val` cannot support, so KSP rejects it with a targeted
diagnostic. Use a constructor parameter or a reactive `var` instead.

```kotlin
@PersistenceMapping
class Track(id: Int) : ReactiveEntityBase<Int, Track>() {
    override val id: Int by reactiveProperty(id)

    @ElementCollection(elementConverter = GenreConverter::class)
    var genres: Set<Genre> by reactiveProperty(emptySet())

    override val uniqueId get() = "$id"
    override fun clone() = Track(id).also { it.genres = genres }
}
```

### Native element encoding

The JSON array mirrors the converter's `S` type: a `ColumnConverter<Genre, String>` produces
`["rock","jazz"]`, while a `ColumnConverter<Rating, Int>` produces `[1,2,3]` (numeric, not
string-coerced). `Set<E>` and `List<E>` both work; `List` preserves insertion order on read-back,
`Set` does not guarantee order.

### Supported element `S` types

The element converter's persistence-facing scalar `S` must be one of the eight Kotlin primitives:
`String`, `Int`, `Long`, `Short`, `Byte`, `Boolean`, `Double`, `Float`. The JDK-bridge types
accepted for top-level `@PersistenceProperty` converters (`UUID`, `BigDecimal`, `LocalDate`,
`LocalDateTime`) are **not** supported as element types, because they lack built-in
`kotlinx.serialization` JSON-array support. Wrap them in a String-shaped converter (for example
`UUID.toString()` / `UUID.fromString()`).

### Constraints and validation

KSP fails the build with a targeted diagnostic for each misuse:

- Property type other than `List<E>` / `Set<E>` (e.g. `Map`, `MutableList`, `MutableSet`).
- Nullable element type (`Set<E?>`) or nullable collection type (`Set<E>?`).
- Missing `elementConverter`, or an element converter whose `S` is outside the eight primitives.
- Co-occurrence with `@PersistenceProperty` on the same property — `@ElementCollection` fully owns
  the column shape, so the two cannot be combined.
- `@ElementCollection` declared inside an `@Embeddable`.

### Out of scope (v1)

- Native `kotlinx.serialization` mode (without a converter).
- A junction-table variant — the JSON-array shape cannot answer SQL-side `WHERE 'jazz' IN genres`
  queries.
- `Map<K, V>` elements, and nullable elements or collections.
- A column-name override parameter — the column name is auto-derived as `propertyName` in
  snake_case.

### JSON persistence

Like `ColumnConverter` and `@Embeddable`, `@ElementCollection` is consumed by the SQL persistence
path only. JSON-backed entities continue to rely on `kotlinx.serialization` for collection fields.

---

## `@PersistenceCreator`

By default, the KSP-generated `fromRow` reconstructs an entity (or `@Embeddable` value object) by
calling its **primary constructor** with each column value supplied by name. `@PersistenceCreator`
redirects that reconstruction to a custom factory — a **companion-object function** or a
**secondary constructor** of the same class. This is the hook for entities that need validation,
normalisation, or a non-trivial assembly step on load that the primary constructor does not perform.

```kotlin
package net.transgressoft.lirp.persistence

@Target(AnnotationTarget.FUNCTION, AnnotationTarget.CONSTRUCTOR)
@Retention(AnnotationRetention.BINARY)
annotation class PersistenceCreator
```

**Where it applies.** The annotated target must be a companion-object function or a secondary
constructor of the class. **Top-level package functions are not supported.**

**Parameter-subset rule.** The factory's parameters must be a *name-subset* of the primary
constructor's parameters, so the existing column-slot tree (`CtorSlot`) can supply each argument by
name. A factory parameter that does **not** correspond to any primary-constructor slot is a
compile-time error **unless it carries a default value** — in that case it is simply omitted from
the generated named-argument call and the Kotlin default applies at instantiation time.

**Worked example.** A `Track` whose canonical `title` is always trimmed and lower-cased on the way
in from the database routes reconstruction through a companion factory:

```kotlin
@PersistenceMapping
data class Track(
    override val id: Int,
    val title: String,
    val durationMillis: Long
) : ReactiveEntityBase<Int, Track>() {
    override val uniqueId get() = "track-$id"
    override fun clone() = copy()

    companion object {
        @PersistenceCreator
        fun fromRow(id: Int, title: String, durationMillis: Long): Track =
            Track(id, title.trim().lowercase(), durationMillis)
    }
}
```

Here every factory parameter (`id`, `title`, `durationMillis`) is a name-subset of the primary
constructor's parameters, so the generated `fromRow` reads the `id`, `title`, and `duration_millis`
columns and calls `Track.fromRow(...)` by name instead of the primary constructor. A parameter such
as `loadedAt: Instant = Instant.now()` — absent from the primary constructor but defaulted — would
be allowed and omitted from the generated call.

**Requires the `lirp-ksp` processor.** Without KSP applied, the annotation has no effect and
`fromRow` continues to call the primary constructor. The annotation uses
`AnnotationRetention.BINARY`, so it is read at compile time and never visible to runtime reflection.

---

## Construction-free mapping of non-public entities

`SqlTableDef.fromRow` must return a **fully constructed** entity, which forces the table definition
to call the entity's primary constructor. That is fine when the table definition and the entity live
in the same module. But a clean *mapping-only persistence module* layout keeps reactive entities —
and their `internal` or `private` constructors — in one module and the SQL mapping in a separate,
opt-in module, so that `lirp-sql` never sits on the entity module's compile classpath. Across that
module wall a non-public constructor is unreachable, and `fromRow` cannot compile without exposing a
public construction factory the domain author did not want.

`RawConstructibleTableDef<E>` removes that requirement. It is an opt-in `SqlTableDef` sub-interface
that delegates construction to the entity's own module instead of building the instance inside
`fromRow`:

- The table definition supplies only the constructor argument **values** via `constructorParams(row,
  table)`, plus the entity's binary name via `entityClassName`. Its inherited `fromRow` is never
  called — the default throws.
- `SqlRepository` builds the instance through a `LirpRawConstructor` **co-located with the entity** —
  resolved by appending `_LirpRawConstructor` to `entityClassName` and loading it with
  `Class.forName`, the same convention used for the other generated accessors. Living in the entity's
  module, it alone reaches the non-public constructor.
- Remaining `var` / reactive-backed fields are still populated through the entity's
  `LirpRawInitializer`, exactly as for a `fromRow`-based table definition.

This makes the SQL bulk-load path symmetric with the reflective JSON construction path, which already
builds entities through their primary constructor. The delegation is applied on **both**
row-materialising paths: the initial bulk load and the optimistic-lock recovery re-`SELECT` (where a
canonical row is rebuilt after a conflict).

**The entity module** declares the entity with its non-public constructor and hand-authors the
co-located constructor SPI:

```kotlin
package com.example.domain

class AudioTrack internal constructor(
    override val id: Int,
    val title: String,
    val durationMillis: Long
) : ReactiveEntityBase<Int, AudioTrack>() {
    override val uniqueId get() = "track-$id"
    override fun clone() = AudioTrack(id, title, durationMillis)
}

// Co-located with the entity, so it reaches the internal constructor. Resolved at load time by the
// _LirpRawConstructor Class.forName convention, so it must be a top-level class in the entity's
// package with a public no-arg constructor.
class AudioTrack_LirpRawConstructor : LirpRawConstructor<AudioTrack> {
    override fun construct(params: Map<String, Any?>): AudioTrack =
        AudioTrack(
            id = params["id"] as Int,
            title = params["title"] as String,
            durationMillis = params["durationMillis"] as Long
        )
}
```

**The separate persistence module** maps the entity without ever touching its constructor:

```kotlin
package com.example.persistence

object AudioTrackTableDef : RawConstructibleTableDef<AudioTrack> {
    override val tableName = "audio_tracks"
    override val entityClassName = "com.example.domain.AudioTrack"
    override val columns = listOf(
        ColumnDef("id", ColumnType.IntType, nullable = false, primaryKey = true),
        ColumnDef("title", ColumnType.VarcharType(200), nullable = false, primaryKey = false),
        ColumnDef("duration_millis", ColumnType.LongType, nullable = false, primaryKey = false)
    )

    @Suppress("UNCHECKED_CAST")
    override fun constructorParams(row: ResultRow, table: Table): Map<String, Any?> {
        val cols = table.columns.associateBy { it.name }
        return mapOf(
            "id" to row[cols["id"]!! as Column<Int>],
            "title" to row[cols["title"]!! as Column<String>],
            "durationMillis" to row[cols["duration_millis"]!! as Column<Long>]
        )
    }

    override fun toParams(entity: AudioTrack, table: Table): Map<Column<*>, Any?> { /* column → value */ }
    override fun applyRow(entity: AudioTrack, row: ResultRow, table: Table) { /* refresh mutable fields */ }
    override fun applyScalarRow(
        entity: AudioTrack, row: ResultRow, table: Table, rawInit: LirpRawInitializer<AudioTrack>
    ) { /* restore non-constructor fields, or no-op when all state is constructor-supplied */ }

    // fromRow is inherited and intentionally throws — construction goes through the SPI.
}
```

The keys in `constructorParams` are **constructor parameter names**, matched by name inside
`LirpRawConstructor.construct`. Only constructor parameters need to be present; every other field is
restored afterward by `applyScalarRow`. Optional constructor parameters may be omitted to fall back
to their declared defaults. An `@Version` optimistic-lock column carried as a constructor parameter
is rebuilt the same way, so the recovery path reconstructs the canonical version too.

**Missing SPI is fail-loud.** If a `RawConstructibleTableDef` declares an `entityClassName` whose
`_LirpRawConstructor` is not on the classpath, the load fails with a clear error naming the expected
class — the SPI is mandatory once the construction-delegation opt-in is declared.

**KSP generation of `_LirpRawConstructor` is not yet provided** — hand-author the class as shown for
now. Entities mapped by a KSP-generated `_LirpTableDef` call the primary constructor directly and do
not need this SPI; reach for `RawConstructibleTableDef` only when a hand-written table definition
cannot see the entity's constructor.

---

## `@Indexed`

`@Indexed` marks a property for **secondary-index maintenance** in repositories that extend
`RegistryBase` (including `SqlRepository` and `JsonFileRepository`). It is the mechanism behind the
`findByIndex` / `findFirstByIndex` query API — an in-memory index, not a database `CREATE INDEX`.

```kotlin
@Target(AnnotationTarget.PROPERTY)
@Retention(AnnotationRetention.BINARY)
annotation class Indexed(val name: String = "", val sorted: Boolean = false)
```

**What it does.** At compile time the LIRP KSP processor generates a `{EntityClassName}_LirpIndexAccessor`
per entity, containing direct property-getter lambdas (no runtime reflection). At runtime, when an
entity is first added to a repository, that accessor is loaded by convention and its `IndexEntry`
descriptors populate the secondary-index structure. Subsequent `findByIndex` / `findFirstByIndex`
calls resolve in O(1) without scanning the collection.

**Where it applies.** Any persisted entity property. The `name` parameter controls the index key
used in `findByIndex`; when left empty the Kotlin property name is used. Null property values are
silently skipped — an entity with a null value for an indexed property is simply not included in
that index.

**How it interacts with the query planner.** The index lives in LIRP's in-memory registry, parallel
to the `entitiesById` map — it does **not** emit a SQL index and the database query planner is not
involved. Lookups are served entirely from the in-memory structure:

- Default (`sorted = false`) — hash-bucket index; `findByIndex(key, value)` is O(1).
- `sorted = true` — the property is added to a `NavigableMap`-backed bucket structure, so range
  queries (`gt` / `gte` / `lt` / `lte`) are O(log N + |result|) and equality is O(log N). The
  property type **must** implement `Comparable`; KSP enforces this at compile time.

**Index staleness.** For `PersistentRepositoryBase` subclasses (`SqlRepository`, `JsonFileRepository`),
index entries stay in sync with reactive-property mutations — changing an `@Indexed` property via a
`reactiveProperty` delegate triggers an automatic re-index. For entities held directly in
`VolatileRepository` (no persistent backing store), mutations do **not** trigger re-indexing; index
values reflect the state at entity-add time, so `@Indexed` properties there should be immutable
(`val`) or updated by remove-then-re-add.

```kotlin
data class Product(
    override val id: Int,
    @Indexed val category: String,
    @Indexed(name = "sku") val stockKeepingUnit: String
) : IdentifiableEntity<Int>

val repo = VolatileRepository<Int, Product>()
repo.add(Product(1, "electronics", "SKU-001"))

val electronics = repo.findByIndex("category", "electronics")
val bySku = repo.findByIndex("sku", "SKU-001")
```

**Requires the `lirp-ksp` processor.** Without it, `@Indexed` has no effect and `findByIndex` throws
`IllegalArgumentException`. `@Indexed` propagation to flattened `@Embeddable` columns is out of scope
(see [Embeddable value objects → Out of scope](#embeddable-value-objects)).

---

## UUID storage across dialects

LIRP's `ColumnType.UuidType` maps to different on-disk representations depending on the SQL dialect. Raw-JDBC consumers such as migration scripts, reporting tools, or manual SQL consoles should use the symmetric helpers shipped by `lirp-sql` so they bind and read the same representation that `SqlRepository` manages.

| Dialect | Storage | Bind | Read |
|---------|---------|------|------|
| H2 | native UUID | `setObject(i, uuid)` | `getObject(c, UUID::class.java)` |
| PostgreSQL | native UUID | `setObject(i, uuid)` | `getObject(c, UUID::class.java)` |
| MySQL | `BINARY(16)` | `setBytes(i, bigEndianBytes)` | `getBytes(c)` |
| MariaDB | `BINARY(16)` | `setBytes(i, bigEndianBytes)` | `getBytes(c)` |
| SQLite | `BLOB(16)` | `setBytes(i, bigEndianBytes)` | `getBytes(c)` |

### Recommended: bindUuid and readUuid

Use `bindUuid` and `readUuid` from `net.transgressoft.lirp.persistence.sql` when reaching around Exposed with raw JDBC.

```kotlin
import net.transgressoft.lirp.persistence.sql.bindUuid
import net.transgressoft.lirp.persistence.sql.readUuid

val uuid = UUID.randomUUID()

dataSource.connection.use { conn ->
    conn.prepareStatement("INSERT INTO entity (id, name) VALUES (?, ?)").use { ps ->
        ps.bindUuid(1, uuid, conn)
        ps.setString(2, "example")
        ps.executeUpdate()
    }

    conn.prepareStatement("SELECT id FROM entity WHERE id = ?").use { ps ->
        ps.bindUuid(1, uuid, conn)
        ps.executeQuery().use { rs ->
            if (rs.next()) {
                val id = rs.readUuid(1, conn)
                val sameId = rs.readUuid("id", conn)
            }
        }
    }
}
```

### Footgun: setString silently misses on byte-backed dialects

Issue #161 surfaced this through SQLite: SQLite stores `ColumnType.UuidType` as a 16-byte BLOB, and SQLite type-affinity rules do not coerce TEXT to BLOB during `=` comparison. The same raw-JDBC pattern is unsafe for the `BINARY(16)` storage used by MySQL and MariaDB. `UPDATE ... WHERE id = ?` with `ps.setString(2, uuid.toString())` can therefore return `executeUpdate() == 0` with no `SQLException` on byte-backed dialects.

Bad:

```kotlin
conn.prepareStatement("UPDATE entity SET name = ? WHERE id = ?").use { ps ->
    ps.setString(1, "renamed")
    ps.setString(2, uuid.toString())
    ps.executeUpdate() // Byte-backed dialects: 0 rows, no exception
}
```

Good:

```kotlin
conn.prepareStatement("UPDATE entity SET name = ? WHERE id = ?").use { ps ->
    ps.setString(1, "renamed")
    ps.bindUuid(2, uuid, conn)
    ps.executeUpdate() // 1 row on supported dialects
}
```

### Why we keep the per-dialect representation

Normalizing every UUID column to `TEXT(36)` would be a breaking storage change for existing SQL repositories and would give up native UUID / binary storage where the database already supports it. The helper pair keeps the current storage efficient while giving raw-JDBC consumers one portable API.

If you have evidence this should be revisited, open an issue on https://github.com/octaviospain/lirp.

The same contract is documented in the `ColumnType.UuidType` KDoc in `lirp-api` and the `SqliteRepository` KDoc in `lirp-sql`.

---

**Previous: [SQL Persistence](SQL-Persistence) | Next: [SQL Schema and Relationships](SQL-Schema-and-Relationships)**

See also: [Core Concepts](Core-Concepts) · [Persistence](Persistence)
