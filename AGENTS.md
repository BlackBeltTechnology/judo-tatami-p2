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
