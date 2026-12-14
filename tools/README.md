# Terracotta Utilities Tools (`:terracotta-utilities-tools`)

## Overview

The `tools` module provides low-level Java utility classes and methods for resilient file operations, memory tracking, dynamic SLF4J logging delegation, high-resolution buffer inspection, secure object deserialization, and host command execution. Designed as a foundational library with minimal dependencies, it relies strictly on `org.slf4j:slf4j-api` and `com.github.spotbugs:spotbugs-annotations`.

---

## Subsystems & Architecture

```mermaid
graph TD
    Tools[terracotta-utilities-tools]
    
    Tools --> IO[File & I/O Operations]
    Tools --> Logging[Logging Bridges]
    Tools --> Memory[Memory Introspection]
    Tools --> Exec[Process Execution]
    Tools --> Classloading[Object Serialization]

    IO --> Files[Files<br/>Retryable create/delete/rename/relocate]
    IO --> CapturedStream[CapturedPrintStream<br/>In-memory & file-backed capture]
    IO --> DumpUtil[DumpUtility<br/>High-resolution hex/ASCII dump]
    IO --> NullStream[NullOutputStream<br/>Discarding stream]

    Logging --> LoggerBridge[LoggerBridge<br/>Dynamic MethodHandle dispatch]
    Logging --> LoggingStream[LoggingOutputStream<br/>UTF-8 line-buffered logger stream]

    Memory --> MemoryInfo[MemoryInfo<br/>Heap & Direct off-heap introspection]
    Memory --> MemoryMonitor[MemoryMonitor<br/>JMX threshold listener dispatch]

    Exec --> Shell[Shell<br/>Subprocess runner with encoding detection]

    Classloading --> FilteredStream[FilteredObjectInputStream<br/>Class whitelist deserialization]
    Classloading --> CustomLoaderStream[CustomLoaderBasedObjectInputStream<br/>Explicit ClassLoader resolution]
```

---

## Key Components

### Resilient File Management & I/O
- [`Files`](src/main/java/org/terracotta/utilities/io/Files.java:133): Sane file operations designed to overcome OS/filesystem locking anomalies (e.g. Windows indexing/antivirus interference, HPFS asynchronous deletion). Includes retryable `createFile`, `delete`, `deleteIfExists`, `deleteTree`, `rename`, `copy`, and `relocate`.
- [`CapturedPrintStream`](src/main/java/org/terracotta/utilities/io/CapturedPrintStream.java:57): Captures output to in-memory buffers or file-backed storage with snapshot retrieval (`getReader()`, `toByteArray()`) and atomic stream reset (`reset()`).
- [`NullOutputStream`](src/main/java/org/terracotta/utilities/io/NullOutputStream.java:26): High-performance stream that discards all bytes written (Java 8 compatibility alternative to `OutputStream.nullOutputStream()`).

### Buffer Dumping & Inspection
- [`DumpUtility`](src/main/java/org/terracotta/utilities/io/buffer/DumpUtility.java:66): High-resolution hex and printable ASCII buffer dumper for `ByteBuffer`, `IntBuffer`, `LongBuffer`, and `byte[]`. Handles duplicate segments, tracks object identities to prevent duplicate output, and accesses direct memory pointers via reflection (with `--add-opens java.base/java.nio=ALL-UNNAMED` support).

### Dynamic Logging Bridges
- [`LoggerBridge`](src/main/java/org/terracotta/utilities/logging/LoggerBridge.java:38): Dynamic SLF4J bridge using `MethodHandle` resolution to invoke log methods (`trace`, `debug`, `info`, `warn`, `error`) for a variable `Level` without reflection overhead.
- [`LoggingOutputStream`](src/main/java/org/terracotta/utilities/logging/LoggingOutputStream.java:44): Line-buffered `OutputStream` that parses UTF-8 byte streams into discrete log records dispatched to an SLF4J `Logger` at a target `Level`.

### JVM Memory Introspection & Monitoring
- [`MemoryInfo`](src/main/java/org/terracotta/utilities/memory/MemoryInfo.java:56): Singleton exposing JVM memory metrics: heap, non-heap, direct off-heap, and memory-mapped buffer pools (`BufferPoolMXBean`), with parsing of `-XX:MaxDirectMemorySize`.
- [`MemoryMonitor`](src/main/java/org/terracotta/utilities/memory/MemoryMonitor.java:121): Centralized memory monitor supporting periodic polling of peak heap/off-heap consumption and threshold monitoring via JMX `MemoryMXBean` notifications with auto-cleanup of dereferenced listener handles.

### Execution & Security
- [`Shell`](src/main/java/org/terracotta/utilities/exec/Shell.java:41): Host subprocess runner capturing stdout/stderr with automatic console character set detection (including Windows `chcp` codepages and POSIX `nl_langinfo`).
- [`CustomLoaderBasedObjectInputStream`](src/main/java/org/terracotta/utilities/classloading/CustomLoaderBasedObjectInputStream.java:26): `ObjectInputStream` resolving classes through an explicit `ClassLoader` before falling back to thread context.
- [`FilteredObjectInputStream`](src/main/java/org/terracotta/utilities/classloading/FilteredObjectInputStream.java:26): Security-hardened `ObjectInputStream` validating deserialized classes against a `Predicate<Class<?>>` whitelist.

---

## How It Works

### 1. Sane File Management with Exponential Retry

On platforms like Windows, file operations (deletes, renames, creates) can fail transiently with `AccessDeniedException` or `FileSystemException` due to anti-virus scanners or search indexing services holding temporary file locks.

```mermaid
sequenceDiagram
    autonumber
    actor Caller
    participant Files as Files.java
    participant FS as Local FileSystem

    Caller->>Files: deleteTree(targetPath)
    Files->>FS: rename(targetPath, tempPath)
    Note over Files,FS: Renaming frees the target path immediately
    Files-->>Caller: targetPath now free for reuse
    loop Recursive Deletion with Retry
        Files->>FS: delete(tempChild)
        alt Transient Lock / AccessDenied
            Files->>Files: Backoff & retry (up to 2.5s)
            Files->>FS: delete(tempChild)
        end
    end
```

- `Files.deleteTree(Path)` renames the target directory first (making the original path immediately available for recreation) before recursively deleting the contents.
- `Files.createFile(Path)` and `Files.rename(Path, Path)` retry failed operations up to a configurable `Duration` deadline (default: 2.5 seconds) with adaptive backoff intervals (`FilesSupport.getRetryReasons()`).
- `Files.copy(Path, Path, CopyOption...)` supports `ExtendedOption.RECURSIVE`, `ExtendedOption.DEEP_COPY` (copying content outside tree roots instead of linking), and `ExtendedOption.NOSPAN_FILESTORES`.

### 2. JVM Memory Introspection & Notification Thresholds

- `MemoryInfo` reads `BufferPoolMXBean` instances and reflectively calls `jdk.internal.misc.VM.maxDirectMemory()` (or `sun.misc.VM.maxDirectMemory()`) while falling back to `-XX:MaxDirectMemorySize` command-line argument parsing.
- `MemoryMonitor` allows registering `NotificationListener` instances with percentage-based heap usage and collection usage thresholds. When multiple components register thresholds, `MemoryMonitor` applies the lowest (most sensitive) threshold to the underlying `MemoryPoolMXBean` and filters notifications individually per listener handle.

### 3. Dynamic MethodHandle Logging

Instead of costly `java.lang.reflect.Method.invoke()` calls on SLF4J loggers, `LoggerBridge` and `LoggingOutputStream` use `MethodHandles.publicLookup()` to bind directly to `Logger.isInfoEnabled()`, `Logger.debug(String, Object...)`, etc., caching handles by `Level`.

---

## Interactions & Dependencies

- **Dependencies**: 
  - `org.slf4j:slf4j-api`
  - `com.github.spotbugs:spotbugs-annotations` (compileOnly)
- **Consumed By**:
  - [`:terracotta-utilities-port-chooser`](../port-chooser/README.md) (uses `Files`, `Shell`, `LoggerBridge`)
  - [`:terracotta-utilities-test-tools`](../test-tools/README.md) (uses `CapturedPrintStream`, `MemoryInfo`, `Diagnostics`)
  - Downstream repositories: `terracotta-platform`, `terracotta-core`, `ehcache3`, `terracotta-apis`, and `angela`.
