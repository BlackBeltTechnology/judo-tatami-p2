# Site Packaging Specification

## Purpose

Packages the generated P2 repository (`target/repository/`) into a distributable ZIP archive using the `maven-assembly-plugin`, producing an artifact that can be uploaded to Maven Central or used as an offline Eclipse update site.

## Architecture

The assembly descriptor at `src/assembly/assembly.xml` defines a single ZIP format output. It includes the entire contents of `target/repository/` at the root of the archive (no base directory). The assembly execution is bound to the `package` phase with id `compress`.

## Requirements

### Requirement: ZIP archive generation

The build SHALL produce a ZIP file containing the complete P2 repository at `target/judo-tatami-p2-<version>-site.zip`.

#### Scenario: ZIP archive created during package phase

- **GIVEN** the P2 repository has been generated in `target/repository/`
- **WHEN** the `package` phase completes
- **THEN** `target/judo-tatami-p2-${version}-site.zip` exists and contains all files from `target/repository/`

### Requirement: Flat archive structure

The ZIP archive SHALL contain P2 repository files at the root level without a wrapping base directory, so Eclipse can consume it directly via `jar:` URL scheme.

#### Scenario: No base directory in ZIP

- **GIVEN** `assembly.xml` specifies `<includeBaseDirectory>false</includeBaseDirectory>`
- **WHEN** the ZIP is extracted
- **THEN** `content.jar`, `artifacts.jar`, `features/`, and `plugins/` are at the root level

### Requirement: Installable via Eclipse URL

The ZIP archive SHALL be usable as an Eclipse update site by pointing Eclipse at the ZIP URL.

#### Scenario: Eclipse installation from Maven Central ZIP

- **WHEN** a user configures Eclipse with URL `http://repo1.maven.org/maven2/hu/blackbelt/eclipse/judo-tatami-p2/<VERSION>/judo-tatami-p2-<VERSION>-site.zip!/`
- **THEN** Eclipse can browse and install the features from the archive
