# How ZenMaster Talks to the SMU

Communication between user-space utilities and AMD System Management Unit (SMU) coprocessors is conducted through register-based mailbox protocols over the System Management Network (SMN). ZenMaster implements a hardware transport layer in `zenmaster/mailbox.py` that unifies mailbox transactions across three operating system backends and three mailbox hardware architectures.

---

## Mailbox Architecture and Register Triplets

An SMU mailbox interface comprises three functional SMN register regions:
1. **Message Register (`msg`)**: SMN address where command opcodes are written to initiate coprocessor execution.
2. **Response Register (`rsp`)**: SMN address cleared prior to command submission and polled until the coprocessor asserts a non-zero status code.
3. **Argument Base Register (`args`)**: Base SMN address of a block of six contiguous 32-bit registers (`NARGS = 6`, offsets `args + 0x00` through `args + 0x14`) used to exchange parameter payloads and return values.

ZenMaster manages three distinct SMU mailbox architectures: MP1, RSMU, and Server HSMP (`zenmaster/mailbox.py:8-50`).

### 1. MP1 Mailbox Interface

The MP1 coprocessor serves as the primary system management controller handling platform power limits, thermal thresholds, and Curve Optimizer offsets. Register triplets vary across CPU generations:

| CPU Generation / Family | Message (`msg`) | Response (`rsp`) | Argument Base (`args`) |
|---|---|---|---|
| `SummitRidge`, `PinnacleRidge` | `0x03B10528` | `0x03B10564` | `0x03B10598` |
| `Matisse`, `Vermeer`, `Raphael`, `GraniteRidge`, `DragonRange`, `FireRange` | `0x03B10530` | `0x03B1057C` | `0x03B109C4` |
| APUs (`VanGogh`, `Mendocino`, `Rembrandt`, `PhoenixPoint`, `HawkPoint`, `SonomaValley`) | `0x03B10528` | `0x03B10578` | `0x03B10998` |
| Zen 5 APUs (`StrixPoint`, `KrackanPoint`, `KrackanPoint2`, `StrixHalo`) | `0x03B10928` | `0x03B10978` | `0x03B10998` |
| Default Fallback (`MP1_DEFAULT`) | `0x03B10528` | `0x03B10564` | `0x03B10998` |

### 2. RSMU Mailbox Interface

The Reset and Sleep Management Unit (RSMU) mailbox processes sleep transitions, auxiliary platform metrics, and supplementary overclocking telemetry:

| CPU Generation / Family | Message (`msg`) | Response (`rsp`) | Argument Base (`args`) |
|---|---|---|---|
| `SummitRidge`, `PinnacleRidge` | `0x03B1051C` | `0x03B10568` | `0x03B10590` |
| `Matisse`, `Vermeer`, `Raphael`, `GraniteRidge`, `DragonRange`, `FireRange` | `0x03B10524` | `0x03B10570` | `0x03B10A40` |
| Default Fallback (`RSMU_DEFAULT`) | `0x03B10A20` | `0x03B10A80` | `0x03B10A88` |

### 3. Server HSMP Mailbox Interface

Next-generation processors and server platforms (`SOCKET_FP10_AM5`, including `Medusa1`, `OlympicRidge`, and `Medusa2`) communicate through the Host System Management Port (HSMP) mailbox interface:

| Mailbox Target | Message (`msg`) | Response (`rsp`) | Argument Base (`args`) |
|---|---|---|---|
| `Medusa1`, `OlympicRidge`, `Medusa2`, `HSMP_DEFAULT` | `0x03B10A8C` | `0x03B10A90` | `0x03B10A94` |

All HSMP commands route through this dedicated triplet, using distinct argument bitfield layouts and polling parameters.

---

## Mailbox Protocol Handshake

Every mailbox interaction follows a synchronous hardware handshake (`zenmaster/mailbox.py:62-84`).

### Command Transmission (`mailbox_send`)

The handshake for setting parameters or executing actions proceeds in five stages:

1. **Clear Response**: Write `0x00000000` to the response register (`rsp`).
2. **Load Payload**: Write the primary 32-bit payload (`arg0`) to the base argument register (`args`).
3. **Zero Remaining Slots**: Write `0x00000000` to argument registers 1 through 5 (`args + 4 * i` for `i` in `1..5`). Zeroing unused argument slots ensures no residual data from prior transactions is misinterpreted by firmware.
4. **Trigger Opcode**: Write the 32-bit command opcode (`op`) to the message register (`msg`). This write alerts the SMU coprocessor interrupt line to process the request.
5. **Poll Response**: Execute `poll_response(smn_read, rsp, poll_n, fast_poll, poll_sleep)`.
   - The polling loop reads `rsp` repeatedly.
   - For the initial `fast_poll` iterations, the loop polls continuously without yielding CPU execution to achieve minimum latency on fast commands.
   - If `rsp` remains zero after `fast_poll` cycles, the loop sleeps for `poll_sleep` seconds per iteration up to `poll_n` total cycles.
   - As soon as `rsp` reads non-zero, the status code is returned.
   - If the loop exhausts all `poll_n` iterations without a non-zero response, `mailbox_send` returns `SMU_FAILED` (`0xFF`).

### Query Transmission (`mailbox_query`)

Query commands (`get-*` options) retrieve data from the SMU:

1. Write `0x00000000` to `rsp`.
2. Write `0x00000000` to all six argument registers (`args + 4 * i` for `i` in `0..5`).
3. If an input selector parameter (`arg0`) is required, write `arg0` to `args`.
4. Write the query opcode to `msg`.
5. Poll `rsp` until non-zero.
6. When `rsp` reports success, read and return all six 32-bit argument registers as an integer list: `[smn_read(args + 4 * i) for i in range(6)]`.

---

## Response Status Codes and Automatic Retries

The SMU firmware communicates command completion states via standard return codes:

| Status Code | Constant Name | Description | Software Handling |
|---|---|---|---|
| `0x01` | `SMU_OK` | Command executed successfully | Return success to caller |
| `0xFF` | `SMU_FAILED` | Hardware timeout or internal coprocessor error | Raise or report execution failure |
| `0xFE` | `SMU_UNKNOWN_CMD` | Opcode not recognized or supported by active firmware | Report unsupported argument |
| `0xFD` | `SMU_REJECTED_PREREQ` | Command rejected due to unfulfilled prerequisites | Automatically retry via `transfer_with_retry` |
| `0xFC` | `SMU_REJECTED_BUSY` | Coprocessor busy with background task | Yield execution and fail |

### Prerequisite Retry Logic (`transfer_with_retry`)

Certain SMU operations, such as transferring Power Management (PM) tables to DRAM, frequently return `SMU_REJECTED_PREREQ` (`0xFD`) when requested before background telemetry buffers finish updating.

ZenMaster implements an automatic retry mechanism (`zenmaster/mailbox.py:86-93`):

```python
def transfer_with_retry(send_once, delays: tuple[float, ...] = (0.01, 0.1)) -> int:
    status = send_once()
    for delay in delays:
        if status != SMU_REJECTED_PREREQ:
            break
        time.sleep(delay)
        status = send_once()
    return status
```

If the initial execution returns `0xFD`, `transfer_with_retry` sleeps for 10 milliseconds and retries. If the second attempt is rejected, it sleeps for 100 milliseconds and attempts a third execution. This eliminates transient failures during periodic monitoring loops.

---

## Cross-Process Named PCI Mutex Synchronization

Direct SMN transactions interact with the processor root complex through an indexed address-data register pair. If two separate processes write to the address register concurrently, register corruption and invalid bus transactions occur.

To prevent collision with external utilities, background hardware monitors, and fan control daemons, ZenMaster implements cross-process named mutex synchronization across all platforms (`zenmaster/linux.py:25-85`, `zenmaster/windows.py:19-143`):

### Linux Named Mutex: `/run/lock/access_pci.lock`

```python
PCI_MUTEX_NAME: str = "/run/lock/access_pci.lock"
_PCI_MUTEX_FALLBACK: str = "/tmp/access_pci.lock"
_PCI_MUTEX_TIMEOUT_MS: int = 5000
```

1. ZenMaster opens `/run/lock/access_pci.lock` using `os.open(path, os.O_CREAT | os.O_RDWR, 0o666)`.
2. If `/run/lock` is non-writable due to sandbox restrictions or permissions, it falls back to `/tmp/access_pci.lock`.
3. An exclusive, non-blocking file lock is requested via `fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)`.
4. If the lock is held by another process, ZenMaster sleeps for 5 milliseconds (`time.sleep(0.005)`) and retries until acquired or until the 5000 ms deadline expires.
5. Upon completion, `pci_mutex_guard()` releases the lock using `fcntl.flock(fd, fcntl.LOCK_UN)` and closes the file descriptor.

### Windows Named Mutex: `Global\Access_PCI`

```python
PCI_MUTEX_NAME: str = r"Global\Access_PCI"
_PCI_MUTEX_TIMEOUT_MS: int = 5000
```

1. ZenMaster calls `kernel32.CreateMutexW(None, False, r"Global\Access_PCI")`. Creating the mutex in the `Global\` namespace ensures synchronization across distinct user sessions and Windows services.
2. The calling thread waits for ownership using `kernel32.WaitForSingleObject(handle, 5000)`.
3. Return codes `WAIT_OBJECT_0` (`0x00000000`) and `WAIT_ABANDONED` (`0x00000080`) are treated as successful acquisitions. Handling `WAIT_ABANDONED` allows ZenMaster to recover gracefully if a competing process crashed while holding the mutex.
4. The mutex is released via `kernel32.ReleaseMutex(handle)` and closed via `kernel32.CloseHandle(handle)`.

### macOS Intra-Process Mutex

On macOS, hardware access is synchronized within the process runtime using a Python `threading.Lock()` instance guarding port I/O transactions.

---

## Direct SMN Primitives and OS Transports

ZenMaster exposes direct SMN access primitives through the facade in `zenmaster/smu.py`:
- `read_smn(addr: int) -> int`: Reads a 32-bit DWORD from the specified 32-bit SMN address.
- `write_smn(addr: int, value: int) -> None`: Writes a 32-bit DWORD to the specified SMN address.

Each operating system backend implements these primitives according to platform security architectures:

### Linux Transports

Linux provides two distinct access mechanisms:

#### 1. Root Complex Host Bridge Direct PCI Config Access
When direct PCI access is permitted, ZenMaster communicates directly with the Root Complex Host Bridge (`0000:00:00.0`):
- Device node: `/sys/bus/pci/devices/0000:00:00.0/config`
- Northbridge Address Register: `NB_ADDR = 0xB8`
- Northbridge Data Register: `NB_DATA = 0xBC`

**Read Protocol (`_pci_read`)**:
```python
def _pci_read(fd: int, addr: int) -> int:
    os.lseek(fd, NB_ADDR, os.SEEK_SET)
    os.write(fd, struct.pack("<I", addr & ~3))
    os.lseek(fd, NB_DATA, os.SEEK_SET)
    data = os.read(fd, 4)
    return struct.unpack("<I", data)[0] if len(data) >= 4 else 0
```
The target address is masked to a 4-byte DWORD boundary (`addr & ~3`) and written to offset `0xB8`. The bridge latches the SMN register value into offset `0xBC`, where 4 bytes are read back in little-endian byte order.

**Write Protocol (`_pci_write`)**:
```python
def _pci_write(fd: int, addr: int, value: int) -> None:
    os.lseek(fd, NB_ADDR, os.SEEK_SET)
    os.write(fd, struct.pack("<I", addr))
    os.lseek(fd, NB_DATA, os.SEEK_SET)
    os.write(fd, struct.pack("<I", value))
```
The target address is written to `0xB8`, followed immediately by writing the 32-bit value to `0xBC`. All transactions run inside `pci_mutex_guard()`.

#### 2. `ryzen_smu` Kernel Module Sysfs Transport
Under kernel lockdown, raw writes to PCI configuration space from user space are prohibited. ZenMaster connects to the out-of-tree `ryzen_smu` driver:
- Driver node: `/sys/kernel/ryzen_smu_drv/smn`
- Read: Write 4-byte address struct (`<I`) to the sysfs node, seek to offset 0, and read 4 bytes.
- Write: Write 8-byte packed address and value struct (`<II`) to the sysfs node.

### Windows Transport: PawnIO Kernel Driver

Windows isolates physical PCI configuration space and physical memory from user-space processes. ZenMaster interfaces with PawnIO (`\\?\GLOBALROOT\Device\PawnIO` or `\\.\PawnIO`), a signed kernel driver exposing controlled execution:

1. During `init()`, ZenMaster opens a handle to PawnIO and uploads the bytecode payload `zenmaster/RyzenSMU.bin` using IOCTL `_IOCTL_LOAD` (`0xA1B22084`).
2. Subsequent register reads and writes invoke IOCTL `_IOCTL_EXEC` (`0xA1B22104`), referencing bytecode routines `ioctl_read_smu_register` and `ioctl_write_smu_register`.
3. PM table resolution and transfers execute in kernel space via `ioctl_resolve_pm_table` and `ioctl_update_pm_table`, followed by safe kernel-to-user buffer copying via `ioctl_read_pm_table`.
4. Transactions execute with elevated Administrator privileges under the protection of `Global\Access_PCI`.

### macOS Transports (x86 Hackintosh)

macOS provides two hardware access mechanisms on AMD systems:

1. **DirectHW.kext**: Connects to `DirectHWService` via Mach IOKit user clients. Performs port I/O against legacy ports `0xCF8` (address) and `0xCFC` (data) using the standard PCI Configuration Mechanism #1:
   - Target configuration address: `0x80000000 | (reg & 0xFC)`
   - Offset `0xB8` is written to `0xCF8`, the SMN address is written to `0xCFC`, offset `0xBC` is written to `0xCF8`, and the data DWORD is read or written at `0xCFC`.
   - DirectHW supports physical memory mapping (`kPrepareMap`), enabling PM table acquisition.
2. **IOPCIBridge Diagnostic Client (Kext-Free)**: Connects to Apple's native `IOPCIBridge` user client (`_kIOPCIDiagnosticsClientType = 0x99000001`).
   - Requires the boot argument `debug=0x144` in NVRAM (`kern.bootargs`).
   - Dispatches configuration space reads and writes directly without third-party kernel extensions.

---

## Architectural Summary

The separation between protocol logic in `mailbox.py` and low-level transport in platform modules guarantees identical SMU communication semantics across Linux, Windows, and macOS:

```
+-------------------------------------------------------------+
|               ZenMaster CLI / Library Layer                 |
+-------------------------------------------------------------+
                              |
+-------------------------------------------------------------+
|             SMU Facade (zenmaster/smu.py)                   |
|  - Dynamic CCD Fuse Detection (get_ccd_count)               |
|  - Prerequisite Retry Handling (transfer_with_retry)        |
+-------------------------------------------------------------+
                              |
+-------------------------------------------------------------+
|         Mailbox Protocol Engine (zenmaster/mailbox.py)      |
|  - Mailbox Triplets (MP1, RSMU, HSMP 0x3B10A8C)             |
|  - Standard Handshake & Polling Loop (poll_response)        |
+-------------------------------------------------------------+
                              |
+-------------------------------------------------------------+
|       Platform Transports with Cross-Process Mutex          |
|  - Linux:   /run/lock/access_pci.lock  (NB_ADDR / NB_DATA)  |
|  - Windows: Global\Access_PCI          (PawnIO IOCTLs)      |
|  - macOS:   /tmp/access_pci.lock       (DirectHW / IOPCI)   |
+-------------------------------------------------------------+
```

For broader module structure and CPU family definitions, see **[[Architecture]]**. For hardware diagnostic commands, refer to **[[CLI Usage]]** and **[[Troubleshooting]]**.
