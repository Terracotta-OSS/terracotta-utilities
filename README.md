# Terracotta Utilities

Foundational Java utility libraries, multi-JVM TCP port coordination tools, diagnostic utilities, and testing frameworks powering the Terracotta and Ehcache ecosystems.

---

## Architecture & Ecosystem Map

```mermaid
graph TD
    subgraph Ecosystem ["Terracotta Ecosystem Consumers"]
        TP[terracotta-platform]
        TC[terracotta-core]
        TA[terracotta-apis]
        EC[ehcache3]
        TE[terracotta-enterprise]
        ANGELA[angela]
    end

    subgraph Utilities ["terracotta-utilities Multi-Project"]
        Tools[":terracotta-utilities-tools<br/>(File I/O, Memory, Logging, Shell)"]
        PortChooser[":terracotta-utilities-port-chooser<br/>(PortManager, Multi-JVM Lock, NetStat)"]
        TestTools[":terracotta-utilities-test-tools<br/>(Diagnostics, Retryer, RepeatingTest, Matchers)"]
        BuildSrc["buildSrc<br/>(Java conventions, PlantUML plugin)"]
    end

    BuildSrc -.->|configures| Tools
    BuildSrc -.->|configures| PortChooser
    BuildSrc -.->|configures| TestTools

    Tools --> PortChooser
    Tools --> TestTools
    PortChooser -.->|test scope| TestTools

    Tools ==>|consumed by| TP & TC & TA & EC & TE & ANGELA
    PortChooser ==>|consumed by| TP & TC & EC & TE & ANGELA
    TestTools ==>|consumed by| TP & TC & EC & TE & ANGELA
```

---

## Architectural Map & Module Directory

Every Gradle module has a dedicated `README.md` at its root explaining its purpose, internal architecture, core classes with exact source references, and interactions with other modules.

```
terracotta-utilities/
├── tools/                               # Utility classes for common Java I/O, memory, logging, and execution tasks
│   ├── classloading/                    # Custom and secure filtering ObjectInputStreams
│   ├── exec/                            # Host command execution with console encoding discovery
│   ├── io/                              # Resilient file management with retry, output capture, null streams
│   │   └── buffer/                      # High-resolution hex and ASCII NIO buffer dump utilities
│   ├── logging/                         # Dynamic MethodHandle SLF4J logger bridges and stream wrappers
│   └── memory/                          # JVM memory info introspection and dynamic threshold monitoring
│
├── port-chooser/                        # Inter- and intra-JVM TCP port reservation and management
│   ├── io/                              # World-writable cross-user common storage and Windows special folders
│   ├── net/                             # PortManager, SystemLevelLocker, EphemeralPorts, ReservedPorts, NetStat
│   └── runtime/                         # Operating system and platform architecture detection
│
├── test-tools/                          # Testing tools, JUnit 4 rules, matchers, repeating tests, and diagnostics
│   ├── logging/                         # Logback ConsoleAppender capture with MDC isolation
│   ├── matchers/                        # Hamcrest matchers (Eventually, ThrowsMatcher, Matchers)
│   ├── org.terracotta.org.junit.rules/  # Relocated JUnit 4 TemporaryFolder rule with CVE fixes
│   ├── rules/                           # Parameterized test retry rules (TestRetryer)
│   └── test/                            # Diagnostics (thread/heap dumps), AbstractRepeatingTest, ModuleSupport
│
└── buildSrc/                            # Shared Gradle build logic, conventions, and PlantUML documentation plugin
```

---

## Detailed Module Documentation

### Submodules
- [`:terracotta-utilities-tools`](tools/README.md) (`tools`)
  - Resilient file operations with automatic retry ([`Files`](tools/src/main/java/org/terracotta/utilities/io/Files.java:133))
  - Direct and heap buffer memory introspection & threshold monitoring ([`MemoryInfo`](tools/src/main/java/org/terracotta/utilities/memory/MemoryInfo.java:56), [`MemoryMonitor`](tools/src/main/java/org/terracotta/utilities/memory/MemoryMonitor.java:121))
  - Dynamic SLF4J bridges using method handles ([`LoggerBridge`](tools/src/main/java/org/terracotta/utilities/logging/LoggerBridge.java:38), [`LoggingOutputStream`](tools/src/main/java/org/terracotta/utilities/logging/LoggingOutputStream.java:44))
  - High-resolution buffer hex dumps ([`DumpUtility`](tools/src/main/java/org/terracotta/utilities/io/buffer/DumpUtility.java:66))
  - Subprocess execution with character encoding detection ([`Shell`](tools/src/main/java/org/terracotta/utilities/exec/Shell.java:41))
  - Secure object deserialization streams ([`FilteredObjectInputStream`](tools/src/main/java/org/terracotta/utilities/classloading/FilteredObjectInputStream.java:26), [`CustomLoaderBasedObjectInputStream`](tools/src/main/java/org/terracotta/utilities/classloading/CustomLoaderBasedObjectInputStream.java:26))
- [`:terracotta-utilities-port-chooser`](port-chooser/README.md) (`port-chooser`)
  - Collision-free TCP port reservation across concurrent JVM test processes ([`PortManager`](port-chooser/src/main/java/org/terracotta/utilities/test/net/PortManager.java:91))
  - Cross-JVM file locking ([`SystemLevelLocker`](port-chooser/src/main/java/org/terracotta/utilities/test/net/SystemLevelLocker.java:39)) in world-writable common storage ([`CommonFiles`](port-chooser/src/main/java/org/terracotta/utilities/test/io/CommonFiles.java:69))
  - Ephemeral and platform-reserved port exclusion across Linux, macOS, Windows, AIX, Solaris, and HP-UX ([`EphemeralPorts`](port-chooser/src/main/java/org/terracotta/utilities/test/net/EphemeralPorts.java:41), [`ReservedPorts`](port-chooser/src/main/java/org/terracotta/utilities/test/net/ReservedPorts.java:47))
  - Multi-platform diagnostic network connection query ([`NetStat`](port-chooser/src/main/java/org/terracotta/utilities/test/net/NetStat.java:74))
- [`:terracotta-utilities-test-tools`](test-tools/README.md) (`test-tools`)
  - Full JVM thread dumps and on-demand heap dump generation ([`Diagnostics`](test-tools/src/main/java/org/terracotta/utilities/test/Diagnostics.java:50))
  - Isolated repeating test harness with captured output ([`AbstractRepeatingTest`](test-tools/src/main/java/org/terracotta/utilities/test/AbstractRepeatingTest.java:125))
  - Flaky and parameterized test retryer ([`TestRetryer`](test-tools/src/main/java/org/terracotta/utilities/test/rules/TestRetryer.java:46))
  - Thread-isolated Logback message interception via MDC ([`ConsoleAppenderCapture`](test-tools/src/main/java/org/terracotta/utilities/test/logging/ConsoleAppenderCapture.java:64))
  - Eventual polling and throwable Hamcrest matchers ([`Eventually`](test-tools/src/main/java/org/terracotta/utilities/test/matchers/Eventually.java:35), [`ThrowsMatcher`](test-tools/src/main/java/org/terracotta/utilities/test/matchers/ThrowsMatcher.java:26))
  - Relocated and secured JUnit `TemporaryFolder` rule ([`TemporaryFolder`](test-tools/src/main/java/org/terracotta/org/junit/rules/TemporaryFolder.java:46))
- [`buildSrc`](buildSrc/README.md) (`buildSrc`)
  - Shared Kotlin DSL Java conventions plugin ([`org.terracotta.java-conventions`](buildSrc/src/main/kotlin/org.terracotta.java-conventions.gradle.kts:8))
  - PlantUML Javadoc diagram rendering plugin ([`PlantUmlPlugin`](buildSrc/src/main/kotlin/org/terracotta/utilities/plugins/PlantUmlPlugin.kt:49))

---

## Project Constraints

This project operates under the following architectural constraints:

1. **Changes must not be breaking**: Programs built to compile and run using earlier versions of artifacts from this project (e.g. version `0.0.1`) must remain binary- and source-compatible with subsequent versions (e.g. version `0.0.2`).
2. **Single mainline branch**: This project is maintained on a single mainline (`master`) branch without version branching; maintaining multiple versions of this project is not desirable.
3. **Minimal dependencies in `tools`**: The `tools` module may not rely on any third-party artifacts other than:
   - `org.slf4j:slf4j-api`
   - `com.github.spotbugs:spotbugs-annotations`
4. **Optional test-support dependencies in `test-tools`**: The `test-tools` module may rely on test-support artifacts in common use (e.g. `org.hamcrest:hamcrest:2.2`, `junit:junit:4.12`, `org.testng:testng:6.8`), though these artifacts should generally be optional for consumers (managed via Gradle feature variants / capabilities: `main`, `logback`, `base`). If an artifact on which `test-tools` relies makes a breaking change, introduce a new artifact containing the breaking components rather than a new version of the `test-tools` artifact.

---

## Building and Testing

The project uses Gradle with Kotlin DSL. Java 8 is the minimum compilation baseline, with full runtime and testing support verified through Java 17 and Java 21.

### Common Build Commands

```bash
# Build all modules and run standard unit tests
./gradlew test

# Run checkstyle, license audit (Apache Rat), and code verification
./gradlew check

# Run rat license audit directly
./gradlew rat

# Install artifacts to local Maven repository (~/.m2/repository)
./gradlew publishToMavenLocal
```

---

## Ecosystem Consumption

`terracotta-utilities` is consumed as a core foundation across the Terracotta software stack:
- [`terracotta-platform`](https://github.com/Terracotta-OSS/terracotta-platform)
- [`terracotta-core`](https://github.com/Terracotta-OSS/terracotta-core)
- [`terracotta-apis`](https://github.com/Terracotta-OSS/terracotta-apis)
- [`ehcache3`](https://github.com/ehcache/ehcache3)
- [`terracotta-enterprise`](https://github.com/ibm-webmethods/terracotta-enterprise)
