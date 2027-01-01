# Judo Tatami P2 Site - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-tatami-p2
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21 (Zulu distribution)
**Build System:** Maven 3.9.4 with Maven Wrapper (`./mvnw`)

1. Builds an Eclipse P2 update site that packages Judo Tatami framework artifacts as installable Eclipse features
2. Aggregates `judo-tatami-core`, `judo-tatami-client` (ESM2UI), and `emfjson-jackson` into OSGi-compatible P2 features with source bundles
3. Produces a distributable ZIP archive of the P2 repository for offline installation or hosting on Nexus
4. Uses CI-friendly versioning (`${revision}` + `flatten-maven-plugin`) for automated builds across GitFlow branches

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-tatami-p2/
├── pom.xml                  # All build logic: features, assembly, profiles, dependencies
├── category.xml             # P2 site category definitions shown in Eclipse update UI
├── src/assembly/
│   └── assembly.xml         # Packages target/repository/ into a ZIP
├── .mvn/
│   ├── wrapper/             # Maven wrapper (3.9.4)
│   ├── extensions.xml       # Wagon WebDAV for P2 upload
│   └── jvm.config           # -Xms1024m -Xmx2048m
├── .github/
│   ├── workflows/           # CI/CD (build, release, merge, etc.)
│   ├── CIFLOW.md            # Branching and CI documentation
│   └── ISSUE_TEMPLATE/      # Bug, feature, docs templates
├── logback-test.xml         # Test logging config (INFO level)
└── openspec/                # OpenSpec workflow configuration
```

## Core Modules

This is a **single-module** project with `pom` packaging — there are no submodules. All configuration is in the root `pom.xml`.

### P2 Features Defined

| Feature ID | Source Artifact | Description |
|------------|----------------|-------------|
| `hu.blackbelt.judo.tatami.core.feature` | `judo-tatami-core` | Core Tatami framework for model-driven transformations |
| `hu.blackbelt.judo.tatami.esm2ui.feature` | `judo-tatami-esm2ui` (client) | ESM-to-UI code generation support |
| `org.eclipse.emfcloud.emfjson-jackson.feature` | `emfjson-jackson 2.2.0` | Eclipse EMF JSON serialization via Jackson |

Each feature also generates a corresponding `-source` feature with source bundles.

## Technology Stack

### Core Technologies

- **p2-maven-plugin 2.1.0** — Converts Maven artifacts into an Eclipse P2 repository with OSGi feature definitions
- **Eclipse P2 / Equinox** — Eclipse's provisioning system; the output format of this project
- **Eclipse EMF** — Meta-model framework used by the bundled Tatami artifacts
- **OSGi** — Module system underlying Eclipse plugins; all bundled artifacts are OSGi bundles

### Build & Quality

- **Maven 3.9.4** — Build orchestration (wrapper included)
- **flatten-maven-plugin 1.1.0** — Resolves `${revision}` for CI-friendly versioning
- **maven-assembly-plugin 2.5.3** — Packages the P2 site as a ZIP
- **JaCoCo 0.8.16** — Code coverage measurement
- **SonarQube 3.9.1** — Code quality analysis integration
- **Wagon WebDAV (Jackrabbit 3.5.2)** — Uploads P2 site to Nexus via WebDAV
- **sign-maven-plugin 1.1.0** — GPG artifact signing

## Build Commands

```bash
# Full build — generates P2 site in target/repository/ and packages as ZIP
./mvnw clean install

# Run tests only
./mvnw clean test

# Check project version
./mvnw org.apache.maven.plugins:maven-help-plugin:3.2.0:evaluate \
  -Dtycho.mode=maven -DskipModules=true \
  -Dexpression=project.version -q -DforceStdout

# Build with specific version (used by CI)
./mvnw -B -Drevision=1.0.0 clean install

# Deploy to Judo NG Nexus
./mvnw -B -Drevision=<VERSION> -Psign-artifacts,release-judong deploy

# Deploy P2 site to Nexus P2 repository
./mvnw -B -Drevision=<VERSION> -Dtycho.mode=maven \
  -Prelease-dummy,release-p2-judong -DdeployOnly -DskipTests=true deploy
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `sign-artifacts` | GPG-sign all artifacts using `sign-maven-plugin` |
| `release-dummy` | Deploy to local `/tmp/` directory (for testing) |
| `release-judong` | Deploy to Judo NG Nexus (`nexus.judo.technology`) |
| `release-central` | Deploy to Maven Central via Sonatype OSSRH |
| `release-p2-judong` | Upload P2 site to Nexus P2 repository via WebDAV |
| `generate-github-asciidoc-diagrams` | Generate documentation diagrams from AsciiDoc sources |
| `update-source-code-license` | Update EPL-2.0 license headers in source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | All build logic: P2 feature definitions, assembly, profiles, dependency versions |
| `category.xml` | Eclipse P2 site categories — controls how features appear in Eclipse's Install UI |
| `src/assembly/assembly.xml` | Assembly descriptor: packages `target/repository/` as a ZIP |
| `.mvn/jvm.config` | JVM memory settings: `-Xms1024m -Xmx2048m` |
| `.mvn/extensions.xml` | Maven extensions: Wagon WebDAV for P2 site upload |
| `logback-test.xml` | Test-time logging configuration (INFO level, console output) |

## Development Environment

**Required:**
- Java 21 JDK (Zulu distribution)
- Maven 3.9.4+ (wrapper included — use `./mvnw`)

**JVM Configuration:** Automatically set via `.mvn/jvm.config` (1–2 GB heap).

**Surefire Configuration:** Tests run with `--add-opens` flags for Java module system compatibility and UTF-8 encoding.

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** `${revision}` property resolved by `flatten-maven-plugin`; default `1.0.0-SNAPSHOT`
- **Branch Naming:** `feature/JNG-NNN_summary`, `bugfix/JNG-NNN_summary`, `release/X.Y.Z`, `hotfix/JNG-NNN_summary`
- **Commit Rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **CI Versioning:** Development branches get timestamped versions (`1.0.0.20260225_143500_abc1234_develop`); release branches get clean versions (`1.0.0`)
- **CI Runner:** Builds execute on `judong` custom runner (not GitHub-hosted)

## Important Notes

1. **No Java source code** — this is purely a build/packaging project. Changes involve editing `pom.xml` (dependencies, feature definitions) or `category.xml` (P2 categories)
2. **Updating bundled artifact versions** — change `judo-tatami-core-version` or `judo-tatami-client-version` properties in `pom.xml`
3. **Adding a new P2 feature** — add a `<feature>` block inside `<featureDefinitions>` in `pom.xml` and a corresponding entry in `category.xml`
4. **P2 site output** — built to `target/repository/`; the ZIP is `target/judo-tatami-p2-<version>-site.zip`
5. **All deployment is profile-gated** — nothing deploys without explicitly activating a release profile

## Related Documentation

- [README.md](README.md) — Project overview and installation instructions
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup and contribution guidelines
- [CI/CD Flow](.github/CIFLOW.md) — Branching strategy, version numbering, GitHub Actions workflows

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
