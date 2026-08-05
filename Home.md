# Falco

This page is the index of the Falco wiki. Falco is a high-performance Anvil chunk loader and light
engine for [Minestom](https://github.com/Minestom/Minestom), plus an `Instance` implementation that
cleans up after itself. The [repository README](https://github.com/OneLiteFeatherNET/Falco#readme)
covers what the project is and carries a five-step quick start; everything below is the long-form
documentation that used to live in the repository as Markdown files.

## Using Falco

- [Installation](Installation) — the modules, the BOM, snapshots, Maven, the rendered Javadoc, and
  building from source.
- [Anvil Chunk Loader](Anvil-Chunk-Loader) — what the loader does, how to use it, and what it
  deliberately does not do.
- [Light Engine](Light-Engine) — the engine, its guarantees and its limits.
- [Instances and Chunks](Instances-And-Chunks) — the instance that unloads what it loaded, the chunk
  that allocates its sections on demand, and the shared instance that keeps its settings to itself.
- [World Migration](World-Migration) — how a world older than the running server is lifted to it
  instead of quietly losing the blocks that were renamed since, the three modes this costs, and the
  backup that cannot be switched off.

The runnable examples are in [Anvil Chunk Loader](Anvil-Chunk-Loader#usage),
[Light Engine](Light-Engine#usage) and [Instances and Chunks](Instances-And-Chunks#usage), all under
*Usage* — the ones on the last of those are compiled by `DocumentationSnippets` in `falco-demo`, so they
cannot quietly stop matching the code; which workloads run light computation at
all, and which never reach the engine, is settled by the table under
[*When this is worth using*](Light-Engine#when-this-is-worth-using); and the Minestom version behind
the `<version>` placeholder in the README's quick start is recorded in
[Contributing](Contributing#environment) under *Environment*.

## The measured record

- [Measured Results](Measured-Results) — the measurement environment and every published table with
  its provenance: the benchmark class and methods, the parameter values and the run configuration
  behind each row.
- [Benchmarking](Benchmarking) — what each published table does and does not establish, how to run
  the JMH suite, and how a third party can re-perform any of it.
- [Project Status](Project-Status) — the state of the project: what is in the branch and its test
  counts, the decisions that shape the design, defects found and fixed, what is still open, and what
  was investigated and deliberately not built.

**These three pages are the measured record.** Every figure quoted anywhere else in this wiki
belongs to a table on [Measured Results](Measured-Results), and where a table disagrees with
anything printed outside the wiki, the table wins. What the `±` after a number means, and what it
does not bound, is defined once in [Rationale: Measurement](Rationale-Measurement).

## Background: rationale

Why Falco is built the way it is, not just what it does. Written for someone deciding whether to
trust the code, and for whoever re-opens one of these questions later:

- [Rationale](Rationale) — overview and how to read the other five pages.
- [Rationale: Chunk Loading](Rationale-Chunk-Loading) — why a second Anvil loader exists at all, why
  a failed read throws instead of reporting the chunk as absent, and where the built-in loader
  remains the better tool.
- [Rationale: Lighting](Rationale-Lighting) — why `falco-light` exists given that Minestom computes
  light and Starlight and Phosphor exist, and which of the usual arguments did not survive being
  checked.
- [Rationale: Instances and Chunks](Rationale-Instances-And-Chunks) — why `falco-instance` exists
  although it claims no speed advantage, the chunk leak that is the whole argument for it, and the
  chunk that allocates its sections on demand instead of all of them up front.
- [Rationale: Concurrency](Rationale-Concurrency) — why the region files are guarded by a per-entry
  seqlock and a hard refusal after `close()` rather than by the locks a reviewer would reach for
  first.
- [Rationale: Measurement](Rationale-Measurement) — why someone who did not run the benchmarks
  should believe them, and which numbers are thin.

## Background: research

Findings from the multi-agent investigations run while building the experimental Anvil chunk loader
and the instance, kept because each answers a question that will be asked again:

- [Research](Research) — overview of the investigations and the recurring lesson across them.
- [Research: Exception Hierarchy](Research-Exception-Hierarchy)
- [Research: Instance Container](Research-Instance-Container)
- [Research: Light Engine](Research-Light-Engine)
- [Research: Shared Instances and Batches](Research-Shared-Instances-And-Batches)
- [Instance Performance Research](Instance-Performance-Research) — where a speed advantage for
  `falco-instance` could plausibly exist, what stands in the way, and what would have to be measured
  first.
- [Research: Fluent API](Research-Fluent-API) — whether the three modules should get a fluent
  construction surface, what shape it would take, and the blocker that stopped the three from being
  combined. Kept as the record of the investigation, with the three places marked where the
  implementation departed from it; for what can be called, see the pages above.

## Working on the build

The rationale behind Falco's Gradle build setup — why things are structured the way they are, not
just what the build files contain:

- [Contributing](Contributing) — what a change is built, tested and released with: the versions the
  build declares, the everyday Gradle commands, the conventions the build enforces, what a push to
  `main` publishes, and what a pull request is checked against.
- [Build Setup](Build-Setup) — module structure, why the root project has no sources, why `falco-bom`
  is excluded from the standard `java-library` configuration and how it gets `java-platform` instead.
- [Versioning and Releases](Versioning-and-Releases) — the single line Release Please rewrites, and
  how snapshot versions are derived from it.
- [Dependency Management](Dependency-Management) — why repositories live only in `settings.gradle.kts`,
  notable version catalog entries, and why Minestom, fastutil and adventure-nbt are `compileOnly`.
- [Publishing](Publishing) — how the four published modules share one repository configuration, and
  why `falco-bom` publishes differently from the three library modules.
- [Testing and Javadoc](Testing-and-Javadoc) — the `-Werror` doclint policy and the test heap size
  needed for the chunk loader tests.
- [Benchmarks and Demo](Benchmarks-and-Demo) — what `falco-benchmarks` and `falco-demo` are for, and
  why neither is ever published from a build perspective. For what the benchmarks measure and how to
  run them, see [Benchmarking](Benchmarking).
- [Architecture Rules](Architecture-Rules) — what `falco-archunit` enforces, why the module sees only
  `main` sources, and which invariants it deliberately cannot check.

The command lines themselves live elsewhere: [Installation](Installation#building-from-source) under
*Building from source* carries the build invocation and the credentials it needs,
[Contributing](Contributing#working-on-this) under *Working on this* the everyday Gradle
invocations including the benchmark jar, and
[Testing and Javadoc](Testing-and-Javadoc#reproducing-a-test-run) under *Reproducing a test run*
what `check` adds to `test` in each module.

Everything above is the long-form documentation. The five-step quick start that precedes it is in
the [repository README](https://github.com/OneLiteFeatherNET/Falco#quick-start).
