# Troubleshooting

Hardware configuration issues, driver unavailability, bus contention, or unsupported commands return structured error messages or SMU status codes. Begin diagnosis by running the hardware inspection command:

```bash
# Linux
sudo zenmaster --info

# Windows (Elevated Terminal)
zenmaster --info

# macOS
sudo python3 -m zenmaster --info
```

If the `Backend:` field reports an active driver name (`pci`, `ryzen_smu`, `pawnio`, `directhw`, or `iopci`), low-level hardware communication is functional. If initialization fails, review the backend-specific sections below.

---

## Privileges and Elevation

Interfacing with the AMD SMU requires access to PCI configuration registers or kernel driver nodes.

- **Linux**: Execute commands with `sudo`. If `sudo zenmaster` fails with *command not found*, the package was installed in a user directory not present in root's `PATH`. Run via the Python executable:
  ```bash
  sudo python3 -m zenmaster --info
  ```
- **Windows**: Open Command Prompt or PowerShell with elevated privileges (**Run as Administrator**). Standard user accounts cannot acquire PawnIO device handles.
- **macOS**: Execute commands with `sudo`. If the command is not on `PATH`, execute via `sudo python3 -m zenmaster`.

---

## Cross-Process PCI Mutex Contention

ZenMaster synchronizes all SMN and PCI root complex transactions across running processes using a system-wide named mutex with a 5000 ms timeout window.

### Contention Sources
- Concurrent hardware monitoring utilities querying the SMU or PCI configuration space simultaneously.
- Background services executing automated tuning or reapply loops (`--reapply=N`).
- Multiple overlapping instances of ZenMaster or third-party overclocking tools.

### Resolution by Platform

#### Linux (`/run/lock/access_pci.lock`)
ZenMaster acquires an exclusive non-blocking file lock (`fcntl.flock`) on `/run/lock/access_pci.lock` (falling back to `/tmp/access_pci.lock`):
1. If the mutex acquisition times out after 5000 ms, another process is holding the lock. Identify active processes accessing the lock file:
   ```bash
   sudo fuser /run/lock/access_pci.lock
   sudo lsof /run/lock/access_pci.lock
   ```
2. If permissions were altered, verify that the lock file allows read/write access (`0o666`) or remove stale lock files if the holding process has terminated.

#### Windows (`Global\Access_PCI`)
ZenMaster requests ownership of the Win32 named mutex `Global\Access_PCI` via `kernel32.CreateMutexW` and waits up to 5000 ms via `WaitForSingleObject`:
1. If a process terminates abnormally while holding the mutex, Windows flags `WAIT_ABANDONED` (`0x80`), which ZenMaster automatically recovers and treats as a successful acquisition.
2. If another running application holds the mutex beyond 5000 ms, terminate conflicting hardware polling services or wait for long-running operations to complete.

---

## SMU Communication Failures and Response Codes

When an argument is rejected or a mailbox operation fails, the SMU firmware writes a status code to the response register:

| Status Code | Identifier | Meaning | Resolution |
|---|---|---|---|
| `0x01` | `SMU_OK` | Command accepted and completed successfully | None required. |
| `0xFF` | `SMU_FAILED` | Bus timeout or hardware communication failure | The SMU did not clear the response register within the timeout threshold. Verify hardware stability; if the processor is hard-locked from excessive undervolting or overclocking, reboot the system. |
| `0xFE` | `SMU_UNKNOWN_CMD` | Opcode not recognized by active firmware | The parameter is not supported by the motherboard BIOS or SMU microcode revision on this family. Check supported arguments using `zenmaster --help`. |
| `0xFD` | `SMU_REJECTED_PREREQ` | Command rejected due to prerequisite conditions | The SMU rejected execution due to current power state or disabled preconditions (e.g. setting OC clocks without `--enable-oc`). ZenMaster automatically applies a 2-stage retry (0.01s and 0.1s delays) in `mailbox.py`. If persistent, ensure required mode flags precede the command. |
| `0xFC` | `SMU_REJECTED_BUSY` | SMU coprocessor busy | The SMU is processing another task. Reduce polling frequency across monitoring tools and re-execute. |

---

## Dragon Range and Fire Range: Absence of `vrmsoc` Commands

Attempting to configure SoC voltage or current limits (`--vrmsoc-current`, `--vrmsocmax-current`) on Dragon Range (Ryzen 7045HX series) or Fire Range (Ryzen 9000HX series) results in command rejection or an unsupported parameter error.

### Hardware Architecture Rationale
1. Dragon Range and Fire Range processors are BGA mobile adaptations of desktop AM5 multi-chiplet modules (Raphael and Granite Ridge), combining standard client CCDs with the desktop 6nm Client I/O Die (cIOD).
2. On desktop AM5 platforms (`SOCKET_AM5_V1`, `SOCKET_AM5_MOBILE`, `SOCKET_AM5_FIRERANGE`), SoC power delivery (VDDCR_SOC) is managed directly by external motherboard voltage regulator modules rather than autonomous APU mailbox controls.
3. Monolithic mobile APUs (Phoenix, Hawk Point, Strix Point) integrate CPU, GPU, and memory controllers onto a single silicon die and expose dedicated SMU mailbox commands for SoC current regulation. AM5 desktop-derived silicon omits these commands from firmware tables entirely.
4. Core voltage regulator parameters (`--vrm-current`, `--vrmmax-current`, `--tdc-limit`, `--edc-limit`) remain functional. Factory-fused SoC current limits can still be queried non-destructively via `zenmaster --get-pbo-fused-vrmsoc-current`.

---

## Backend Driver Resolution (`BackendUnavailable`)

If initialization raises `BackendUnavailable`, the operating system has restricted low-level bus access.

### Linux Resolution

1. **Verify Root Permissions**: Ensure the process is running as root (`UID 0`).
2. **Inspect PCI Configuration Node**: Verify existence and write permissions on the Host Bridge configuration node:
   ```bash
   ls -la /sys/bus/pci/devices/0000:00:00.0/config
   ```
3. **Kernel Lockdown (Secure Boot)**:
   - If kernel lockdown is active (`integrity` or `confidentiality` mode), the kernel prevents user-space writes to PCI configuration space and blocks physical memory access (`/dev/mem`).
   - Resolution: Install the `ryzen_smu` DKMS kernel module (`>= 0.1.7`). When Secure Boot is active, sign the module with a Machine Owner Key (MOK) and enroll it into the UEFI key database via `mokutil --import`.
4. **Outdated `ryzen_smu` Driver**:
   - ZenMaster requires the `/smn` interface introduced in `ryzen_smu` version 0.1.7. If the driver is older, update the repository, recompile, and reload:
     ```bash
     cd ryzen_smu && git pull && make && sudo make install
     sudo rmmod ryzen_smu && sudo modprobe ryzen_smu
     ```

### Windows Resolution

1. **Missing PawnIO Driver**:
   - Install the official PawnIO runtime: <https://github.com/namazso/PawnIO.Setup/releases/latest/download/PawnIO_setup.exe>.
   - Reboot Windows to register the kernel service.
2. **Device Handle Errors (`PawnIO device not found` / `LoadBinary failed`)**:
   - Confirm terminal elevation. Standard user terminals cannot access `\\?\GLOBALROOT\Device\PawnIO`.
   - Check Windows Event Viewer for driver signature enforcement blocks. PawnIO uses a valid Microsoft attestation signature.
   - If error code 1 (`INVALID_FUNCTION`) occurs, reinstall PawnIO.

### macOS Resolution

1. **DirectHW Backend**:
   - Requires `DirectHW.kext` loaded in the kernel cache: <https://github.com/joevt/directhw>.
   - Ensure System Integrity Protection (SIP) permits unsigned kernel extensions by setting `csr-active-config` to `03080000` in OpenCore.
2. **Kext-Free IOPCIBridge Backend**:
   - When running without `DirectHW.kext`, pass the `--iopci` flag or allow automatic fallback.
   - The Apple IOPCIBridge diagnostics client requires adding the `debug=0x144` argument to `boot-args` in NVRAM or bootloader configuration.
   - Note: The kext-free backend supports parameter tuning but cannot map DRAM physical addresses to read telemetry PM tables (`--sensors`, `--table`).

---

## Power Limit Drift and Parameter Retention

SMU parameter writes are non-persistent. System states return to firmware defaults upon reboot. In addition, OEM embedded controllers (EC) or vendor background services can periodically overwrite power limits.

To maintain targets continuously, use the reapply daemon mode:

```bash
sudo zenmaster --stapm-limit=15000 --fast-limit=20000 --reapply=15
```

This loops in the foreground, reapplying parameters every 15 seconds until interrupted (`Ctrl-C`). For background persistence, integrate this command into a systemd service unit on Linux or a Task Scheduler job on Windows.

---

## Silicon Instability and Hardware Lockups

Setting aggressive negative Curve Optimizer offsets or excessive clock overrides can exceed silicon stability thresholds, leading to system freezes, memory faults, or instant reboots.

Because ZenMaster registers values in volatile SMU registers without altering UEFI NVRAM:
1. Power cycle the system to reset the processor to factory firmware defaults.
2. Reduce tuning aggressiveness incrementally (e.g. decrease Curve Optimizer offsets from `-30` to `-15`) and stress test stability using compute workloads.

---

## Issue Reporting

If an unhandled exception or hardware communication failure persists, report the issue with full diagnostic output:

```bash
sudo zenmaster --info --json
```

File bug reports at the project repository: <https://github.com/HorizonUnix/ZenMaster/issues>.
