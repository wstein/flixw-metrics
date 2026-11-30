# metrics

Code metrics for [Flix](https://flix.dev) projects, counted by the compiler rather than by
reading the text. It installs as `metrics` and is a plugin for [flixw](https://github.com/wstein/flixw), measuring
your code with the exact compiler your project already pinned.

> **Experimental, third-party, unaffiliated** with the Flix project. A plugin is ordinary
> code running as you — see [Safety](#safety) before installing anything.

## Install

```console
metrics_sha256=$(curl -fsSL https://github.com/wstein/flixw-metrics/releases/download/v0.7.0/SHA256SUMS | awk '$2 == "plugin.jar" {print $1}')
./flixw plugin install metrics 0.7.0 \
  https://github.com/wstein/flixw-metrics/releases/download/v0.7.0/plugin.jar \
  --sha256 "$metrics_sha256"
```

The installation example uses the published [v0.7.0 release](https://github.com/wstein/flixw-metrics/releases/tag/v0.7.0).

The example reads the digest for `plugin.jar` from the release's `SHA256SUMS`. flixw re-checks
those exact bytes on **every** run, not only at install.

Needs flixw 0.25.10 or newer, and a project with a pinned compiler.

It installs as `metrics`, and declares the verb `metrics` in its jar manifest — so
`./flixw metrics` works afterwards, in any project on the machine. `./flixw plugin metrics`
is the long form and always works; use it if your pinned compiler implements `metrics`
itself, since the compiler always wins.

Installing is enough to run it. A `[plugins.metrics]` entry in a project's `lock.toml` —
which `plugin install` writes — pins the version, which is what you want for CI and for a
colleague's clone.

## Run it

```console
$ ./flixw metrics
files: 3
analyzedFiles: 3
excludedFiles: 0
modules: 2
definitions: 5
localDefinitions: 1
pureDefinitions: 3
groundEffectfulDefinitions: 2
effectPolymorphicDefinitions: 0
effectfulDefinitions: 2
cognitive: 27
traits: 0
instances: 0
enums: 1
restrictableEnums: 0
structs: 0
effects: 0
typeAliases: 0
lines: 48
codeLines: 37
commentLines: 1
docCommentLines: 6
blankLines: 4
commentPercent: 15
longestLine: 122
linesOverLimit: 3
datalogRules: 0
datalogFacts: 0
widestReturn: 1
widestEffectSurface: 1
widestDatalogDependencyBreadth: 0
deepestDatalogDependency: 0
mostRecursiveDatalogPredicates: 0
longestFlixdocResultCharacters: 28
tests: 1
docCoveragePercent: 25
purityPercent: 75

where each measure peaks
(dense findings require at least 4 code lines; shorter definitions may still rank)
  longest            11 lines                           Json.encode  (src/Json.flix:15)
  densest            1.1 complexity/line                Json.size  (src/Json.flix:33)
  most-complex       11 complexity                      Json.size  (src/Json.flix:33)
  deepest            3 levels nested                    Json.size  (src/Json.flix:33)
  widest             2 parameters                       Json.size  (src/Json.flix:33)
  widest-effect-surface 1 declared effect               Json.write  (src/Json.flix:42)
  longest-flixdoc-result 28 rendered characters         Json.decode  (src/Json.flix:8)
  crammed-line       43 tokens on one line              Json.encode  (src/Json.flix:24)
  most-coupled       3 modules called, call-instability 1.00   Json
  highest-change-impact 1 dependent module, definition-call fan-in   Json

smells: 10
  src/Json.flix:24  crammed-line         (43 tokens, over 35  [Json.encode])
  src/Json.flix:24  line-too-long        (122 UTF-16 code units, over 100)
  src/Json.flix:27  undocumented-public  (public with no doc comment  [Json.depth])
  src/Json.flix:33  dense                (1.1 complexity per line, over 1  [Json.size])
  src/Json.flix:38  crammed-line         (37 tokens, over 35  [Json.size.loop])
```

(Abridged — each ranking lists its top few, not one.)

### Compared with `flixw stat`

Flix's built-in `./flixw stat` is a concise compiler census. This plugin is a project-analysis
report: it adds per-definition evidence, rankings, configurable findings, baselines, provenance,
and machine-readable formats. Their similarly named totals should therefore be compared by
meaning, not treated as interchangeable output.

The declared-effect partition deliberately follows Flix: `pureDefinitions` have the exact
declared effect `Pure`; `effectPolymorphicDefinitions` are non-pure declarations containing a
type variable (including one inside an effect argument); and `groundEffectfulDefinitions` are
the remaining non-pure declarations. `effectfulDefinitions` is the compatible umbrella total,
equal to the latter two categories. A bare `\ ef` is consequently effect polymorphic even
though it has no named constructor for `effectCount` or `effects` to report. `purityPercent` is a
different, API-oriented measure over public, non-test definitions only.

Other scopes intentionally differ. Native `stat` reports compiler modules and combines enums,
structs, and restrictable enums as `types`. Metrics reports the namespaces that analyzed
definitions own, keeps declaration kinds separate, honors configured source exclusions, and
splits physical lines into code, comment, documentation-comment, and blank counts.

Every finding names what was exceeded and by how much, so the threshold is arguable rather
than mysterious. Reporting alone never fails your build; CI can opt into a gate explicitly:

```console
./flixw metrics report --format sarif --fail-on warning
```

The gate exits 1 when an unsuppressed finding meets or exceeds the selected registry severity
(`note`, `warning`, or `error`), after still writing the complete report. Usage and analysis
failures the plugin reports remain exit 2, so policy failure is distinguishable from them. An
unhandled exception can also end with exit 1 and no report (observed), see
[Exit codes and stderr](docs/COMPILER-SDK.md#exit-codes-and-stderr).

For a new project, initialize the reviewed files and get the CI command in one step:

```console
$ ./flixw metrics init
created .flixw-metrics.properties
created metrics-baseline.json
CI: ./flixw metrics report --baseline metrics-baseline.json --fail-on-new warning
```

The generated policy contains documented, commented examples and therefore leaves every default
active. The baseline is the complete native JSON report from the normal compiler-backed analysis,
including provenance and effective policy. `init` refuses to overwrite either file; move or remove
an existing file explicitly before trying again. It also refuses to capture unreproducible state
from a dirty Git working tree. Commit or stash changes first; use `init --allow-dirty` only when that
state is intentional. Review and commit both files, then use the printed command in CI.

To adopt metrics manually without making existing debt block every change, capture a native JSON
report on the branch you want to treat as the baseline, commit it, and gate only regressions:

```console
./flixw metrics report --format json > metrics-baseline.json
./flixw metrics report --baseline metrics-baseline.json --fail-on-new warning
```

`--fail-on-new` exits 1 only for a new finding, or for the same stable finding whose threshold
multiple increased, at or above the selected severity. Existing and improved findings do not
fail it. Definition and module findings keep their identity when unrelated edits move their source
line. Source-only findings use the line's content and occurrence within the file, so repeated long
lines remain distinct while an insertion above them does not manufacture new debt. Baselines from
the previous location-sensitive identity scheme remain readable. The report separately lists new,
worsened, and resolved observations and counts those retained; SARIF labels current results `new`,
`updated`, or `unchanged`.

Baseline output also includes typed `measurementDeltas` for changed summary, definition, and module
measurements. These are independent of rule thresholds: for example, an agent can see cognitive
complexity fall from 50 to 20 even if neither value produced a finding. Each entry names its scope,
semantic subject, metric, before/after values, and numeric delta.

The baseline must be a native JSON report with the current `schemaVersion` and the same effective
rule/suppression policy. A missing, malformed, stale-schema, or differently configured baseline
exits 2 instead of silently comparing unlike policies. Relative baseline paths resolve from the
Flix project root. `--baseline` can be used without a gate to inspect the delta, and `--fail-on`
can still be combined with it when both all current debt and new debt should be enforced.

Four output formats:

| | for |
|---|---|
| `--format text` | a terminal (the default) |
| `--format json` | a program — full per-source, per-definition, and per-module lists, `schemaVersion` and a [JSON Schema](docs/metrics-report.schema.json) at the top |
| `--format md` | pasting into a pull request, ordered as a work plan |
| `--format sarif` | GitHub code scanning, so findings land inline on the diff |

```console
./flixw metrics report --format md
./flixw metrics report --format sarif --output metrics.sarif
./flixw metrics report --format json --view findings --output findings.json
./flixw metrics report --format json --view changes --baseline metrics-baseline.json
./flixw metrics report --format json --view findings \
  --severity warning --rule deeply-nested --file 'src/**'
```

Only the report goes to stdout — the compiler's own dependency-resolution chatter goes to
stderr — so redirecting `--format json` gives you a file that parses. Prefer `--output PATH`
for automation: it writes beside the destination and atomically replaces it only after the
complete report has rendered. Relative output paths resolve from the Flix project root, and the
destination directory must already exist.

Agent consumers can reduce context usage with JSON-only `--view summary`, `--view findings`, or
`--view changes`; the default `full` view remains schema-compatible. The changes view requires a
baseline. Views affect presentation only, never measurement, caching, or quality-gate semantics.
`--rule ID`, `--severity LEVEL`, and `--file GLOB` further filter rendered current findings in any
format. Severity means “at least this level”; file globs use `/`, `*` within one path segment, and
`**` across segments. Filters never change `--fail-on` or `--fail-on-new`, and filtered JSON names
its `presentationFilter` and is deliberately rejected as a future baseline.
Add `--diagnostics` when profiling an invocation; one line on stderr reports `cache=hit|miss|disabled`,
elapsed milliseconds, and the number of stable-input retries without contaminating report output.

Markdown, JSON, and SARIF reports identify the source commit, dirty working-tree state,
analyzer version, compiler artifact, complete measurement-input digest, and measurement time.
Provenance is recomputed on every invocation, including cache hits; a warm report therefore
carries the same identifying information as a cold one.

## Configure findings

Measurements and rankings are facts about the source. Findings are policy, so a project can
override that policy in a tracked `.flixw-metrics.properties` file:

```properties
rules.definition-too-long.limit=100
rules.dense.enabled=false
rules.noisy-flixdoc-parameters.limit=180

exclusions.generated.file=src/generated/**
exclusions.generated.reason=generated by the schema compiler

exclusions.embedded.file=src/assets/BootFontData.flix
exclusions.embedded.reason=generated embedded font data

suppressions.legacy.rule=too-many-parameters
suppressions.legacy.subject=Legacy.*
suppressions.legacy.reason=replace after the protocol migration
suppressions.legacy.until=2026-12-31
```

Every numeric rule accepts `.limit`; every rule accepts `.enabled=true|false`. Suppressions
select a rule (or `*`) and at least one portable `file` or `subject` glob. `*` stays within one
path component and `**` crosses directories. A non-empty reason is mandatory; `until` is
optional and remains active through that date. Unknown keys, rules, malformed values, and
incomplete suppressions stop with a diagnostic instead of silently weakening the policy.

Exclusions accept a portable `file` glob and require a reason. The compiler still receives those
sources—generated definitions may be dependencies—and compiler census totals such as definitions
remain complete. Excluded files do not contribute lexer-derived line totals, API coverage,
file-attributed findings, or file-attributed rankings. Module coupling and other module-wide facts
remain because they have no single source to remove. `files` is therefore the compiled input count;
`analyzedFiles` and `excludedFiles` make the policy boundary explicit, and every output format lists
the matched files and reasons.

Configuration never changes cached measurements and is deliberately absent from the
measurement-cache key: editing policy takes effect immediately on a warm run. Reports include the
effective rule state, limits, exclusions, and policy digest. Nothing fails the build unless a
caller supplies `--fail-on` or `--fail-on-new`.

If you change policy after `init`, recapture `metrics-baseline.json` with `--format json` before
committing: baseline comparison deliberately rejects reports produced under different policy.

## What the numbers mean

The default thresholds are checked against pinned real-world projects, including the compiler's
own Prelude. See the [calibration report](docs/CALIBRATION.md) for the corpus, distributions,
false-positive review, timings, and rated follow-up suggestions.

Three things get measured, and where each comes from is deliberate:

- **From the compiler's typed AST** — definitions, modules, local definitions, declared
  effects, effect-handler structure, branch complexity, nesting depth, return shape, formal
  parameter names and types, documentation, Datalog rules and facts, and module coupling. Counting
  `def` by scanning text gets comments, strings and nested definitions wrong, which is the reason
  this plugin exists.
- **From the compiler's lexer** — code, comment, doc-comment and blank lines, and tokens per
  line. A line with code and a trailing comment is code; a line inside a block comment is
  not.
- **From thresholds over both** — the findings.

Ten measures are worth knowing about because they catch what totals hide:

**Cognitive complexity is nesting-weighted.** Five nested conditions cost more than five
consecutive ones. Divided by lexer-confirmed code lines, it separates *long* from *hard*: a
hundred readable lines and ten dense ones can total the same, and the second is the one worth
opening. Blank and comment-only padding cannot improve the ratio. It is the `densest` ranking
and the `dense` finding. Rankings show every definition, but only definitions with at least four
code lines are eligible for a `dense` finding; a tiny branch-heavy helper is useful context, not
actionable density debt. Human reports mark each ranking entry's rule eligibility, and native JSON
carries `eligible` plus an `ineligibilityReason`; `true` means no structural prerequisite excludes
the entry, not that it crossed a threshold. SARIF carries the minimum-size condition in its rule
metadata.

**FlixDoc signature load measures the generated API, not source wrapping.** FlixDoc renders an
outer formal-parameter span as `(name: Type, ...)`; `flixdocParameterCharacters` counts its Unicode
characters exactly as the compiler formats the types. Public production functions over 140 are a
`noisy-flixdoc-parameters` note and appear in the `longest-flixdoc-parameters` ranking. The pinned
corpus has a median of 33, p95 of 105, and 29 outliers over 140—including one-parameter functions
whose type alone renders at 146–194 characters—so this is not another parameter-count rule.
`flixdocResultCharacters` separately measures the compiler-formatted result type and
`longest-flixdoc-result` ranks it; result width remains contextual rather than a finding.

**Redundant parameter prose is deliberately narrow.** `parameterDocEntries` recognizes Markdown
list items such as ``- `input`: ...`` only when `input` is an actual outer formal parameter.
`redundantParameterDocEntries` counts entries whose descriptions contain only that name and
boilerplate such as “the given argument”; two produce a `redundant-parameter-doc` note. Free prose,
unrelated named lists, and useful descriptions are not guessed at. The signature already supplies
names and types; documentation should add constraints, relationships, or behavior.

**Effect-surface width measures capabilities promised to callers.** `effectCount` is the size of
the compiler-normalized declared effect set; pure definitions are zero. The
`widest-effect-surface` ranking retains the effect names in native JSON so a broad orchestration
boundary is inspectable rather than reduced to a number. It is a measurement, not a finding:
combining several effects is often exactly an application's job.

**Effect-handler metrics describe implementation shape without declaring debt.** Native JSON
records four per-definition values: `handlers` counts handler literals, `handledOperations` sums
their operation clauses, `maxHandlerOperations` retains the widest single handler, and
`resumptions` counts direct calls to each clause's continuation parameter. The continuation is
the final compiler-typed formal; invoking an alias is deliberately not guessed to be a resumption.
These values do not change cognitive complexity and currently produce no ranking or finding. The
[calibration corpus](docs/CALIBRATION.md#effect-handler-distribution) is too concentrated in seven
definitions to justify a universal threshold.

**Effect declarations retain their compiler-typed operation surface.** Native JSON includes a
deterministically ordered `effectDeclarations` list with each qualified name, source location,
type-parameter count, and source-ordered operations as `{name, arity}` records. It also supplies
derived `operationCount` and `maxOperationArity` values. Nullary operations have arity zero; the
adapter uses typed formal parameters rather than parsing declarations. The project-wide `effects`
total remains the declaration count. These facts currently produce no ranking or finding.

**Instantiated effect detail is separate from capability width.** Each definition's native JSON
includes `effectDetails` entries with a constructor name, `argumentCount`, and compiler-rendered
`arguments`. Thus `State[Int32]` and `State[String]` remain one `State` capability apiece while a
consumer can distinguish their instantiations. An effect mentioned inside an argument is not added
to the surrounding capability set. Compiler families without polymorphic effects emit the same
constructor names with empty argument lists. This context has no ranking, finding, or threshold.

**Datalog dependency breadth measures relations read by derived rules.**
`datalogDependencyBreadth` is the number of distinct relational predicate names appearing in the
bodies of a definition's constraints. Repeated atoms count once, recursive reads count, and facts,
guards, and functional predicates do not inflate it. `widest-datalog-dependency` ranks the
definitions with the broadest relation dependency surface; no threshold turns that context into
debt. `datalogDependencyDepth` counts predicate levels on the longest path after mutually
recursive predicates are collapsed into one component, so cycles cannot make depth infinite;
facts-only definitions are zero. `recursiveDatalogPredicates` retains the sorted cycle members.
The `deepest-datalog-dependency` and `most-recursive-datalog` rankings expose both dimensions.

**Fan-in estimates definition-call change impact.** `highest-change-impact` ranks modules by how
many other project modules directly call their definitions. It uses the same resolved call graph
as coupling, but reverses the question from “how many modules does this one call?” to “how many
modules may need review if this one changes?” The label always says definition-call fan-in because
type, trait, effect, and data dependencies are outside this deliberately narrow graph.

**Parameters and crammed lines are attributed to the local definition that owns them.** In
the sample above, `Json.size.loop` is blamed for its own crammed line — not `Json.size`, the
enclosing definition, which is where a text scanner would send you.

Tests are judged differently rather than exempted: a long test is usually a table of cases,
and an undocumented test is not a gap in a public API.

Full details of which number comes from where: [docs/COMPILER-SDK.md](docs/COMPILER-SDK.md).
API docs: [wstein.github.io/flixw-metrics](https://wstein.github.io/flixw-metrics/).

## It is fast the second time

A cold run is a few seconds — about 5 on the sample above — because the compiler type-checks
its own standard library before it reaches your code. A warm run is about 0.4s, which is
mostly JVM startup.

What is cached is the **measurements**, never the report: they are facts about your source
and cannot go stale while the key holds. Findings and formatting are recomputed every run,
so an adjusted threshold takes effect immediately instead of at the next cache miss. The key
covers your sources, `flix.toml`, the pinned compiler, this plugin's version, the plugin
artifact bytes, and two explicit fields from the bridge, the SDK version and the adapter family that
links against the compiler — change any of them and it recomputes. The move of the SDK classes to
`dev.flixw.sdk.bridge` changed the artifact bytes, so entries written before it are not reused once. The artifact fingerprint also prevents
two local `development` builds from sharing stale measurements. Every cache failure is a miss,
never a stale answer.

Entries live where flixw says (`FLIXW_PLUGIN_CACHE`) and go away with the plugin.

## Safety

A SHA-256 proves an artifact has the bytes you expected. It does **not** make a plugin safe:
plugins are unsandboxed code running as their caller, and flixw prints that warning on every
invocation, not only at install.

This plugin reads your source through the compiler flixw already verified. It does not
download a compiler or choose one. Measuring does run that compiler's own project bootstrap
(`Bootstrap.bootstrap`, `Flix0761Adapter.scala:60`), which resolves the project's declared
dependencies. Observed with Flix 0.77.0 through the plugin, on a project without dependencies:
it printed `Downloading Flix dependencies` and
`Running Maven dependency resolver` on stderr and created `lib/` and `packages.lock` in the project
directory. With declared dependencies it may download them. Whether `./flixw check` does the same
was not compared.

## Supported compilers

Flix 0.60.0 through 0.81.0 is verified, with gaps: the releases are listed in the
[compatibility matrix](https://github.com/wstein/flixw-plugin-sdk/blob/93cb81d51a36e09471a1624b099f34020be5f941/flix-bridge/docs/compatibility/README.md) of the SDK, whose machine-readable source is
`flix-bridge/resources/dev/flixw/sdk/bridge/versions.json` (the releases, their SHA-256 digests, their
adapter family and the two rejected releases). Verified means that the
bytecode-derived gate accepts the release and that a packaged integration checkpoint for it passes in
`scripts/test-compiler-compatibility.sh`; semantic fixture, span and corpus evidence differs per
release, see the matrix. The adapter families and the releases each one
serves are listed in [docs/COMPILER-SDK.md](docs/COMPILER-SDK.md). Each family is compiled in an
isolated `adapter.flixNNNN` Mill module against the oldest verified release of that family; the
adapters are the SDK's (`dev.flixw.sdk.bridge.adapter`, pinned in `sdk-source.properties`) and ship
together in `plugin.jar`. The
compiler-neutral `plugin` module has no Flix jar on its compile class path.

The first plugin release that lists a Flix release as verified (from `docs/releases/` and the tagged
sources):

| Flix | First plugin release |
| --- | --- |
| 0.60.0, 0.61.0, 0.65.0, 0.66.1, 0.67.1, 0.67.2, 0.68.0, 0.75.2, 0.75.3, 0.76.0 | 0.3.0 |
| 0.76.1 | 0.5.0 |
| 0.77.0 | 0.6.0 |
| 0.78.0, 0.79.0, 0.80.0, 0.81.0 | [0.7.0](https://github.com/wstein/flixw-metrics/releases/tag/v0.7.0) |

Plugin 0.2.0 already ran on Flix 0.75.3, its pin, but listed only "0.75.x". Plugin 0.6.0 does not
list Flix 0.78.0, 0.79.0, 0.80.0 or 0.81.0. It has no unknown-release warning and no `Flix0761Adapter` position
compensation for 0.79.0, and it has not been tested on those releases. Everything below
that mentions 0.78.0, 0.79.0, 0.80.0, 0.81.0, the warning or the position compensation describes the repository
head and the published 0.7.0 release, not 0.6.0.

The plugin's own version follows its independent SemVer lifecycle because analyzer behavior,
rules, formats, and schemas do not share the compiler's release cadence. The engine reads the
compiler's internal AST, which carries no
compatibility promise, so each adapter family is compiled against the oldest release of its family
and the plugin checks what is actually in front of it before running:

```console
$ ./flixw metrics capabilities
{
  "compilerJar": "/Users/you/Library/Caches/flixw/compilers/flix-0.77.0-20007d79....jar",
  "hasFlixApi": true,
  "hasEngineApi": true,
  "hasNativeMetrics": false,
  "missing": []
}
```

An unsupported compiler gets a sentence naming what is missing, rather than a wrong number
or a stack trace. Supporting another Flix generation is one adapter class; release-specific
evidence lives in the SDK's [compatibility records](https://github.com/wstein/flixw-plugin-sdk/blob/93cb81d51a36e09471a1624b099f34020be5f941/flix-bridge/docs/compatibility/README.md), and the
boundary itself is described in [docs/COMPILER-SDK.md](docs/COMPILER-SDK.md).

The full test suite locks the lower boundary by requiring 0.59.0 to fail the derived AST gate. It
also locks the independently broken 0.66.0 Java-runtime artifact and runs packaged integration
with every verified release.
A release that is not verified may still link, but it is unsupported until its own compatibility
investigation is recorded. If it links, it is loaded with one warning line on stderr saying it has no
checkpoint, whether it is older or newer than the verified releases. A jar whose file name carries no
readable version (a prerelease, `flix.jar`, or a `FLIX_JAR` override or local build named that way) gets the
warning that the version cannot be read; if it does not link, it is refused
with exit 2 and a list of the missing members. [Other compilers](docs/COMPILER-SDK.md#other-compilers)
lists the cases with their exit codes and the exact warning text. A fork whose base version is
verified is not warned about, and its behavior is not checked; detecting a fork is follow-up work in
[#24](https://github.com/wstein/flixw-metrics/issues/24).

**Definition positions.** On the releases served by `Flix0761Adapter` (0.76.1 through 0.79.0) and
`Flix0800Adapter` (0.80.0–0.81.0), a
definition's `line` is the first line of its doc comment and its span ends after the comments that
directly follow its last token. Flix 0.79.0 itself starts a documented definition at its `def` line
and ends it at its last token; the adapters restore the earlier convention (the span comparison in
`scripts/test-compiler-compatibility.sh` measures one project identically on 0.77.0 through 0.81.0), see
[the Flix 0.79.0 record](https://github.com/wstein/flixw-plugin-sdk/blob/93cb81d51a36e09471a1624b099f34020be5f941/flix-bridge/docs/compatibility/flix-0.79.0.md). The older adapter families use
the location the compiler reports, and their positions were not compared across releases.
SARIF regions use the same lines: a finding gets a region only when it has a line, `startLine` is
that line, and `endLine` is the last line of the definition when that line is the definition's
`line` (`definition-too-long`, for example), otherwise `startLine` again (`crammed-line` inside
the body). A module-level finding has no `locations` entry.

## Building it yourself

```console
sh scripts/test.sh                 # lint, build, tests
sh scripts/package.sh <version>    # reproducible dist/plugin.jar and dist/SHA256SUMS
sh scripts/validate-report-schema.sh # packaged fixture report against the published schema
sh scripts/calibrate-corpus.sh /tmp/flixw-calibration-results
sh scripts/measure-performance.sh /tmp/flixw-performance.json
```

`./mill` bootstraps the pinned build tool, and `scripts/fetch-flix.sh` downloads the oldest Flix
release of each adapter family, the 0.77.0 test pin and the 0.76.0 test jar, and checks every
digest against the SDK's `versions.json` — so "it builds here" means something. The build needs the
pinned SDK checkout (`FLIXW_SDK_SOURCE`, see `sdk-source.properties`).

The corpus command is the slower, networked dogfood check, so it is scheduled weekly rather than
run on every pull request. It clones only the full commits recorded in
[`calibration/corpus.json`](calibration/corpus.json), rejects any metric drift, and leaves complete
JSON reports in the requested output directory. Each compiler-backed target is immediately measured
again through the warm-cache `--view changes` path; the run fails unless that compact comparison is
empty. Prelude uses its dedicated standard-library harness and is the sole exception. See the
[calibration report](docs/CALIBRATION.md#reproducing-the-pinned-corpus) for offline reuse and the
intentional-update procedure.

The performance command runs five cold and five warm packaged-plugin samples, records every timing,
and checks cold median, warm median, and warm/cold ratio against
[`calibration/performance-budget.json`](calibration/performance-budget.json). The scheduled workflow
retains those measurements, making budget changes reviewable against CI history rather than a
single favorable run.

Packaging fixes the ZIP entry order and timestamps, so the same source, toolchain, and version
produce the same JAR bytes. The digest under [Install](#install) remains the published artifact's
and is what installations should verify against.

## Community

See [CONTRIBUTING.md](CONTRIBUTING.md) before proposing a change and [SUPPORT.md](SUPPORT.md) when
reporting a problem. Report security vulnerabilities privately according to
[SECURITY.md](SECURITY.md). Participation is governed by the
[Code of Conduct](CODE_OF_CONDUCT.md).

## License

Apache-2.0. See [LICENSE](LICENSE).
