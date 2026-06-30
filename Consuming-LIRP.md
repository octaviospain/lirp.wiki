# Consuming LIRP

This page is the canonical reference for adding LIRP to an external project. It covers the three supported build paths — Gradle with the LIRP SQL plugin, Gradle with manual KSP configuration, and Maven — plus a compatibility matrix and troubleshooting for common setup failures. If you only need JSON persistence, you can skip anything mentioning `lirp-sql`; the KSP processor still generates code, but SQL-aware table definitions are not required.

---

## Which Setup Path Fits You?

| Build tool | Plugin policy | Read |
|------------|---------------|------|
| Gradle | Third-party plugins allowed | [Gradle with the LIRP SQL Plugin](#gradle-with-the-lirp-sql-plugin-recommended) |
| Gradle | Third-party plugins restricted | [Gradle without the Plugin](#gradle-without-the-plugin-manual-ksp-configuration) |
| Maven | N/A | [Maven](#maven) |
| Any | JSON persistence only (no `lirp-sql`) | [Gradle with the LIRP SQL Plugin](#gradle-with-the-lirp-sql-plugin-recommended) — skip `lirp-sql` lines |

After configuring the build, jump to the [Compatibility Matrix](#compatibility-matrix) to confirm your Kotlin/KSP versions are aligned with the LIRP release you chose.

---

## Gradle with the LIRP SQL Plugin (Recommended)

The `net.transgressoft.lirp.sql` Gradle plugin eliminates manual KSP wiring for `lirp-sql`. Apply it alongside the Kotlin and KSP plugins, declare `lirp-sql` as a regular dependency, and the plugin mirrors it onto the `ksp` configuration so `SqlTableDef` is visible to the KSP resolver.

### settings.gradle

The plugin is published to Maven Central (not the Gradle Plugin Portal). Add `mavenCentral()` to `pluginManagement` so Gradle can resolve it:

```groovy
// settings.gradle
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}
```

### build.gradle (Groovy DSL)

```groovy
plugins {
    id 'org.jetbrains.kotlin.jvm' version '2.4.0'
    id 'com.google.devtools.ksp' version '2.3.6'
    id 'net.transgressoft.lirp.sql' version 'X.Y.Z'
}

dependencies {
    implementation 'net.transgressoft:lirp-api:X.Y.Z'
    implementation 'net.transgressoft:lirp-core:X.Y.Z'
    implementation 'net.transgressoft:lirp-sql:X.Y.Z'
    ksp 'net.transgressoft:lirp-ksp:X.Y.Z'

    // Your JDBC driver
    runtimeOnly 'org.postgresql:postgresql:42.7.10'
}
```

### build.gradle.kts (Kotlin DSL)

```kotlin
plugins {
    id("org.jetbrains.kotlin.jvm") version "2.4.0"
    id("com.google.devtools.ksp") version "2.3.6"
    id("net.transgressoft.lirp.sql") version "X.Y.Z"
}

dependencies {
    implementation("net.transgressoft:lirp-api:X.Y.Z")
    implementation("net.transgressoft:lirp-core:X.Y.Z")
    implementation("net.transgressoft:lirp-sql:X.Y.Z")
    ksp("net.transgressoft:lirp-ksp:X.Y.Z")

    // Your JDBC driver
    runtimeOnly("org.postgresql:postgresql:42.7.10")
}
```

Replace `X.Y.Z` with a published LIRP version — see the [releases page](https://github.com/octaviospain/lirp/releases) for available versions.

### How the plugin works

The plugin hooks `afterEvaluate` and scans four candidate configurations for the `net.transgressoft:lirp-sql` artifact:

- `implementation`
- `api`
- `compileOnly`
- `compileOnlyApi`

When it finds `lirp-sql` in any of those, it adds the same dependency coordinate to the `ksp` configuration. That is the only requirement for `TableDefProcessor` to discover `SqlTableDef` via `resolver.getClassDeclarationByName()` and generate SQL-aware table definitions (`fromRow` / `toParams`).

KSP2's processor classloader is isolated from `implementation` dependencies — the processor runs in a dedicated classloader seeded only from the `ksp` configuration. Without the mirroring step, `lirp-sql` classes are invisible to the processor even when they are on the compile classpath. The plugin bridges that gap transparently.

---

## Gradle without the Plugin (Manual KSP Configuration)

If your project policy forbids third-party Gradle plugins, you can reproduce the plugin's behavior by adding `lirp-sql` to the `ksp` configuration yourself. The rest of the build script is unchanged:

```groovy
plugins {
    id 'org.jetbrains.kotlin.jvm' version '2.4.0'
    id 'com.google.devtools.ksp' version '2.3.6'
}

dependencies {
    implementation 'net.transgressoft:lirp-api:X.Y.Z'
    implementation 'net.transgressoft:lirp-core:X.Y.Z'
    implementation 'net.transgressoft:lirp-sql:X.Y.Z'

    ksp 'net.transgressoft:lirp-ksp:X.Y.Z'
    ksp 'net.transgressoft:lirp-sql:X.Y.Z'   // explicit mirror of lirp-sql onto the ksp configuration

    runtimeOnly 'org.postgresql:postgresql:42.7.10'
}
```

### Why the extra `ksp` line is needed

KSP2 runs each processor in an isolated classloader that is seeded only from the `ksp` configuration. `lirp-sql` appearing on `implementation` is not enough — the processor's resolver cannot see it. Declaring `ksp 'net.transgressoft:lirp-sql:X.Y.Z'` explicitly puts the artifact on the processor classpath, which is exactly what the LIRP SQL plugin does automatically.

This path is the right choice if:

- Your organization bans third-party Gradle plugins in production builds.
- You prefer a build script with zero implicit behavior.
- You want to understand exactly how `SqlTableDef` discovery works before adopting the plugin.

---

## Maven

Maven consumers must configure KSP via its Maven plugin. The LIRP SQL Gradle plugin is not available for Maven — you add `lirp-sql` to `<processorDependencies>` manually, which is the Maven equivalent of putting it on the Gradle `ksp` configuration.

### Dependencies

```xml
<dependencies>
    <dependency>
        <groupId>net.transgressoft</groupId>
        <artifactId>lirp-api</artifactId>
        <version>X.Y.Z</version>
    </dependency>
    <dependency>
        <groupId>net.transgressoft</groupId>
        <artifactId>lirp-core</artifactId>
        <version>X.Y.Z</version>
    </dependency>
    <dependency>
        <groupId>net.transgressoft</groupId>
        <artifactId>lirp-sql</artifactId>
        <version>X.Y.Z</version>
    </dependency>

    <!-- Your JDBC driver -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.10</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### KSP plugin configuration

Declare both `lirp-ksp` (the processor) and `lirp-sql` (so the resolver finds `SqlTableDef`) as processor dependencies:

```xml
<plugin>
    <groupId>com.google.devtools.ksp</groupId>
    <artifactId>symbol-processing-maven-plugin</artifactId>
    <version>2.3.6</version>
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

`processorDependencies` is the Maven equivalent of Gradle's `ksp` configuration: the KSP resolver can see everything listed here, which is what `TableDefProcessor` uses to discover `SqlTableDef`. If you omit `lirp-sql`, the processor still runs — it just produces descriptor-only `LirpTableDef` output (no `fromRow` / `toParams`).

The `kotlin-maven-plugin` is still required to compile Kotlin sources; its configuration is orthogonal to the KSP plugin and is omitted here for brevity. Consult the [KSP Maven documentation](https://kotlinlang.org/docs/ksp-command-line.html) for the full kotlin-maven-plugin integration.

---

## Compatibility Matrix

LIRP is built against a coordinated set of Kotlin, KSP, and Exposed versions. Match these in your consuming project to avoid classpath conflicts:

| LIRP | Kotlin | KSP | Exposed | JVM |
|------|--------|-----|---------|-----|
| X.Y.Z (latest) | 2.4.0 | 2.3.6 | 1.2.0 | 17+ |

LIRP tracks the Kotlin minor cadence. Consumers should keep Kotlin and KSP versions aligned with each other — mismatched Kotlin/KSP pairs are the most common cause of cryptic KSP build failures. Exposed is a transitive `api` dependency of `lirp-sql`, so you do not declare it yourself unless you need a newer patch version.

For the list of published LIRP versions, see the [releases page](https://github.com/octaviospain/lirp/releases).

---

## Troubleshooting

### `LirpTableDef` not generated / no KSP output

**Symptom:** Your compile fails with `unresolved reference: Xxx_LirpTableDef`, or no files appear under `build/generated/ksp/`.

**Cause:** The KSP plugin is not applied, or `lirp-ksp` is missing from the `ksp` configuration (Gradle) / `<processorDependencies>` (Maven).

**Fix (Gradle):**

```groovy
plugins {
    id 'com.google.devtools.ksp' version '2.3.6'
}

dependencies {
    ksp 'net.transgressoft:lirp-ksp:X.Y.Z'
}
```

**Fix (Maven):** Add `lirp-ksp` to `<processorDependencies>` as shown in the [Maven](#maven) section.

### `SqlTableDef` not generated — only `LirpTableDef` appears

**Symptom:** KSP runs, generates `Xxx_LirpTableDef`, but the class contains only descriptor fields — no `fromRow` or `toParams` methods. `SqlRepository` at runtime reports it cannot materialize rows.

**Cause:** `lirp-sql` is not on the KSP resolver's classpath. `TableDefProcessor` falls back to descriptor-only codegen when it cannot find the `SqlTableDef` class at compile time.

**Fix (Gradle with plugin):** Apply the `net.transgressoft.lirp.sql` plugin — see [Gradle with the LIRP SQL Plugin](#gradle-with-the-lirp-sql-plugin-recommended).

**Fix (Gradle without plugin):** Add `ksp 'net.transgressoft:lirp-sql:X.Y.Z'` explicitly — see [Gradle without the Plugin](#gradle-without-the-plugin-manual-ksp-configuration).

**Fix (Maven):** Add `lirp-sql` to `<processorDependencies>` alongside `lirp-ksp` — see [Maven](#maven).

### Info-level log: `lirp-sql not detected on classpath — generating LirpTableDef`

**This is not an error.** `TableDefProcessor` emits this log line at info level whenever it cannot see `SqlTableDef` on the resolver's classpath. It reports that SQL-aware codegen is inactive for this build — it does not indicate a failure.

**Expected if:** You use JSON persistence only and have not added `lirp-sql` to the `ksp` configuration. The descriptor-only `LirpTableDef` is exactly what JSON workflows need.

**Action needed if:** You expected SQL codegen and see only descriptor-only output. Follow the fix for "SqlTableDef not generated" above.

### `internal` entity: `'Xxx' is internal and should not be exposed` / `cannot access`

**Symptom:** A `@PersistenceMapping` (or `@Indexed` / `@ToOneAggregate` / `@ToManyAggregates`) entity declared `internal` — typically a concrete reactive implementation kept behind a public interface — produced generated companions that failed to compile with `'Xxx' is internal and should not be exposed by public member` or `cannot access 'Xxx'`.

**Cause:** Older LIRP emitted every generated companion (`_LirpTableDef`, `_LirpReactivePropertyAccessor`, `_LirpRawInitializer`, `_LirpIndexAccessor`, ref/via accessors) as `public`, regardless of the entity's visibility.

**Fix:** Resolved — generated companions now adopt the entity's **effective visibility**. An `internal` entity (including one nested inside an `internal` outer class) generates `internal` companions; a `public` entity is unchanged. No action is required beyond upgrading LIRP.

### `private`/`protected` entity: build fails with a visibility diagnostic

**Symptom:** A `@PersistenceMapping` / `@Indexed` / `@ToOneAggregate` / `@ToManyAggregates` entity that is `private` or `protected` (e.g. nested inside a `private` outer class) fails the build with a targeted message stating the entity must be `public` or `internal` to generate persistence companions.

**This is intentional, not a regression.** Generated companions live in a sibling file in the entity's package and cannot reference a `private`/`protected` type, so the build is failed cleanly at compile time rather than emitting uncompilable code. Promote the entity to `internal` (or `public`) to generate companions.

> Unannotated `private` reactive classes (a `ReactiveEntityBase` subclass with no persistence annotation — common for test fixtures) are **silently skipped**, not failed. The diagnostic fires only when persistence intent is explicit via an annotation. Generated code likewise never references `private` backing fields or `private` reactive-property delegates — those are skipped from the generated accessors.

### Plugin ordering: LIRP plugin vs user-defined `ksp { ... }` blocks

The `net.transgressoft.lirp.sql` plugin mirrors `lirp-sql` into the `ksp` configuration inside an `afterEvaluate` block, which runs after all project configuration — including your own `dependencies { ksp(...) }` declarations and `ksp { arg(...) }` blocks.

**Safe ordering:**

- Declaring `ksp 'net.transgressoft:lirp-sql:X.Y.Z'` explicitly alongside the plugin is harmless. Gradle deduplicates identical dependency declarations on the same configuration.
- Custom `ksp { arg(...) }` blocks are independent of the mirroring step and do not interact with it.

**Problematic ordering:**

- A custom plugin of yours running its own `afterEvaluate` block that removes or filters `ksp` configuration entries may clash with the LIRP plugin. In that case, either register your `afterEvaluate` block last (so LIRP runs first and your block is the final word), or switch to the manual-KSP path where no `afterEvaluate` mirroring happens.

---

## See Also

- [SQL Persistence](SQL-Persistence) — runtime model, entity declaration, CRUD operations, batching, dialect support.
- [JSON Persistence](JSON-Persistence) — JSON-backed repositories. KSP is still required, but `lirp-sql` is not.
- [Core Concepts](Core-Concepts) — reactive entities, events, and the fundamentals.
- [Transactional Boundaries](Transactional-Boundaries) — once the build is set up, the transactional model you work against at runtime.
