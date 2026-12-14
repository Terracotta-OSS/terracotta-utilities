# Terracotta Test Tools (`:terracotta-utilities-test-tools`)

## Overview

The `test-tools` module provides testing utilities, diagnostic generators, JUnit 4 rules, Hamcrest matchers, Logback event capturers, and repeating test harnesses for unit and integration testing across the Terracotta ecosystem.

To allow consumers to use only the tooling they need without pulling unnecessary dependencies, the module is structured into **Gradle feature variants / capabilities** (`main`, `logback`, and `base`).

---

## Subsystems & Architecture

```mermaid
graph TD
    TestTools[terracotta-utilities-test-tools]
    
    TestTools --> Diagnostics[Diagnostics & Introspection]
    TestTools --> Repeating[Repeating & Flaky Test Runners]
    TestTools --> Rules[JUnit 4 Rules]
    TestTools --> Logging[Log Interception & Capture]
    TestTools --> Matchers[Hamcrest Matchers & Polling]

    Diagnostics --> DiagCls[Diagnostics<br/>Thread dumps & on-demand heap dumps]
    Diagnostics --> ByteCode[ByteCodeVersion<br/>Classfile language level detection]
    Diagnostics --> ModuleSupp[ModuleSupport<br/>Module openness verification]

    Repeating --> AbstractRepTest[AbstractRepeatingTest<br/>Isolated iterations & silent CI stream capture]
    Repeating --> RepListener[AbstractRepeatingRunListener<br/>Per-iteration lifecycle listener]

    Rules --> Retryer[TestRetryer<br/>Parameterized test retry rule]
    Rules --> TempFolder[TemporaryFolder<br/>Secure relocated JUnit 4 rule]

    Logging --> ConsoleCap[ConsoleAppenderCapture<br/>Thread-isolated MDC console interceptor]
    Logging --> ConnListApp[ConnectedListAppender<br/>Auto-wiring Logback ListAppender]

    Matchers --> Eventually[Eventually<br/>Time-bounded polling matcher & runner]
    Matchers --> ThrowsMatcher[ThrowsMatcher<br/>Exception throwing verification]
    Matchers --> CustomMatchers[Matchers<br/>Causes, sequences, byte arrays, optionals]
```

---

## Key Components

### Diagnostics & Runtime Introspection
- [`Diagnostics`](src/main/java/org/terracotta/utilities/test/Diagnostics.java:50): Produces full thread dumps with monitor and synchronizer lock states, triggers on-demand JVM heap dumps (`.hprof` via `HotSpotDiagnosticMXBean`), and retrieves process PIDs and thread IDs across Java 8 to Java 21+.
- [`ByteCodeVersion`](src/main/java/org/terracotta/utilities/test/ByteCodeVersion.java:34): Inspects class bytecode streams to determine major/minor versions and mapped Java language levels.
- [`ModuleSupport`](src/main/java/org/terracotta/utilities/test/ModuleSupport.java:28): Dynamic checking of Java 9+ module openness to unnamed modules.

### Repeating & Flaky Test Runners
- [`AbstractRepeatingTest`](src/main/java/org/terracotta/utilities/test/AbstractRepeatingTest.java:125): Harness executing a test request up to $N$ iterations while substituting capture streams for `System.out` and `System.err`. Captured logs are flushed only upon failure to preserve clean CI logs.
- [`AbstractRepeatingRunListener`](src/main/java/org/terracotta/utilities/test/AbstractRepeatingRunListener.java:26): Base JUnit `RunListener` delivering per-iteration lifecycle callbacks to repeating tests.
- [`TestRetryer`](src/main/java/org/terracotta/utilities/test/rules/TestRetryer.java:46): JUnit 4 `@Rule` / `@ClassRule` retrying test execution across a collection of parameterized inputs on failure.

### Log Capture & Verification
- [`ConsoleAppenderCapture`](src/main/java/org/terracotta/utilities/test/logging/ConsoleAppenderCapture.java:64): Captures log output emitted to Logback `ConsoleAppender` instances, isolating test output to the calling thread using MDC keys.
- [`ConnectedListAppender`](src/main/java/org/terracotta/utilities/test/logging/ConnectedListAppender.java:48): Auto-attaching `ListAppender` capturing log events at or above a specified `Level` on a target logger.

### Matchers & Assertions
- [`Eventually`](src/main/java/org/terracotta/utilities/test/matchers/Eventually.java:35): Fluent polling matcher and runner executing assertions or callables repeatedly within a `Duration` with exponential backoff.
- [`ThrowsMatcher`](src/main/java/org/terracotta/utilities/test/matchers/ThrowsMatcher.java:26): Hamcrest matcher verifying that an executable task throws an expected exception.
- [`Matchers`](src/main/java/org/terracotta/utilities/test/matchers/Matchers.java:24): Static factory for cause matchers (`causedBy`), sequence order matchers (`containsSequencesInOrder`), byte array matchers (`byteArrayWithSize`, `byteArrayContaining`), and Optional matchers (`optionalThat`).
- [`TerracottaAssert`](src/main/java/org/terracotta/utilities/test/TerracottaAssert.java:24) & [`WaitForAssert`](src/main/java/org/terracotta/utilities/test/WaitForAssert.java:35): Legacy assertion bridges maintained for backward compatibility.

### Relocated JUnit 4 TemporaryFolder
- [`TemporaryFolder`](src/main/java/org/terracotta/org/junit/rules/TemporaryFolder.java:46): Relocated JUnit 4 `TemporaryFolder` rule incorporating fixes for parallel JVM test execution (issue #1223), CVE-2020-15250, and CI Docker root environments.

---

## Borrowed Tools

### `TemporaryFolder` from JUnit 4

* The version of `org.junit.rules.TemporaryFolder` (at commit `038f7518fc1018b26df608e3e5dce6db4611be29`, tag `r4.13` corresponding to the version released in JUnit 4.13) was lifted from the JUnit 4 code base (<https://github.com/junit-team/junit4>) to pick up changes related to issue [_TemporaryFolder doesn't work for parallel test execution in several JVMs_ #1223](https://github.com/junit-team/junit4/issues/1223). Other than relocating the package from `org.junit.rules` to `org.terracotta.org.junit.rules` (and adding necessary imports), the captured files are unchanged. Its use is governed by `LICENSE-junit.txt` found at <https://raw.githubusercontent.com/junit-team/junit4/master/LICENSE-junit.txt>.

* The versions of `org.junit.rules.TemporaryFolder` and `org.junit.rules.TempFolderRuleTest` (at commit `1b683f4ec07bcfa40149f086d32240f805487e66`, tag `r4.13.1`) were lifted to pick up changes related to the resolution of CVE-2020-15250.

* A local update is made to `org.terracotta.org.junit.rules.TemporaryFolderUsageTest` to avoid a test failure when tests are run in a Docker container (during CI) running as root.

**NOTE:** To limit changes to the files obtained from the JUnit code base to the absolute minimum, the Terracotta copyright header is intentionally omitted and SpotBugs/FindBugs is intentionally suppressed.

---

## Dependency Declarations for `terracotta-utilities-test-tools`

The dependency declarations needed for the `terracotta-utilities-test-tools` module depend on:

1. The build system, e.g. Maven vs Gradle
2. The tools needed

The `terracotta-utilities-test-tools` module contains the following general tool categories:

1. Tools used for writing JUnit 4 / Hamcrest tests
2. Tools used to verify Logback event output
3. Tools not requiring either JUnit 4 / Hamcrest or Logback

The dependency declarations are described below.

---

### Maven Declarations

For Maven builds, the `terracotta-utilities-test-tools` module has several _optional_ dependencies. The dependency declarations needed vary with the tools you wish to use.

#### Minimal Declaration

The following Maven dependency declaration is required for all uses of `terracotta-utilities-test-tools`:

```xml
<dependency>
  <groupId>org.terracotta</groupId>
  <artifactId>terracotta-utilities-test-tools</artifactId>
  <version>${toolVersion}</version>
  <scope>test</scope>
</dependency>
```

The above declaration supports the use of the tooling not requiring JUnit 4, Hamcrest, or Logback (for example, `Diagnostics`). To use the JUnit 4 / Hamcrest and/or Logback tools, additional dependencies must be added.

#### JUnit 4 / Hamcrest Tooling

To use the JUnit 4 / Hamcrest tools, the following declarations must be added:

```xml
<dependency>
  <groupId>junit</groupId>
  <artifactId>junit</artifactId>
  <version>4.12</version>
  <scope>test</scope>
  <exclusions>
    <exclusion>
      <groupId>org.hamcrest</groupId>
      <artifactId>hamcrest-core</artifactId>
    </exclusion>
  </exclusions>
</dependency>
<dependency>
  <groupId>org.hamcrest</groupId>
  <artifactId>hamcrest</artifactId>
  <version>2.2</version>
  <scope>test</scope>
</dependency>
```

#### Logback Tooling

To use the Logback tools (`ConsoleAppenderCapture`), the following declarations must be added:

```xml
<dependency>
  <groupId>ch.qos.logback</groupId>
  <artifactId>logback-classic</artifactId>
  <version>[1.2.11,1.2.9999)</version>
</dependency>
```

You may _pin_ the version to any version within the specified range.

---

### Gradle Declarations

For Gradle builds, this module defines three (3) feature variants each with a uniquely-defined capability:

* `"main"` / capability `org.terracotta:terracotta-utilities-test-tools:<version>`: For use when JUnit 4 and Hamcrest tools are needed; this is considered the typical use and is the variant chosen when `org.terracotta:terracotta-utilities-test-tools` is declared as the dependency.
* `"logback"` / capability `org.terracotta:terracotta-utilities-test-tools-logback:<version>`: For use when the logging test helpers are needed (`ConsoleAppenderCapture`).
* `"default"` / capability `org.terracotta:terracotta-utilities-test-tools-base:<version>`: For use when neither JUnit 4 / Hamcrest nor logging tools are needed (`Diagnostics`).

The variants differ in the transitive dependencies each declares; multiple variants may be combined, as described below, in order to use multiple capabilities.

```mermaid
graph LR
    subgraph Capabilities ["Published Capabilities"]
        Base["Base Variant<br/>(Diagnostics, ByteCodeVersion)"]
        Main["Main Variant<br/>(Base + JUnit 4 + Hamcrest)"]
        Logback["Logback Variant<br/>(Main + Logback Classic & Core)"]
    end
    
    Base --> Main
    Main --> Logback
```

The dependency declarations shown in the sections that follow are for Kotlin build scripts (`build.gradle.kts`).

#### JUnit 4 / Hamcrest Tooling

To use JUnit 4 / Hamcrest tools, the following dependency declaration should be used:

```kotlin
testImplementation("org.terracotta:terracotta-utilities-test-tools:${toolVersion}")
```

#### Logback Tooling

To use the Logback tools, the following dependency declaration should be used:

```kotlin
testImplementation("org.terracotta:terracotta-utilities-test-tools:${toolVersion}") {
    capabilities {
        requireCapability("org.terracotta:terracotta-utilities-test-tools-logback")
    }
}
```

#### Basic Tooling

If neither the JUnit 4 / Hamcrest nor Logback capabilities are needed (for example, to use only the `Diagnostics` tool), the following dependency declaration can be used:

```kotlin
testImplementation("org.terracotta:terracotta-utilities-test-tools:${toolVersion}") {
    capabilities {
        requireCapability("org.terracotta:terracotta-utilities-test-tools-base")
    }
}
```

#### Combined Tooling

The `Diagnostics` tool is available with each of the dependency declarations above. To use both the JUnit 4 / Hamcrest tools and Logback tools, use _both_ the JUnit 4 / Hamcrest and Logback declarations as follows:

```kotlin
testImplementation("org.terracotta:terracotta-utilities-test-tools:${toolVersion}")
testImplementation("org.terracotta:terracotta-utilities-test-tools:${toolVersion}") {
    capabilities {
        requireCapability("org.terracotta:terracotta-utilities-test-tools-logback")
    }
}
```

---

## Interactions & Dependencies

- **Dependencies**:
  - [`:terracotta-utilities-tools`](../tools/README.md)
  - `junit:junit:4.12` (optional/main feature)
  - `org.hamcrest:hamcrest:2.2` (optional/main feature)
  - `ch.qos.logback:logback-classic` (optional/logback feature)
- **Consumed By**:
  - Unit and integration tests across `terracotta-platform`, `terracotta-core`, `dynamic-config`, `angela`, and `ehcache3`.
