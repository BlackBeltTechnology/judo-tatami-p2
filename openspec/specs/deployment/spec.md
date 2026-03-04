# Deployment Specification

## Purpose

Manages artifact deployment to multiple targets (Judo NG Nexus, Maven Central, and Nexus P2 repository) via Maven profiles, ensuring builds are only published when the correct profile is explicitly activated.

## Architecture

Deployment is controlled by mutually exclusive Maven profiles in `pom.xml`. The `release-judong` and `release-central` profiles configure `<distributionManagement>` for Maven artifact deployment. The `release-p2-judong` profile uses the `wagon-maven-plugin` to upload the raw P2 repository via WebDAV. The `release-dummy` profile deploys to a local `/tmp/` directory for testing. Artifact signing is handled by the separate `sign-artifacts` profile using `sign-maven-plugin`.

### Deployment Targets

| Profile | Target | Protocol |
|---------|--------|----------|
| `release-judong` | `nexus.judo.technology` (snapshots) | HTTPS |
| `release-central` | Maven Central via Sonatype OSSRH | HTTPS |
| `release-p2-judong` | `nexus.judo.technology/repository/p2-judong/` | WebDAV |
| `release-dummy` | `/tmp/<groupId>-<artifactId>-<version>/` | File |

## Requirements

### Requirement: Profile-gated deployment

No artifacts SHALL be deployed to any remote repository unless a deployment profile is explicitly activated.

#### Scenario: Default build does not deploy remotely

- **GIVEN** no deployment profile is activated
- **WHEN** `./mvnw clean install` is executed
- **THEN** no artifacts are uploaded to Nexus or Maven Central

### Requirement: Nexus snapshot deployment

The `release-judong` profile SHALL deploy Maven artifacts to the Judo NG Nexus snapshot repository.

#### Scenario: Deploy to Judo NG Nexus

- **GIVEN** the `release-judong` profile is active
- **WHEN** `./mvnw -Prelease-judong deploy` is executed
- **THEN** artifacts are uploaded to `https://nexus.judo.technology/repository/maven-judong-snapshots/`

### Requirement: P2 site upload via WebDAV

The `release-p2-judong` profile SHALL upload the P2 repository directory tree to the Nexus P2 repository using WebDAV.

#### Scenario: P2 site upload

- **GIVEN** the `release-p2-judong` profile is active and `target/repository/` exists
- **WHEN** the `deploy` phase executes
- **THEN** the repository contents are uploaded to `dav:https://nexus.judo.technology/repository/p2-judong/judo-tatami-p2/<version>/`

### Requirement: Maven Central deployment with staging

The `release-central` profile SHALL deploy to Maven Central via Sonatype OSSRH with automatic release after staging close.

#### Scenario: Central deployment with auto-release

- **GIVEN** the `release-central` profile is active with valid Sonatype credentials
- **WHEN** `./mvnw -Prelease-central deploy` is executed
- **THEN** artifacts are staged to `oss.sonatype.org` and automatically released after the staging repository closes (within 15-minute timeout)

### Requirement: Artifact signing

The `sign-artifacts` profile SHALL GPG-sign all artifacts before deployment.

#### Scenario: Signed deployment

- **GIVEN** the `sign-artifacts` profile is active alongside a deployment profile
- **WHEN** `./mvnw -Psign-artifacts,release-judong deploy` is executed
- **THEN** all deployed artifacts have accompanying `.asc` signature files

### Requirement: Local test deployment

The `release-dummy` profile SHALL deploy to a local temporary directory for build verification without affecting remote repositories.

#### Scenario: Dummy deployment for testing

- **GIVEN** the `release-dummy` profile is active
- **WHEN** `./mvnw -Prelease-dummy deploy` is executed
- **THEN** artifacts are written to `/tmp/<groupId>-<artifactId>-<version>/maven-release/` (or `maven-snapshot/`)
