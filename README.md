# Judo Tatami P2 Site

An Eclipse P2 update site that aggregates and packages [Judo Tatami](https://github.com/BlackBeltTechnology/judo-tatami-core) framework dependencies for installation into Eclipse-based IDEs.

## What This Project Does

This repository builds an Eclipse P2 repository (update site) containing pre-built OSGi bundles from the Judo Tatami framework. It does **not** contain Java source code — it uses the [p2-maven-plugin](https://github.com/reficio/p2-maven-plugin) to repackage Maven artifacts as Eclipse features.

The P2 site includes these installable features:

| Feature | Description |
|---------|-------------|
| `hu.blackbelt.judo.tatami.core.feature` | Core Tatami framework for model transformations |
| `hu.blackbelt.judo.tatami.esm2ui.feature` | ESM-to-UI transformation support |
| `org.eclipse.emfcloud.emfjson-jackson.feature` | EMF JSON serialization via Jackson |

Source features (with `-source` suffix) are also generated for each.

## Installation

Point your Eclipse installation at the P2 site ZIP from Maven Central:

```
http://repo1.maven.org/maven2/hu/blackbelt/eclipse/judo-tatami-p2/${VERSION}/judo-tatami-p2-${VERSION}-site.zip!/
```

Or use the uncompressed repository URL directly.

## Build Architecture

```mermaid
flowchart LR
    subgraph Inputs
        TC[judo-tatami-core<br/>Maven artifact]
        TE[judo-tatami-esm2ui<br/>Maven artifact]
        EJ[emfjson-jackson<br/>Maven artifact]
    end
    subgraph Build["Maven Build (p2-maven-plugin)"]
        P2[P2 Repository<br/>target/repository/]
    end
    subgraph Outputs
        ZIP[site.zip<br/>Installable P2 archive]
        NEXUS[Nexus P2 Repository<br/>nexus.judo.technology]
    end
    TC --> P2
    TE --> P2
    EJ --> P2
    P2 --> ZIP
    P2 --> NEXUS
```

## Build Commands

```bash
# Full build (generates P2 site + ZIP)
./mvnw clean install

# Run tests only
./mvnw clean test

# Check current project version
./mvnw org.apache.maven.plugins:maven-help-plugin:3.2.0:evaluate \
  -Dtycho.mode=maven -DskipModules=true \
  -Dexpression=project.version -q -DforceStdout
```

> **Note:** Requires **JDK 21** (Zulu distribution). Maven wrapper (`./mvnw`) is included.

## Dependency Graph

```mermaid
graph TD
    subgraph External["External Dependencies"]
        TatamiCore["judo-tatami-core"]
        TatamiClient["judo-tatami-client (esm2ui)"]
        EmfJson["emfjson-jackson 2.2.0"]
    end
    subgraph Build_Tools["Build Tooling"]
        P2Plugin["p2-maven-plugin 2.1.0"]
        Assembly["maven-assembly-plugin"]
        Flatten["flatten-maven-plugin"]
    end
    subgraph Output["Output"]
        P2Site["Eclipse P2 Update Site"]
    end
    TatamiCore --> P2Plugin
    TatamiClient --> P2Plugin
    EmfJson --> P2Plugin
    P2Plugin --> P2Site
    P2Site --> Assembly
    Assembly -->|ZIP| P2Site
```

## Related Documentation

- [Contributing Guide](CONTRIBUTING.md) — development requirements, submission guidelines
- [CI/CD Flow](.github/CIFLOW.md) — branching strategy, version numbering, GitHub Actions workflows
