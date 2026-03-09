# P2 Site Generation Specification

## Purpose

Generates an Eclipse P2 update site from Maven artifacts using the `p2-maven-plugin`, converting specified dependencies into OSGi-compatible Eclipse features with category metadata.

## Architecture

The P2 site generation is configured entirely in `pom.xml` via the `p2-maven-plugin` (v2.1.0) execution bound to the `package` phase. Feature definitions reference Maven coordinates for `judo-tatami-core`, `judo-tatami-esm2ui`, and `emfjson-jackson`. The `category.xml` file defines how features are organized in the Eclipse Install UI. Output is written to `target/repository/`.

### Feature Definitions

| Feature ID | Source Artifact | Version Property |
|------------|----------------|-----------------|
| `hu.blackbelt.judo.tatami.core.feature` | `hu.blackbelt.judo.tatami:judo-tatami-core` | `judo-tatami-core-version` |
| `hu.blackbelt.judo.tatami.esm2ui.feature` | `hu.blackbelt.judo.tatami:judo-tatami-esm2ui` | `judo-tatami-client-version` |
| `org.eclipse.emfcloud.emfjson-jackson.feature` | `org.eclipse.emfcloud:emfjson-jackson` | hardcoded `2.2.0` |

## Requirements

### Requirement: P2 repository generation from Maven artifacts

The build SHALL produce a valid Eclipse P2 repository in `target/repository/` during the `package` phase.

#### Scenario: Successful P2 site build

- **GIVEN** the `pom.xml` defines feature definitions referencing valid Maven artifacts
- **WHEN** `./mvnw clean package` is executed
- **THEN** `target/repository/` contains a valid P2 repository with `content.jar`, `artifacts.jar`, `features/`, and `plugins/` directories

### Requirement: Eclipse feature generation with source bundles

Each feature definition with `generateSourceFeature` set to `true` SHALL produce both a runtime feature and a corresponding source feature.

#### Scenario: Source feature generation

- **GIVEN** a feature definition has `<generateSourceFeature>true</generateSourceFeature>` and `<source>true</source>` on its artifact
- **WHEN** the P2 site is built
- **THEN** both `<featureId>` and `<featureId>.source` features appear in `target/repository/features/`

### Requirement: Category metadata for Eclipse Install UI

The P2 site SHALL include category metadata from `category.xml` so that Eclipse displays features under meaningful category labels.

#### Scenario: Features appear under correct categories

- **GIVEN** `category.xml` maps `hu.blackbelt.judo.tatami.esm2ui.feature` to category `tatami_esm2ui`
- **WHEN** a user adds the P2 site in Eclipse
- **THEN** the feature appears under the "Judo Tatami ESM2UI" category label

### Requirement: Non-transitive dependency resolution

Each artifact in a feature definition with `<transitive>false</transitive>` SHALL be bundled without pulling in transitive Maven dependencies.

#### Scenario: Only declared artifacts are bundled

- **GIVEN** `judo-tatami-core` has transitive dependencies
- **WHEN** the feature specifies `<transitive>false</transitive>`
- **THEN** only the `judo-tatami-core` JAR is included in the feature, not its transitive dependencies
