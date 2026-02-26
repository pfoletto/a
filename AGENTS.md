# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **Grails 3.0.4** CRUD web application ("Lotto") built with Groovy, Gradle 2.3, and Spring Boot. It uses an H2 in-memory database for dev/test.

### JDK Requirement

**Requires JDK 8.** Gradle 2.3 and Grails 3.0.4 are incompatible with Java 9+. Temurin JDK 8 must be installed from the Adoptium repository. Set `JAVA_HOME=/usr/lib/jvm/temurin-8-jdk-amd64` before running any Gradle commands.

### Key Commands

| Task | Command |
|---|---|
| Build (skip tests) | `JAVA_HOME=/usr/lib/jvm/temurin-8-jdk-amd64 ./gradlew assemble` |
| Run tests | `JAVA_HOME=/usr/lib/jvm/temurin-8-jdk-amd64 ./gradlew test` |
| Start dev server | `JAVA_HOME=/usr/lib/jvm/temurin-8-jdk-amd64 ./gradlew bootRun` |
| Dev server URL | `http://localhost:8080` |
| CRUD endpoint | `http://localhost:8080/lotto/index` |

### Known Issues / Gotchas

- **Broken geb artifact**: The `org.grails.plugins:geb:1.0.0` jar is no longer available from `repo.grails.org` (returns a 33-byte error file). The update script creates a valid empty jar placeholder so that Gradle's test classpath scanning does not fail. This only affects the geb functional testing library; the unit tests (Spock) work fine.
- **Pre-existing test failures**: 4 of 8 tests fail by design in the repository (`LottoSpec` has `true == false`, and `LottoControllerSpec.populateValidParams` is unimplemented). This is not an environment issue.
- **No lint tool**: There is no separate linter configured; Groovy compilation via `./gradlew compileGroovy` serves as the closest equivalent.
- **GSP fields plugin**: The `<f:all>` and `<f:display>` tags in GSP views may not render input fields in the browser. Backend CRUD works correctly via HTTP POST regardless.
