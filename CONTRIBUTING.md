# Contributing to Judo Tatami P2

This guide covers everything you need to develop and contribute to the Judo Tatami P2 repository builder.

## Development Environment

Before contributing, ensure your environment meets the requirements defined in the parent [judo-community CONTRIBUTING guide](https://github.com/BlackBeltTechnology/judo-community/blob/develop/CONTRIBUTING.adoc).

| Requirement | Version |
|-------------|---------|
| **JDK** | 21 (Zulu distribution) |
| **Maven** | 3.9.4+ (wrapper included: `./mvnw`) |
| **JVM heap** | 1024m–2048m (configured in `.mvn/jvm.config`) |

## Project Structure

This project is a **P2 repository builder** — it has no Java source code. All configuration lives in the root `pom.xml`, which defines:

- Which Maven artifacts to package as Eclipse features (via `p2-maven-plugin`)
- How to assemble the P2 site into a distributable ZIP
- CI-friendly versioning via `${revision}` and `flatten-maven-plugin`

See `pom.xml` for full details.

## Build Commands

```bash
# Run tests
./mvnw clean test

# Full build (generates P2 site + ZIP in target/repository/)
./mvnw clean install
```

## Submitting Issues

Before filing a new issue, search the [issue tracker](https://github.com/BlackBeltTechnology/judo-tatami-p2/issues) — your problem may already be reported or resolved.

When reporting a bug, include:

- Output of `java -version` and `mvn -version`
- `pom.xml` or `.flattened-pom.xml` (if applicable)
- A minimal reproduction case that demonstrates the failure

File new issues using the [issue form](https://github.com/BlackBeltTechnology/judo-tatami-p2/issues/new/choose).

## Submitting Pull Requests

This project follows [GitHub's standard forking model](https://guides.github.com/activities/forking/). Fork the project and submit pull requests from your fork.

> **Important:** Every commit must reference a JIRA ticket number (`JNG-xxx`). See the [CI/CD Flow guide](.github/CIFLOW.md) for branching and versioning details.
