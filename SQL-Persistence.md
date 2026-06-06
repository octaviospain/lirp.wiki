# SQL Persistence

lirp provides SQL-backed repositories via the `lirp-sql` module, built on JetBrains Exposed and HikariCP. `SqlRepository` extends `PersistentRepositoryBase` with a queue-based write pipeline: CRUD operations and entity mutations update in-memory state immediately (optimistic reads) and enqueue `PendingOp` entries. A sliding-window debounce collapses the queue and writes all pending operations to the database in a single transaction.

---

## Dependencies

```kotlin
dependencies {
    implementation("net.transgressoft:lirp-api:<version>")
    implementation("net.transgressoft:lirp-core:<version>")
    implementation("net.transgressoft:lirp-sql:<version>")
    ksp("net.transgressoft:lirp-ksp:<version>")

    // Your JDBC driver
    runtimeOnly("org.postgresql:postgresql:<version>")
}
```

### External Consumer Setup (Gradle)

When using lirp from an external project (not a monorepo), apply the `net.transgressoft.lirp.sql`
Gradle plugin to enable automatic `SqlTableDef` generation without any manual configuration.

Since the plugin is published to Maven Central (not the Gradle Plugin Portal), add `mavenCentral()`
to `pluginManagement` repositories in your `settings.gradle`:

```groovy
// settings.gradle
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

Then apply the plugin in your `build.gradle`:

```groovy
plugins {
    id 'org.jetbrains.kotlin.jvm' version 'X.Y.Z'
    id 'com.google.devtools.ksp' version 'X.Y.Z'
    id 'net.transgressoft.lirp.sql' version 'X.Y.Z'
}

dependencies {
    implementation 'net.transgressoft:lirp-sql:X.Y.Z'
    ksp 'net.transgressoft:lirp-ksp:X.Y.Z'
}
```

The plugin detects `lirp-sql` in your `implementation`, `api`, `compileOnly`, or `compileOnlyApi`
dependencies and automatically adds it to the `ksp` configuration. This makes the KSP resolver
find `SqlTableDef` at compile time, enabling SQL-aware table definition generation. No manual
`ksp { arg(...) }` configuration is needed.

### How Detection Works

`TableDefProcessor` uses `resolver.getClassDeclarationByName` to check if `SqlTableDef` is on
the KSP resolver's classpath:

- **Monorepo / multi-module:** The resolver finds `SqlTableDef` because `lirp-sql` is a project dependency within the same build.
- **External consumers:** The `net.transgressoft.lirp.sql` Gradle plugin adds `lirp-sql` to the `ksp` configuration, making the resolver find it.
- **Not detected:** An info-level diagnostic is logged and `LirpTableDef` (descriptor-only, without `fromRow`/`toParams`) is generated instead.

### Maven Consumers

Maven users must manually add `lirp-sql` as a processor dependency in the KSP Maven plugin
configuration so the KSP resolver can discover `SqlTableDef` on its classpath:

```xml
<plugin>
    <groupId>com.google.devtools.ksp</groupId>
    <artifactId>symbol-processing-maven-plugin</artifactId>
    <version>X.Y.Z</version>
    <configuration>
        <processorDependencies>
            <dependency>
                <groupId>net.transgressoft</groupId>
                <artifactId>lirp-ksp</artifactId>
                <version>X.Y.Z</version>
            </dependency>
            <dependency>
                <groupId>net.transgressoft</groupId>
                <artifactId>lirp-sql</artifactId>
                <version>X.Y.Z</version>
            </dependency>
        </processorDependencies>
    </configuration>
</plugin>
```

The Gradle plugin is not available for Maven. The `processorDependencies` block places `lirp-sql`
on the KSP processor classpath, which is what allows `resolver.getClassDeclarationByName()` to
find `SqlTableDef` and generate SQL-aware table definitions.

---

## Entity Setup

Define a reactive entity with persistence annotations. KSP generates `Product_LirpTableDef` at compile time.

Minimal example — convention-over-config:

```kotlin
@PersistenceMapping
data class Product(
    override val id: Int,
    var name: String,
    initialPrice: Double = 0.0
) : ReactiveEntityBase<Int, Product>() {
    var price: Double by reactiveProperty(initialPrice)
    override val uniqueId = "product-$id"
    override fun clone() = Product(id, name, price)
}
```

Annotated example with customization:

```kotlin
@PersistenceMapping(name = "catalog_products")
data class CatalogProduct(
    override val id: Int,
    @PersistenceProperty(name = "full_name", length = 255) val name: String,
    @PersistenceProperty(precision = 10, scale = 2) val price: BigDecimal,
    @PersistenceIgnore val displayLabel: String = ""
) : ReactiveEntityBase<Int, CatalogProduct>() {
    override val uniqueId = "catalog-$id"
    override fun clone() = copy()
}
```

### Annotations

| Annotation | Placed on | Purpose |
|------------|-----------|---------|
| `@PersistenceMapping` | Class | Declares the persistence target (table name). When `name` is empty, KSP derives snake_case from class name. |
| `@PersistenceProperty` | Property | Configures column name, length, precision, scale, SQL type override, or [custom converter](#custom-column-converters). |
| `@PersistenceIgnore` | Property | Excludes the property from KSP-generated table descriptors. |
| `@Embeddable` | Class | Marks a `data class` as a [value object flattened](#embeddable-value-objects) into prefixed columns of its containing entity's table. |
| `@Embedded(prefix)` | Constructor `val`/`var`, or body-declared reactive property | Marks the embedding point for an `@Embeddable` value object. Default prefix is the property name in snake_case + `_`. |
| `@ElementCollection(elementConverter)` | Property | Persists a `List<E>` or `Set<E>` of [value elements](#element-collections) as a single JSON-array `TEXT` column. |

All annotations use `AnnotationRetention.BINARY` — stored in the class file for KSP, invisible to Java runtime reflection.

### Generated Table Descriptors

KSP generates `{ClassName}_LirpTableDef` for each annotated entity. The generated object contains:

- `tableName: String` — resolved table name (explicit or snake_case convention)
- `columns: List<ColumnDef>` — one entry per included property

### Convention Defaults

| Property | Default rule |
|----------|-------------|
| Table name | snake_case of class name. `ProductItem` → `product_item`. |
| Column name | snake_case of property name. `createdAt` → `created_at`. |
| Primary key | Property named `id` with a backing field is marked `primaryKey = true`. |
| String type | No `length` → `TextType`; `length = N` → `VarcharType(N)`. |
| Nullability | Inferred from Kotlin type: `String?` → `nullable = true`, `String` → `nullable = false`. |

### Supported Column Types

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

Properties with types outside this list trigger a KSP error at compile time — no silent schema mismatches at runtime. Domain types not in the table above (`java.nio.file.Path`, `java.time.Duration`, custom value wrappers) can still be persisted by routing them through a [custom column converter](#custom-column-converters).

> Declaring an entity with `UUID` as its ID type, and the trade-offs vs `Int`/`Long`, are covered in [Core Concepts — Entity ID Types](Core-Concepts#entity-id-types).

### Custom column converters

When a property's Kotlin type is not directly representable in the table above, declare a `ColumnConverter<D, S>` `object` that maps the entity-facing domain type `D` to a persistence-facing scalar `S`, and reference it from `@PersistenceProperty(converter = …)`. The KSP processor walks the converter's supertype to derive the column shape from `sqlType` and emits symmetric `fromRow` / `toParams` code that routes values through `toSql` / `fromSql`. Implementations are required to be Kotlin `object` declarations so generated code can reference them as singletons without instantiation.

```kotlin
package net.transgressoft.lirp.persistence

interface ColumnConverter<D, S : Any> {
    val sqlType: ColumnType
    fun toSql(value: D): S
    fun fromSql(raw: S): D
}
```

#### Worked example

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

#### Supported `S` types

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

#### Hint refinement

`@PersistenceProperty(length = N)`, `precision`, `scale`, and `type` hints **refine** the converter's `sqlType` when the underlying base supports it:

| Base `sqlType` from the converter | Hint set | Resulting column type |
|-----------------------------------|----------|-----------------------|
| `TextType` | `length = N` | `VarcharType(N)` |
| `IntType` / `LongType` / `DoubleType` / `DecimalType(_, _)` | `precision = p`, `scale = s` | `DecimalType(p, s)` (overrides the converter's declared precision/scale, if any) |
| any | `type = "JSONB"` (or any non-empty type hint) | explicit override wins; the converter's `sqlType` is ignored |

Refinements that don't apply to the base (`length` on `IntType`, `precision` on `BooleanType`, etc.) fail KSP with a property-FQN-bearing message — one converter object can serve multiple column shapes without forcing a typed-subclass-per-length pattern, but contradictory hints surface as build errors instead of silent drops.

#### Where converters cannot be applied

Converters apply only to scalar `@PersistenceProperty` fields. KSP rejects converters on:

- The primary key column (`override val id` or any column resolved as PK) — domain-typed IDs are out of scope.
- `@Version` columns — optimistic locking requires the canonical numeric scalar type.
- `@Aggregate` single-ref FK scalar columns — the FK column type is dictated by the referenced entity's primary-key type.

Each rejection emits a distinct KSP error naming the offending property FQN.

#### KSP-time validation

In addition to the target restrictions above, the processor verifies at compile time that:

- The class referenced by `converter = ...` is a Kotlin `object` (not a regular class, abstract class, sealed parent, or interface).
- The `S` type parameter resolves to one of the primitives listed above.

Both failures surface as `logger.error()` diagnostics that name the converter FQN and the property FQN, so mistakes are caught before any row is read.

#### JSON persistence

`ColumnConverter` is currently consumed by the SQL persistence path only. JSON-backed entities (`JsonFileRepository`) continue to rely on `kotlinx.serialization` (`KSerializer<T>`) for non-scalar fields — a converter declared on an entity that is also persisted to JSON will not automatically apply to the JSON round-trip until a consumer-supplied `KSerializer` is provided for the same domain type.

### Embeddable value objects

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

#### Worked example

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

#### Default vs explicit prefix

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

#### Body-declared reactive embedded properties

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

#### Recursive nesting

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

#### Composition with `@PersistenceProperty(converter = …)`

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

#### Cross-module usage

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

#### Constraints and validation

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

#### Out of scope (v1)

These are deferred to follow-up work and are **not** supported:

- **Nullable `@Embedded` value objects** (e.g. `@Embedded val maybe: Address?` with the Hibernate "all flattened columns null ⇒ the embedded is null" convention).
- **`@Indexed` propagation** to flattened columns.
- **Polymorphic `@Embeddable`** via `@DiscriminatorColumn` (`SINGLE_TABLE` strategy).
- A targeted diagnostic for an `@Embeddable` class that is never consumed by any `@Embedded` property.

Scalar leaves *inside* an `@Embeddable` may still be nullable themselves (`val year: Short?` in the worked example) — only the embedded composite is required to be non-null in v1.

#### JSON persistence

Like `ColumnConverter`, `@Embeddable` / `@Embedded` is currently consumed by the SQL persistence path only. JSON-backed entities (`JsonFileRepository`) continue to rely on `kotlinx.serialization` — `@Embeddable` `data class`es serialise transparently as nested JSON objects when the parent entity has `@Serializable` applied, so no JSON-side annotation is required.

### Element collections

`@ElementCollection` persists a bounded collection of *value elements* — elements that have no
independent identity (unlike `@Aggregate` references, which warrant junction tables and foreign-key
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

#### Supported declaration forms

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

#### Native element encoding

The JSON array mirrors the converter's `S` type: a `ColumnConverter<Genre, String>` produces
`["rock","jazz"]`, while a `ColumnConverter<Rating, Int>` produces `[1,2,3]` (numeric, not
string-coerced). `Set<E>` and `List<E>` both work; `List` preserves insertion order on read-back,
`Set` does not guarantee order.

#### Supported element `S` types

The element converter's persistence-facing scalar `S` must be one of the eight Kotlin primitives:
`String`, `Int`, `Long`, `Short`, `Byte`, `Boolean`, `Double`, `Float`. The JDK-bridge types
accepted for top-level `@PersistenceProperty` converters (`UUID`, `BigDecimal`, `LocalDate`,
`LocalDateTime`) are **not** supported as element types, because they lack built-in
`kotlinx.serialization` JSON-array support. Wrap them in a String-shaped converter (for example
`UUID.toString()` / `UUID.fromString()`).

#### Constraints and validation

KSP fails the build with a targeted diagnostic for each misuse:

- Property type other than `List<E>` / `Set<E>` (e.g. `Map`, `MutableList`, `MutableSet`).
- Nullable element type (`Set<E?>`) or nullable collection type (`Set<E>?`).
- Missing `elementConverter`, or an element converter whose `S` is outside the eight primitives.
- Co-occurrence with `@PersistenceProperty` on the same property — `@ElementCollection` fully owns
  the column shape, so the two cannot be combined.
- `@ElementCollection` declared inside an `@Embeddable`.

#### Out of scope (v1)

- Native `kotlinx.serialization` mode (without a converter).
- A junction-table variant — the JSON-array shape cannot answer SQL-side `WHERE 'jazz' IN genres`
  queries.
- `Map<K, V>` elements, and nullable elements or collections.
- A column-name override parameter — the column name is auto-derived as `propertyName` in
  snake_case.

#### JSON persistence

Like `ColumnConverter` and `@Embeddable`, `@ElementCollection` is consumed by the SQL persistence
path only. JSON-backed entities continue to rely on `kotlinx.serialization` for collection fields.

### UUID storage across dialects

LIRP's `ColumnType.UuidType` maps to different on-disk representations depending on the SQL dialect. Raw-JDBC consumers such as migration scripts, reporting tools, or manual SQL consoles should use the symmetric helpers shipped by `lirp-sql` so they bind and read the same representation that `SqlRepository` manages.

| Dialect | Storage | Bind | Read |
|---------|---------|------|------|
| H2 | native UUID | `setObject(i, uuid)` | `getObject(c, UUID::class.java)` |
| PostgreSQL | native UUID | `setObject(i, uuid)` | `getObject(c, UUID::class.java)` |
| MySQL | `BINARY(16)` | `setBytes(i, bigEndianBytes)` | `getBytes(c)` |
| MariaDB | `BINARY(16)` | `setBytes(i, bigEndianBytes)` | `getBytes(c)` |
| SQLite | `BLOB(16)` | `setBytes(i, bigEndianBytes)` | `getBytes(c)` |

#### Recommended: bindUuid and readUuid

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

#### Footgun: setString silently misses on byte-backed dialects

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

#### Why we keep the per-dialect representation

Normalizing every UUID column to `TEXT(36)` would be a breaking storage change for existing SQL repositories and would give up native UUID / binary storage where the database already supports it. The helper pair keeps the current storage efficient while giving raw-JDBC consumers one portable API.

If you have evidence this should be revisited, open an issue on https://github.com/octaviospain/lirp.

The same contract is documented in the `ColumnType.UuidType` KDoc in `lirp-api` and the `SqliteRepository` KDoc in `lirp-sql`.

---

## Repository Configuration

### User-provided DataSource

```kotlin
val dataSource = HikariDataSource(HikariConfig().apply {
    jdbcUrl = "jdbc:postgresql://localhost:5432/mydb"
    maximumPoolSize = 10
})

val repo = SqlRepository<Int, Product>(dataSource, Product_LirpTableDef)
// Caller owns the DataSource; repo.close() does NOT close the pool
```

### JDBC URL constructor (repository-owned pool)

```kotlin
val repo = SqlRepository<Int, Product>(
    jdbcUrl = "jdbc:postgresql://localhost:5432/mydb",
    tableDef = Product_LirpTableDef,
    poolSize = 10,
    schema = "public"  // optional
)
// HikariCP pool created and owned by the repository; closed on repo.close()
```

### Credential handling

JDBC URLs are secrets-bearing. Treat them like passwords, not like configuration.

1. **Never log a raw JDBC URL in production.** Passwords commonly appear in:
   - the userinfo segment, e.g. `jdbc:postgresql://user:pwd@host:5432/db`;
   - query parameters, e.g. `?password=...` (PostgreSQL, MySQL, MariaDB, SQLite URI form);
   - H2 semicolon properties, e.g. `;PASSWORD=...`.

   JDBC URLs are routinely held in connection-pool metrics labels, HikariCP DEBUG logs, and
   exception stack traces. All of these must be sanitised before being forwarded off-host
   (centralised log aggregation, error-tracking SaaS, support bundles).

2. **Inject credentials via environment variables.** Recommended variable names:

   - `JDBC_URL` — the dialect-specific URL with **no** embedded password.
   - `DB_USER` — the username.
   - `DB_PASSWORD` — the password.

   Build the repository using the three-argument `connect` overload so the password never
   appears inside the URL string:

   ```kotlin
   @LirpRepository
   class AlbumRepository(context: LirpContext) :
       SqlRepository<Int, Album>(
           context,
           Album_LirpTableDef,
           url = System.getenv("JDBC_URL")
               ?: error("JDBC_URL not set"),
           username = System.getenv("DB_USER"),
           password = System.getenv("DB_PASSWORD"),
       )
   ```

   Avoid committing credentials to source control or embedding them in URL string literals.

3. **Sanitise any diagnostic logging that must include the URL.** Route it through
   `net.transgressoft.lirp.persistence.sql.ConnectionUrlSanitizer.sanitize(url)`. The utility
   masks the password value with `****` across every dialect LIRP supports (PostgreSQL, MySQL,
   MariaDB, SQLite, H2) and preserves everything else byte-for-byte so the URL remains useful
   for diagnosis:

   ```kotlin
   import net.transgressoft.lirp.persistence.sql.ConnectionUrlSanitizer

   logger.info { "Connecting to ${ConnectionUrlSanitizer.sanitize(jdbcUrl)}" }
   ```

   The sanitizer handles userinfo, query-string `password=`, and H2 `;PASSWORD=` surfaces
   (case-insensitive); URL-encoded password values are replaced wholesale. Malformed input is
   returned verbatim — the utility never throws.

---

## CRUD Operations

```kotlin
val product = Product(1, "Widget", 29.99)
repo.add(product)           // in-memory add + PendingInsert enqueued; CrudEvent.CREATE emitted

product.price = 39.99       // in-memory update + PendingUpdate enqueued; CrudEvent.UPDATE emitted

repo.remove(product)        // in-memory remove + PendingDelete enqueued; CrudEvent.DELETE emitted

repo.clear()                // in-memory clear + PendingClear enqueued; CrudEvent.DELETE emitted
```

All operations emit `CrudEvent` to subscribers immediately at enqueue time — **before** the SQL write. Reads always return the latest in-memory state regardless of pending DB writes.

SQL writes are batched by the debounce pipeline (see [Performance: Batching & Debounce](#performance-batching--debounce) below).

---

## Event Subscriptions

`SqlRepository` is an event publisher. Subscribe to CRUD events:

```kotlin
repo.subscribe { event ->
    println("${event.type}: ${event.entities.values}")
}

// Or filter by event type
repo.subscribe(CrudEvent.Type.CREATE) { event ->
    println("Created: ${event.entities.values}")
}
```

Entity-level mutation subscriptions also work — `PersistentRepositoryBase` auto-subscribes each entity on `add()` and enqueues a `PendingUpdate` on property changes, which triggers a SQL UPDATE in the next debounce flush.

### Optimistic Locking

Annotate a `Long` reactive property with `@Version` to enable optimistic locking for the entity:

```kotlin
import net.transgressoft.lirp.persistence.Version

class Order(override val id: Int) : ReactiveEntityBase<Int, Order>() {
    var status: String by reactiveProperty("PENDING")
    @Version var version: Long by reactiveProperty(0L)
    override val uniqueId: String get() = "order-$id"
    override fun clone() = Order(id).also { it.withEventsDisabled { it.status = status; it.version = version } }
}
```

**SQL-level mechanism.** Every `UPDATE` and `DELETE` on a versioned entity becomes
`... WHERE id = ? AND version = ?`. Zero rows affected indicates a concurrent writer
modified the row since the in-memory snapshot was taken. The library:

1. Re-SELECTs the canonical row from the database.
2. Applies the canonical state to the in-memory entity instance via the KSP-generated
   `applyRow` method, wrapped in `entity.withEventsDisabled { ... }`.
3. Emits `StandardCrudEvent.Conflict(oldEntity, newEntity, expectedVersion, actualVersion)`.

Consumers subscribe to the `Conflict` event to react:

```kotlin
repo.subscribe { event ->
    if (event is StandardCrudEvent.Conflict<Int, Order>) {
        // event.entities.values.single()    — canonical state (already swapped in-memory)
        // event.oldEntities.values.single() — the local state that lost the race
        // event.expectedVersion, event.actualVersion
    }
}
```

`OptimisticLockException` is caught internally; consumers never see it synchronously. The
`Conflict` event is the sole channel.

See [Transactional Boundaries](Transactional-Boundaries) for the full transactional model,
non-guarantees, and a saga/compensation example.

---

## Auto Table Creation

On initialization, `SqlRepository` calls `SchemaUtils.create(table)` — the table is created if it does not exist. This is idempotent (no-op if the table already exists). When the entity declares `@Aggregate` collection references, junction tables are created in the same step (FK constraints are deferred — see [Foreign Keys & Junction Tables](#foreign-keys--junction-tables) below).

---

## Foreign Keys & Junction Tables

`@Aggregate` references are persisted at the SQL layer as proper foreign-key constraints, not as encoded TEXT columns. The `onDelete` cascade declared on `@Aggregate` is the source of truth — KSP emits the corresponding SQL clause and `SqlRepository` enforces it through the database engine.

Two shapes of reference are supported:

- **Single-entity references** — `aggregate { scalarId }` and `optionalAggregate { scalarId }`. The scalar backing column carries an inline FK constraint (`REFERENCES … ON DELETE …`).
- **Collection references** — `aggregateList`, `aggregateSet`, `mutableAggregateList`, `mutableAggregateSet`. A dedicated **junction table** stores `(parent_id, item_id)` pairs (plus a `position` column for ordered collections), with FK constraints on both sides.

### Cascade-to-FK Mapping

| `CascadeAction` | SQL `ON DELETE` clause | Behaviour |
|---|---|---|
| `CASCADE` | `ON DELETE CASCADE` | Engine deletes referenced/junction rows when the parent row is deleted. |
| `RESTRICT` | `ON DELETE RESTRICT` | Engine rejects parent deletion while referencing rows exist; surfaces as a SQL exception. |
| `DETACH` | `ON DELETE SET NULL` | Engine clears the FK column. **Requires a nullable backing scalar** for single refs — KSP rejects `DETACH` on non-nullable properties at compile time with a clear error. |
| `NONE` | (no FK constraint emitted) | Plain column / junction table without engine-level integrity. App-side cascade still runs via `RegistryBase`. |

Single-entity refs default to `DETACH`; collection refs default to `NONE`. Both defaults are kept for source compatibility with pre-junction releases — pick `CASCADE` or `RESTRICT` deliberately if you want engine-level enforcement.

### Junction Table Layout

For an entity declaring

```kotlin
@PersistenceMapping(name = "playlists")
data class Playlist(
    override val id: Int,
    var name: String,
    var trackIds: List<Int> = emptyList(),
) : ReactiveEntityBase<Int, Playlist>() {
    @Aggregate(onDelete = CascadeAction.CASCADE)
    @Transient
    val tracks by aggregateList<Int, Track> { trackIds }
    // …
}
```

KSP generates a `Playlist_Tracks_LirpJunctionTableDef` descriptor that materialises as a `playlist_tracks` table:

| Column | Type | Notes |
|---|---|---|
| `parent_id` | (PK type of `Playlist`) | Composite PK component; FK → `playlists(id)` `ON DELETE CASCADE` |
| `item_id` | (PK type of `Track`) | Composite PK component; FK → `tracks(id)` with the descriptor's `itemFkOnDelete` clause (`CASCADE` in this example) |
| `position` | `Int` | Present **only for `aggregateList` / `mutableAggregateList`**. Drives the load-time ordering. Omitted entirely for set-shaped collections. |

The parent-side FK is always `CASCADE` — junction rows are housekeeping. The item-side FK takes the `@Aggregate.onDelete` value.

### Bulk Loading

`SqlRepository.loadFromStore()` issues **one query per junction descriptor in addition to the entity SELECT**, never per-entity:

1. `SELECT * FROM playlists` — load entities into the in-memory map.
2. For each junction descriptor: `SELECT * FROM playlist_tracks ORDER BY parent_id, position` — group by `parent_id` in-process, then call `tableDef.applyJunctionRows(entity, descriptor, ids)` once per parent.

The N+1 path is not exposed; LEFT JOIN against the parent table is also not used (Spike 008 measured both as worse than the two-query approach). Junction rows whose `parent_id` is not in the entity result set are skipped silently — once `installJunctionForeignKeys()` has run, the FK's `ON DELETE CASCADE` keeps that case from arising in practice.

For entities without any `@Aggregate` collection refs, `loadFromStore()` issues a single entity SELECT and is unchanged in behaviour.

### Junction-Row Synchronisation on Write

`writePending` keeps junction rows in sync with the entity's collection state:

- **`PendingInsert`** — after the parent INSERT, write one junction row per element of `accessor.idsOf(entity)`. Ordered collections include the positional index.
- **`PendingUpdate`** — wholesale replace: `DELETE FROM playlist_tracks WHERE parent_id = ?` followed by re-inserting the current state. This is the simplest correct strategy for both ordered and unordered collections; it's measured-acceptable up to ~50 items per parent (Spike 008). Diff-and-patch optimisation is deferred.
- **`PendingDelete`** — no explicit junction delete is issued; the parent-side FK's `ON DELETE CASCADE` reaps the rows.

Junction-only mutations (e.g., adding a track to a playlist) flow through the entity's collection delegate. The next flush replaces the parent's junction rows; the parent's `@Version` is **not** bumped by junction-only changes. Optimistic locking on the parent is unaffected by junction churn.

### Deferred FK Installation

Junction tables are created during `SqlRepository.init()` **without** their FK constraints. This avoids a chicken-and-egg problem: the referenced item table is owned by a different `SqlRepository` that may not yet exist when the parent repository's init runs.

Once every repository has been constructed, call `installJunctionForeignKeys()` on each parent-side repository (or once per repository in a startup hook):

```kotlin
val playlistRepo = PlaylistRepository(context)
val trackRepo = TrackRepository(context)

// All repositories now exist; install junction-table FK constraints
playlistRepo.installJunctionForeignKeys()
trackRepo.installJunctionForeignKeys()
```

The method is **idempotent** — calling it more than once is safe; duplicate-constraint errors from the underlying DDL are swallowed at debug log level.

The same `installJunctionForeignKeys()` step is what materialises engine-level enforcement of `CASCADE` / `RESTRICT` / `SET NULL` on collection deletes; before it runs, the junction tables exist but the engine does not enforce the cascade. App-side cascade (in `RegistryBase`) continues to run regardless.

### Fail-Loud Check on Hand-Written `SqlTableDef`

`SqlRepository.init()` enforces a structural invariant: if `tableDef.junctionTableDefs.isNotEmpty()` then `tableDef.junctionAccessors` must be the same size. KSP-generated `_LirpTableDef` objects always satisfy this. Hand-written `SqlTableDef`s that declare junction descriptors without matching accessors throw `IllegalStateException` at construction time — no silent data divergence between the in-memory entity state and what gets written to the junction table.

The error message names the offending table-def class and points at `@PersistenceMapping` as the recommended fix.

### Dialect Notes

| Dialect | Notes |
|---|---|
| PostgreSQL | All four cascade modes work as documented. Junction-table FKs install via `ALTER TABLE … ADD CONSTRAINT`. |
| MySQL 8 | Same. Inline `column REFERENCES …` short syntax in `CREATE TABLE` is silently ignored by MySQL — LIRP uses explicit `CONSTRAINT FOREIGN KEY` clauses. |
| MariaDB 11 | Same as MySQL 8. |
| SQLite | FK enforcement requires `PRAGMA foreign_keys = ON` per connection; the SQLite dialect adapter sets this automatically. SQLite does not support `ALTER TABLE ADD CONSTRAINT`, so junction-table FKs are emitted inline at `CREATE TABLE` time and `installJunctionForeignKeys()` is a no-op for SQLite repositories (the constraints are already in place). |

> **SQLite foreign-key enforcement is per-connection.**
>
> LIRP enables FK enforcement on the HikariCP connection pool it manages by setting
> `connectionInitSql = "PRAGMA foreign_keys = ON"` (see `SqliteRepository`). This guarantees
> that every connection vended by LIRP's pool enforces FK constraints.
>
> SQLite applies the PRAGMA **per connection**, so any connection opened **outside** LIRP's
> pool will NOT enforce FKs unless the consumer issues `PRAGMA foreign_keys = ON` on it
> themselves. This affects:
>
> - direct `DriverManager.getConnection(...)` calls against the same database file;
> - external CLI tools (`sqlite3`, database explorers, migration scripts);
> - other application code that opens its own SQLite connection alongside LIRP.
>
> LIRP's cascade semantics (`CascadeAction.CASCADE`, `RESTRICT`, `DETACH`) depend on the
> LIRP-owned connection path. If you mix LIRP with a parallel non-LIRP SQLite consumer,
> ensure that consumer also enables `PRAGMA foreign_keys = ON` to keep behaviour consistent.

---

## Lifecycle

```kotlin
val repo = SqlRepository<Int, Product>(dataSource, Product_LirpTableDef)

// 1. Table auto-created (if not exists)
// 2. Existing rows loaded into in-memory state via addToMemoryOnly()
//    (bypasses the pending-ops queue — loaded rows are already persisted)
// 3. Entity mutation subscriptions activated

repo.add(product)
// ... use repository ...

repo.close()
// 1. closed flag set — blocks new CRUD operations
// 2. Pending debounce/max-delay jobs cancelled
// 3. Synchronous final flush — all pending ops written to DB (serialized with
//    any in-flight debounce flush via ReentrantLock)
// 4. Entity mutation subscriptions cancelled
// 5. Publisher closed, repository deregistered from LirpContext
// 6. If repository owns the DataSource (JDBC URL constructor), HikariCP pool shut down
//    (in a finally block — always executes even if flush fails)
// After close(), all mutating operations throw IllegalStateException
// If the final flush fails, close() propagates the exception after cleanup
```

---

## Performance: Batching & Debounce

`SqlRepository` (and `JsonFileRepository`) share a queue-based write pipeline in `PersistentRepositoryBase` that collapses and batches operations before hitting the database. The pipeline is designed to minimize the number of SQL round-trips while keeping in-memory state authoritative for reads.

### Architecture Overview

![PersistentRepositoryBase Architecture](./images/persistent-repository-architecture.svg)

### Operation Queue

Every CRUD operation or entity mutation enqueues a `PendingOp` into a `ConcurrentLinkedQueue`. The in-memory state (`entitiesById` map, secondary indexes) is updated **immediately** — the queue only tracks what needs to be written to the backing store.

| Operation | Enqueued as | In-memory effect |
|-----------|-------------|------------------|
| `add(entity)` | `PendingInsert(entity)` | Inserted into map + indexes |
| `remove(entity)` | `PendingDelete(entity.id)` | Removed from map + indexes |
| `removeAll(entities)` | `PendingBatchDelete(ids)` | Removed from map + indexes |
| `clear()` | `PendingClear` | Map + indexes cleared |
| property mutation | `PendingUpdate(entity)` | Property already changed in-place |

### Collapse Algorithm

Before each flush, the raw operation queue is **collapsed** into the minimal set of writes. The algorithm uses a `LinkedHashMap<K, CollapseEntry>` keyed by entity ID to fold operations:

![Operation Collapse Algorithm](./images/operation-collapse.svg)

#### Collapse Rules

| Sequence | Result | Rationale |
|----------|--------|-----------|
| Insert + Update | Insert (latest state) | Entity was never persisted; insert the final version |
| Insert + Delete | no-op (entry removed) | Entity created and destroyed before flush — nothing to write |
| Insert + Delete + Insert | Insert (latest) | ID reuse: the final insert is what matters |
| Multiple Updates | single Update (latest state) | Only the most recent state needs to be persisted |
| Update + Delete | Delete | Entity is being removed; the update is irrelevant |
| Delete + Update (same ID) | Delete | Once staged for deletion, subsequent updates are ignored |
| Multiple Inserts (distinct IDs) | `PendingBatchInsert` | Batched for a single `batchInsert` SQL call |
| Multiple Deletes (distinct IDs) | `PendingBatchDelete` | Batched into individual `deleteWhere` calls in one transaction |
| `PendingClear` | Wipes accumulator; post-clear ops kept | The clear cancels all prior state; only ops after the clear matter |

#### Clear Handling

`PendingClear` receives special treatment. When encountered, it wipes the accumulator entirely (all prior per-entity state is discarded). Operations that follow the clear build fresh state on top of it. A `hadClear` flag ensures the clear is always emitted in the result, even if post-clear operations follow:

![Clear Handling](./images/clear-handling.svg)

#### Output Ordering

The collapsed result is always ordered: **Clear** (if any) → **Inserts** → **Updates** → **Deletes**. This ordering ensures that `SqlRepository.writePending()` can execute the operations in a single transaction without constraint violations (deletes before inserts could violate foreign keys; clear before inserts ensures a clean slate).

### Debounce Timing

The flush is driven by two cooperating coroutines on `ReactiveScope.ioScope` (Dispatchers.IO):

![Debounce Timing](./images/debounce-timing.svg)

- **Debounce window** (`debounceMillis`, default 100 ms): A sliding-window timer that resets on every enqueue. The flush fires only after the configured period of **inactivity** — meaning rapid mutations are batched into a single write.
- **Max-delay cap** (`maxDelayMillis`, default 1000 ms): A one-shot timer launched on the first enqueue of each mutation window. It fires unconditionally after the configured interval, even if mutations are still arriving. This prevents starvation under continuous high-frequency mutations.

**Scenario 1: Burst followed by inactivity (debounce fires)**

![Debounce Scenario: Burst](./images/debounce-scenario-burst.svg)

**Scenario 2: Continuous mutations (maxDelay fires)**

![Debounce Scenario: Continuous](./images/debounce-scenario-continuous.svg)

### Batch SQL

`SqlRepository.writePending()` executes all collapsed operations in a **single `transaction {}`**:

| Collapsed Op | SQL Statement |
|-------------|---------------|
| `PendingInsert` | `table.insert { ... }` |
| `PendingBatchInsert` | `table.batchInsert(entities)` (guarded for empty list) |
| `PendingUpdate` | `table.update({ pk.eq(id) }) { ... }` |
| `PendingDelete` | `table.deleteWhere { pk.eq(id) }` |
| `PendingBatchDelete` | Individual `deleteWhere` per ID in the same transaction |
| `PendingClear` | `table.deleteAll()` |

The primary key column is resolved once at construction time and cached, avoiding repeated column lookups on every flush.

### Flush Semantics and Error Recovery

The entire collapsed list executes as an all-or-nothing transaction. A `ReentrantLock` (`flushLock`) serializes concurrent flush calls, ensuring `close()`'s final flush waits for any in-flight debounce flush to complete before draining the queue.

![Flush Error Recovery](./images/flush-error-recovery.svg)

On failure:
1. Any ops that arrived during the failed `writePending()` call are drained from the queue.
2. The original (pre-collapse) snapshot is **prepended** before the newly arrived ops, preserving chronological order.
3. A new debounce cycle is scheduled to retry (skipped if the repository is closing).
4. The exception is re-thrown so callers (`close()`) can observe the failure.

### close() Guarantee

Calling `close()` performs a **synchronous final flush**:

1. `closed` flag is set (blocks new enqueues from CRUD callers).
2. Pending debounce and max-delay timers are cancelled.
3. `flush()` is called synchronously — it acquires `flushLock`, waits for any in-flight debounce flush, then drains and writes remaining ops.
4. All entity mutation subscriptions are cancelled.
5. The publisher is closed and the repository is deregistered from the `LirpContext`.

If the final flush fails, `close()` still completes cleanup (steps 4-5) but **propagates the exception** to the caller, signaling potential data loss. This avoids silent failures where `close()` returns successfully despite the last write being dropped.

### Thread Safety

The write pipeline is designed for concurrent access from multiple threads:

| Component | Mechanism | Guarantee |
|-----------|-----------|-----------|
| `entitiesById` | `ConcurrentHashMap` | Lock-free reads; atomic putIfAbsent/remove |
| `pendingOps` queue | `ConcurrentLinkedQueue` | Lock-free enqueue/dequeue |
| `flush()` | `ReentrantLock` (`flushLock`) | At most one flush at a time; close() serialized with debounce |
| `dirty` flag | `AtomicBoolean` | CAS-based set/reset, no lost updates |
| `closed` flag | `@Volatile` | Visibility across threads; set once in close() |
| `debounceJob` / `maxDelayJob` | `@Volatile` references | Visibility across threads; null-check race on `maxDelayJob` is harmless (duplicate flush drains empty queue) |
| `jsonFile` setter | Acquires `flushLock` | Serialized with debounce flushes; prevents overlapping file writes |

**Concurrency model:** CRUD callers and mutation callbacks run on arbitrary threads. They update in-memory state synchronously and enqueue ops lock-free. The debounce coroutines run on `Dispatchers.IO` and acquire `flushLock` before draining the queue. This means reads are never blocked by writes, and writes are serialized to prevent queue corruption.

### SqlRepository vs JsonFileRepository

Both share `PersistentRepositoryBase`'s debounce pipeline, but they implement `writePending()` differently:

| Aspect | SqlRepository | JsonFileRepository |
|--------|---------------|-------------------|
| Write strategy | Incremental: executes only the collapsed ops as SQL statements | Full rewrite: serializes entire `entitiesById` map to JSON |
| Ops parameter | Used: each `PendingOp` maps to a SQL statement | Ignored: the ops triggered the flush, but the file is always rewritten from memory |
| Transaction scope | Single Exposed `transaction {}` wrapping all ops | Single `File.writeText()` call |
| Failure signal | Exception from Exposed propagates to `flush()` | `performSerialization()` returns the error; `writePending()` re-throws |
| `jsonFile` setter | N/A | Acquires `flushLock` and serializes directly (outside the queue) |
| `maxDelayMillis` | Default: 1000 ms | Derived from `serializationDelay` via `coerceAtLeast(1000L)` |

---

## Dialect Support

`SqlRepository` uses JetBrains Exposed's built-in dialect handling. Exposed auto-detects the dialect from the JDBC DataSource metadata — no LIRP-side dialect configuration required.

| Dialect | Status | JDBC Driver |
|---------|--------|-------------|
| PostgreSQL | Supported | `org.postgresql:postgresql` |
| MySQL | Supported | `com.mysql:mysql-connector-j` |
| MariaDB | Supported | `org.mariadb.jdbc:mariadb-java-client` |
| MS SQL Server | Planned | — |
| Oracle | Planned | — |

### MySQL & MariaDB Configuration

MySQL and MariaDB work out of the box with `SqlRepository` — Exposed auto-detects the dialect from the JDBC DataSource metadata. Add the appropriate driver dependency and configure HikariCP:

**MySQL 8.0:**

```kotlin
// build.gradle
runtimeOnly("com.mysql:mysql-connector-j:9.3.0")
```

```kotlin
val dataSource = HikariDataSource(HikariConfig().apply {
    jdbcUrl = "jdbc:mysql://localhost:3306/mydb?useSSL=false&allowPublicKeyRetrieval=true"
    username = "root"
    password = "secret"
    maximumPoolSize = 10
})
val repo = SqlRepository(dataSource, MyEntityTableDef)
```

> `useSSL=false` and `allowPublicKeyRetrieval=true` are commonly needed for local development. In production, configure SSL appropriately.

**MariaDB 11:**

```kotlin
// build.gradle
runtimeOnly("org.mariadb.jdbc:mariadb-java-client:3.5.7")
```

```kotlin
val dataSource = HikariDataSource(HikariConfig().apply {
    jdbcUrl = "jdbc:mariadb://localhost:3306/mydb"
    username = "root"
    password = "secret"
    maximumPoolSize = 10
})
val repo = SqlRepository(dataSource, MyEntityTableDef)
```

> MariaDB uses the `jdbc:mariadb://` URL scheme. Exposed detects `MariaDBDialect` automatically — distinct from `MysqlDialect`.

---

## Architecture

![SQL Architecture](./images/sql-architecture.svg)

`SqlTableDef` adds `fromRow()` and `toParams()` to the persistence-agnostic `LirpTableDef` descriptor. These are generated by KSP when `lirp-sql` is on the classpath.

`ExposedTableInterpreter` reads the `LirpTableDef` descriptor and builds a live Exposed `Table` with all columns and primary key configured. The resulting `ExposedTable` provides column-by-name lookups for `fromRow`/`toParams` operations.

`PersistentRepositoryBase` owns the pending-ops queue, debounce scheduling, and flush orchestration. `SqlRepository` implements only `writePending(ops)` — it maps the collapsed `PendingOp` list to Exposed JDBC statements inside a single `transaction {}`.

---

**Previous: [Persistence](Persistence) | Next: [JSON Persistence](JSON-Persistence)**
