# Development Version and Branch Handling

This document describes the branching strategy, version numbering policy, and CI/CD workflows used by the Judo Tatami P2 project. All JUDO NG modules follow the same GitFlow-based model.

## Branches

The branching model is based on [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). Each branch type serves a specific purpose in the development lifecycle:

| Branch Pattern | Base Branch | Purpose |
|----------------|-------------|---------|
| `develop` | — | Main development branch; always contains latest development sources |
| `feature/JNG-NNN_summary` | `develop` | New features for the next release |
| `(release/)X.Y.Z` | `develop` | Stabilization branch for an upcoming release (`release/` prefix reserved for CI) |
| `bugfix/JNG-NNN_summary` | release branch | Fixes applied during release testing (before merge to master) |
| `support/JNG-NNN_summary` | release branch | Minor updates to a previous release; merged back to release branch |
| `master` | — | Latest released production sources |
| `hotfix/JNG-NNN_summary` | `master` | Emergency fixes applied to both release and master |

### Branch Flow

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "dev-1"
    branch feature/JNG-1
    commit id: "feat-1a"
    commit id: "feat-1b"
    checkout develop
    merge feature/JNG-1 id: "merge-feat-1"
    branch feature/JNG-3
    commit id: "feat-3"
    checkout develop
    merge feature/JNG-3 id: "merge-feat-3"
    branch release/1.0-beta1
    commit id: "rc-1"
    branch bugfix/JNG-4
    commit id: "bugfix-4"
    checkout release/1.0-beta1
    merge bugfix/JNG-4 id: "merge-bugfix"
    checkout develop
    merge release/1.0-beta1 id: "merge-release"
    checkout master
    merge release/1.0-beta1 id: "release-1.0"
```

## Version Numbers

Version numbers follow **semantic versioning** with these rules:

| Event | Version Action |
|-------|---------------|
| Start a `feature/` branch | No version change |
| Start a `release/` branch | Increment 2nd number on `develop` |
| Start a `bugfix/` branch | No version change (applied on release branches before merging to master) |
| Start a `support/` branch | Increment 3rd number |
| Start a `hotfix/` branch | Increment 4th number |

On `develop` and `feature/` branches, built versions include a dynamic suffix:

```
<major>.<minor>.<qualifier>.<YYYYMMDD_HHmmss>_<commitHash>_<branchName>
```

Example: `1.0.0.20260225_143500_abc1234_develop`

On `master` and `release/` branches, versions are clean: `<major>.<minor>.<qualifier>`

## GitHub Actions Workflows

The CI/CD pipeline is split across several GitHub Actions workflows that trigger each other.

### build.yml — Build and Deploy

This is the primary workflow, triggered on pushes to `develop` and pull requests to `develop`, `master`, `increment/*`, and `release/*` branches.

```mermaid
flowchart TD
    A["Push on develop<br/>or PR on develop/master/increment/release"] --> B{Branch type?}
    B -->|master, release/*| C["Version from pom.xml<br/>(without -SNAPSHOT)"]
    B -->|develop, increment/*| D["Version: major.minor.qualifier<br/>.date_commitId_branchName"]
    C --> E[Build and deploy to Nexus]
    D --> E
    E --> F["Create git tag<br/>v&lt;version&gt;"]
    F --> G{Branch type?}
    G -->|increment/*, release/*| H["Create tag merge-pr/&lt;version&gt;"]
    H --> I["Trigger merge-pr-tagged.yml"]
    G -->|develop| J[Build changelog]
    J --> K["Create GitHub prerelease<br/>with changelog"]
```

### merge-pr-tagged.yml — Auto-merge PRs

Triggered when a `merge-pr/*` tag is pushed. Determines whether to merge to master (for release versions) or squash to develop (for development versions).

```mermaid
flowchart TD
    A["Push on merge-pr/* tag"] --> B["Extract version from tag"]
    B --> C{Version format?}
    C -->|"major.minor.qualifier<br/>(release)"| D[Merge PR to master]
    D --> E[Trigger create-release-on-master.yml]
    C -->|"Other<br/>(development)"| F[Squash PR to develop]
    F --> G[Trigger build.yml]
    E --> H["Delete merge-pr/&lt;version&gt; tag"]
    G --> H
```

### create-release-on-master.yml — Create Production Release

Triggered on pushes to `master`. Creates a GitHub release (marked as "latest") with a generated changelog.

```mermaid
flowchart TD
    A[Push on master] --> B[Get version from tag]
    B --> C[Build changelog]
    C --> D["Create GitHub release (latest)<br/>with changelog"]
```

### release.yml — Start a Release

Manually triggered workflow that orchestrates the release process. Accepts an optional version parameter (`auto` uses the version from `pom.xml`).

```mermaid
flowchart TD
    A["Manual trigger<br/>with version (or 'auto')"] --> B{Version?}
    B -->|auto| C["Read version from pom.xml<br/>(without -SNAPSHOT)"]
    B -->|specified| D[Use given version]
    C --> E[Calculate next version<br/>qualifier + 1]
    D --> E
    E --> F["Create PR → master<br/>with release version"]
    E --> G["Create PR → develop<br/>with next version"]
    F --> H[Trigger build.yml]
    G --> I[Trigger build.yml]
```

## Development Rules

> **Important:** There is no commit without a JIRA ticket number.

Every pull request and commit must reference a `JNG-xxx` ticket from the [JIRA board](https://blackbelt.atlassian.net/jira/dashboards).
