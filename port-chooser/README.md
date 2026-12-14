# Terracotta Utilities Port Chooser (`:terracotta-utilities-port-chooser`)

## Overview

The `port-chooser` module provides deterministic, collision-free TCP port reservation and lifecycle management across concurrent Java Virtual Machines running on the same host. It prevents test interference during concurrent test execution by coordinating reservations at two levels: **intra-JVM** (via BitSet maps) and **inter-JVM** (via file byte locks in world-writable common locations), while strictly avoiding ephemeral and platform-reserved port ranges.

---

## Multi-Level Reservation Architecture

```mermaid
flowchart TD
    Start([Port Request: reservePort]) --> RangeFilter[Filter Ephemeral & OS-Reserved Ranges]
    RangeFilter --> IntraJVM[Level 1: Intra-JVM BitSet Map Check]
    IntraJVM -->|Port Free Locally| SocketBind[ServerSocket Temporary Bind Test]
    IntraJVM -->|Port Busy Locally| NextPort[Select Next Candidate Port]
    NextPort --> IntraJVM
    
    SocketBind -->|Bind Success| InterJVM[Level 2: SystemLevelLocker<br/>1-byte FileLock at port offset]
    SocketBind -->|Bind Failure| NextPort
    
    InterJVM -->|Lock Acquired| RefuseCheck[Client Connect Refusal Test<br/>Detects silent Windows services/RDP]
    InterJVM -->|Lock Held by Other JVM| NextPort
    
    RefuseCheck -->|Connection Refused| IssueHandle[Issue PortRef Handle]
    RefuseCheck -->|Connection Accepted| NextPort

    IssueHandle --> Lifecycle{Port Lifecycle}
    Lifecycle -->|PortRef.close| ReleaseCheck[Diagnostic Port Release Check<br/>NetStat verification]
    Lifecycle -->|Garbage Collected| CleanerQueue[ReferenceQueue Cleaner Thread]
    CleanerQueue --> ReleaseCheck
    ReleaseCheck --> Done([Port Released])
```

---

## Key Components

### Port Management & Coordination
- [`PortManager`](src/main/java/org/terracotta/utilities/test/net/PortManager.java:91): Central coordinator maintaining the reservable port space, candidate random walk searches, two-level reservations, and automatic garbage collection cleanup.
- [`PortManager.PortRef`](src/main/java/org/terracotta/utilities/test/net/PortManager.java:672): AutoCloseable lease handle representing an assigned port. When closed, it safely relinquishes both JVM-level and OS-level file locks.
- [`SystemLevelLocker`](src/main/java/org/terracotta/utilities/test/net/SystemLevelLocker.java:39): Manages cross-JVM file locking by acquiring an exclusive `FileLock` over a 1-byte range at the port offset within a shared lock file (`portLockFile`).

### Platform Port Range Discovery
- [`EphemeralPorts`](src/main/java/org/terracotta/utilities/test/net/EphemeralPorts.java:41): Discovers the OS-assigned ephemeral/dynamic port range across Linux (`/proc/sys/net/ipv4/ip_local_port_range`), macOS (`sysctl net.inet.ip.portrange`), Windows (`netsh` dynamicport / `reg.exe MaxUserPort`), AIX (`no -a`), Solaris, and HP-UX (`ndd`).
- [`ReservedPorts`](src/main/java/org/terracotta/utilities/test/net/ReservedPorts.java:47): Identifies platform-reserved and excluded port ranges (such as Linux `/proc/sys/net/ipv4/ip_local_reserved_ports` or Windows `netsh interface ipv4 show excludedportrange`).

### Diagnostic Network Inspection
- [`NetStat`](src/main/java/org/terracotta/utilities/test/net/NetStat.java:74): Queries active TCP connections and maps them to their owning process IDs and command lines across Windows (PowerShell `Get-NetTCPConnection`), macOS (`nettop` + `ps`), and Linux (`sudo lsof` + `ps`).
- [`NetStat.BusyPort`](src/main/java/org/terracotta/utilities/test/net/NetStat.java:928): Immutable record holding local endpoint, remote endpoint, TCP state (`LISTEN`, `ESTABLISHED`, `TIME_WAIT`), process ID, and command line.

### Shared Storage & OS Support
- [`CommonFiles`](src/main/java/org/terracotta/utilities/test/io/CommonFiles.java:69): Creates and initializes world-writable cross-user shared files and directories in `/var/tmp` (*NIX) or `CommonApplicationData` (Windows), replicating owner permissions to all users via POSIX and Windows ACLs.
- [`WindowsSpecialFolder`](src/main/java/org/terracotta/utilities/test/io/WindowsSpecialFolder.java:44): Resolves Windows special folders (such as `CommonApplicationData` and `System`) via lazy PowerShell queries.
- [`Os`](src/main/java/org/terracotta/utilities/test/runtime/Os.java:30): Detects underlying operating system family and processor architecture.

---

## How It Works

### 1. Multi-Step Reservation Protocol

```mermaid
sequenceDiagram
    autonumber
    actor Test as Test Execution
    participant PM as PortManager
    participant BitSet as Local JVM BitSet
    participant Socket as ServerSocket
    participant Locker as SystemLevelLocker
    participant LockFile as /var/tmp/portLockFile

    Test->>PM: reservePort()
    PM->>BitSet: Test & Set bit for candidate port
    PM->>Socket: new ServerSocket(candidatePort)
    Note over PM,Socket: Asserts port is bindable
    PM->>Locker: lockPort(candidatePort)
    Locker->>LockFile: FileChannel.tryLock(port, 1, false)
    Note over Locker,LockFile: Locks 1 byte at port offset
    PM->>PM: refusesConnect(candidatePort)
    Note over PM: Ensures no hidden background listener responds
    PM->>Socket: close()
    PM-->>Test: return PortRef(candidatePort)
```

1. **Range Filtering**: During initialization, `PortManager` permanently reserves ports $0$ to $1024$, all ephemeral ports discovered by `EphemeralPorts`, and all system-reserved ports discovered by `ReservedPorts`.
2. **Candidate Search**: When `PortManager.getInstance().reservePort()` is called, a random starting point is selected and searched bidirectionally in an internal `BitSet`.
3. **Local Reservation**: The bit is set in the local JVM `portMap`.
4. **ServerSocket Vetting**: A temporary `ServerSocket` is opened on the candidate port to verify bindability.
5. **System-Level File Lock**: While the socket is open, `SystemLevelLocker` acquires a 1-byte `FileLock` at offset `port` in `portLockFile`.
6. **Connect Refusal Verification**: `refusesConnect()` attempts a client connection to `localhost:port`. On Windows, certain background services (e.g. RDP) allow socket binding while still responding to client connections; verifying connect refusal guarantees true port availability.
7. **PortRef Return**: A `PortRef` handle is returned. If the caller drops the reference without calling `close()`, a `ReferenceQueue<PortRef>` worker cleans and releases the port automatically.

### 2. Diagnostic Release Verification

Upon closing a `PortRef`, `PortManager` performs an optional `NetStat` query (configurable via system property `org.terracotta.disablePortReleaseCheck` or environment variable `DISABLE_PORT_RELEASE_CHECK`) to confirm that no background process retained an open handle or entered an unexpected state on the released port.

---

## Interactions & Dependencies

- **Dependencies**:
  - [`:terracotta-utilities-tools`](../tools/README.md) (uses `Files`, `Shell`, `LoggerBridge`)
  - `org.slf4j:slf4j-api`
  - `com.github.spotbugs:spotbugs-annotations` (compileOnly)
- **Consumed By**:
  - Integration and cluster test frameworks across Terracotta repositories (`terracotta-platform`, `terracotta-core`, `dynamic-config`, `angela`, `ehcache3`) to start dynamic servers, mock listeners, and proxy endpoints without port conflicts.
