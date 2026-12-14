# Terracotta Build Logic & Plugins (`buildSrc`)

## Overview

The `buildSrc` directory contains shared Gradle build logic, convention plugins, and custom tooling used to build, verify, document, and publish all modules within `terracotta-utilities`.

---

## Key Components

- [`org.terracotta.java-conventions`](src/main/kotlin/org.terracotta.java-conventions.gradle.kts:8): Precompiled Kotlin DSL convention plugin configuring common Java compilation settings, code quality tools, licensing checks, and publication metadata.
- [`PlantUmlPlugin`](src/main/kotlin/org/terracotta/utilities/plugins/PlantUmlPlugin.kt:49): Gradle plugin that scans Java source files for embedded PlantUML diagram definitions and renders them into PNG images for Javadoc inclusion.
- [`PlantUmlTask`](src/main/kotlin/org/terracotta/utilities/plugins/PlantUmlPlugin.kt:117): Task generating diagrams using `net.sourceforge.plantuml.SourceFileReader` and wiring the generated image directory to the Gradle `Javadoc` task via `-sourcepath`.

---

## Convention Plugin Features

The `org.terracotta.java-conventions` plugin applies and standardizes:

1. **Java Compilation Baseline**:
   - `sourceCompatibility = JavaVersion.VERSION_1_8`
   - Strict compiler flags (`-Xlint:all`, `-Xlint:-options`, `-Werror`)
   - Sources and Javadoc JAR generation (`withSourcesJar()`, `withJavadocJar()`)

2. **Quality & Compliance Verification**:
   - **Checkstyle**: Enforces project code style using [`config/checkstyle.xml`](../config/checkstyle.xml).
   - **SpotBugs**: Configures static analysis with automated suppression on JDK 21+ to avoid ASM bytecode compatibility issues.
   - **Apache Rat**: Scans sources for valid Apache License 2.0 headers.

3. **Maven Publication & Signing**:
   - Injects standardized POM metadata (licenses, SCM URLs, developer info).
   - Attaches `LICENSE` and generated `pom.xml` under `META-INF/maven/${project.group}/${project.name}` in jars.
   - Configures GPG signing for release builds with CI in-memory key support (`ORG_GRADLE_PROJECT_signingKey`).

---

## Interactions & Dependencies

- **Dependencies**: Gradle Kotlin DSL API, `com.github.spotbugs.snom:spotbugs-gradle-plugin`, `org.nosphere.apache.rat:apache-rat-plugin`, `net.sourceforge.plantuml:plantuml`.
- **Applied By**:
  - [`:terracotta-utilities-tools`](../tools/README.md)
  - [`:terracotta-utilities-port-chooser`](../port-chooser/README.md)
  - [`:terracotta-utilities-test-tools`](../test-tools/README.md)
