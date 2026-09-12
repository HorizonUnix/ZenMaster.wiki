# CLI Usage

```
zenmaster [OPTIONS] [TUNING ARGS...]
```

ZenMaster exposes AMD power management and telemetry controls through a unified command-line interface. Tuning arguments use the `--name=value` syntax familiar from RyzenAdj, while query and control flags execute without values. SMU write operations require root privileges on Linux and macOS or Administrator privileges on Windows. Query options and CPU detection run unprivileged.

---

## Command Options

| Option | Requires Root | Description |
|---|---|---|
| `--help`, `-h` | No | List tuning arguments supported by the detected processor family |
| `--info` | No* | Print CPU identification, architecture, CCD count, CPUID, PM table info, mailbox type, and backend driver status |
| `--table` | Yes | Display formatted power management metrics table |
| `--sensors` | Yes | Output compact live sensor readings for temperature, load, power, and clocks |
| `--dump-table` | Yes | Dump raw telemetry table values with hexadecimal byte offsets |
| `--json` | No | Format command output as structured JSON |
| `--reapply=N` | Yes | Periodically reapply tuning parameters every N seconds in the foreground |
| `--version` | No | Print installed ZenMaster version and query PyPI for newer releases |
| `--iopci` | Yes | Force kext-free IOPCIBridge backend path on macOS |

\* `--info` runs without root privileges to report baseline CPU identification and CPUID. Hardware-level fields (SMU firmware version, SMU BIOS interface, active CCD fuse detection, and active driver status) require root access to read physical PCI registers. Without root, ZenMaster omits unprobed hardware lines rather than reporting false values.

Running `zenmaster` without arguments displays dynamic help for the detected platform.

---

## System Information (`--info`)

The `--info` command probes processor hardware, CPUID registers, SMN fuse registers, and active kernel backends. Output fields reflect genuine hardware state:

```
$ sudo zenmaster --info
Name       : AMD Ryzen 9 7950X 16-Core Processor
Family     : Raphael  (Zen 4)
Type       : Amd_Desktop_Cpu
Socket     : AM5_V1
CCDs       : 2
CPUID      : Family 25 (0x19), Model 97 (0x61), Stepping 2
PM Table   : Supported (0x00540004, 2236 bytes)
Tuning     : 44 commands supported
Mailbox    : MP1 / RSMU
Backend    : pci
Driver     : PCI direct access
SMU BIOS IF: 13
SMU Version: 84.79.0 (0x00544F00)
```

### Field Definitions

1. **Name**: Processor marketing string reported by CPUID function `0x80000002` through `0x80000004`.
2. **Family**: Microarchitecture family code and core generation (for example, `Raphael (Zen 4)` or `StrixPoint (Zen 5)`).
3. **Type**: Silicon classification (`Amd_Desktop_Cpu` for desktop/server chips, `Amd_Apu` for monolithic mobile/desktop APUs).
4. **Socket**: Hardware command dispatch table (`AM4_V1`, `AM4_V2`, `FP6_AM4`, `FT6_FP7_FP8`, `AM5_V1`, `AM5_MOBILE`, `AM5_FIRERANGE`, `FP10_AM5`, `FF3`, or `FT5_FP5_AM4`).
5. **CCDs**: Physical active Core Complex Die count. ZenMaster reads SMN fuse registers `0x5D218` and `0x5D21C` (offset by `+0x40` on Zen 1) to determine active chiplet topology. Omitted if unresolved.
6. **CPUID**: Base and extended CPUID values displayed simultaneously in decimal and two-digit hexadecimal notation.
7. **PM Table**: Telemetry table support status, hexadecimal version tag, and byte size looked up in `TABLE_SIZES`.
8. **Tuning**: Total count of registered tuning commands supported by the active socket profile.
9. **Mailbox**: SMU interface type. Reports `HSMP (Server)` on enterprise platforms using socket `FP10_AM5` or `MP1 / RSMU` on client platforms.
10. **Backend**: Active platform hardware interface (`pci`, `ryzen_smu`, `pawnio`, `directhw`, or `iopci`).
11. **Driver**: Kernel module or hardware access provider status string.
12. **SMU BIOS IF**: BIOS communication interface version returned from SMU opcode `0x03`.
13. **SMU Version**: Formatted firmware string (`major.minor.revision`) and raw 32-bit hexadecimal representation.

### Unprivileged `--info` Output

When executed without root or administrative privileges, hardware mailbox queries cannot execute:

```
$ zenmaster --info
Name       : AMD Ryzen 9 7950X 16-Core Processor
Family     : Raphael  (Zen 4)
Type       : Amd_Desktop_Cpu
Socket     : AM5_V1
CPUID      : Family 25 (0x19), Model 97 (0x61), Stepping 2
PM Table   : Supported
Tuning     : 44 commands supported
Mailbox    : MP1 / RSMU
```

### Structured JSON Schema (`--info --json`)

Combining `--info` with `--json` outputs a clean, machine-parseable dictionary:

```json
{
  "name": "AMD Ryzen 9 7950X 16-Core Processor",
  "family": "Raphael",
  "arch": "Zen 4",
  "type": "Amd_Desktop_Cpu",
  "socket": "AM5_V1",
  "cpu_family_int": 25,
  "cpu_model_int": 97,
  "cpu_stepping_int": 2,
  "pm_table_supported": true,
  "tuning_args_count": 44,
  "mailbox": "MP1/RSMU",
  "pm_table_version": "0x00540004",
  "pm_table_size": 2236,
  "ccd_count": 2,
  "backend": "pci",
  "driver": {
    "name": "pci",
    "version": "unknown",
    "min_version": "0.1.7",
    "ok": true,
    "reason": "ok"
  },
  "bios_if_version": 13,
  "smu_version": "84.79.0",
  "smu_version_hex": "0x00544F00"
}
```

---

## Tuning Command Syntax

Tuning commands accept integer values or encoded multi-token parameters:

```bash
sudo zenmaster --stapm-limit=28000 --fast-limit=35000 --slow-limit=30000 --tctl-temp=85
```

- **Value arguments**: Written as `--argument=value`. Accepts decimal numbers or hexadecimal strings prefixed with `0x`.
- **Parameter Aliases**: `tctl-limit` is an official alias for `tctl-temp`. Passing `--tctl-limit=85` maps directly to `tctl-temp`.
- **Automatic Unit Conversion**: Passing millidegrees (for example `--tctl-temp=85000`) triggers automatic division by 1000 to convert to Celsius. On enterprise HSMP interfaces, PBO scalar values greater than or equal to 100 automatically divide by 10.
- **Flag arguments**: Control arguments such as `--enable-oc`, `--disable-oc`, `--power-saving`, `--max-performance`, and `--disable-prochot` pass without values.
- **Per-Core Addressing**: Arguments such as `--set-coper` and `--oc-clk-per-core` accept compound tokens using `:` or `,` delimiters. See [[Tuning Arguments]] for bitfield layout specifications.

### Command Execution Feedback

ZenMaster writes each parameter to the SMU mailbox and reports execution status per opcode:

```
$ sudo zenmaster --stapm-limit=28000 --tctl-temp=85
stapm-limit [MP1 0x14] = 28000 -> OK
tctl-temp [MP1 0x19] = 85 -> OK
```

When an argument maps across multiple mailboxes or alternative opcodes, ZenMaster attempts delivery in sequence until acknowledged.

---

## Non-Destructive Query Commands

ZenMaster v1.2.0 supports 25 non-destructive query arguments. These read SMU registers, fused silicon records, and telemetry addresses without altering operating limits.

Every query argument operates as a flag without an assigned value.

| Query Flag | Target Interface | Description | Returned Data |
|---|---|---|---|
| `--test` | HSMP | Verifies mailbox handshake responsiveness | Return status |
| `--get-smu-version` | SMU / HSMP | Read SMU firmware revision | 32-bit version word |
| `--get-interface-version` | HSMP | Read HSMP protocol interface revision | Interface version integer |
| `--get-metrics-table-version` | HSMP | Read enterprise metrics table layout version | Table layout integer |
| `--get-metrics-table` | HSMP | Trigger DMA transfer of metrics table to RAM | Return status |
| `--get-metrics-table-dram-address` | HSMP | Query DRAM physical address of metrics table | 64-bit physical address |
| `--get-pbo-scalar` | SMU / HSMP | Read current Precision Boost Overdrive scalar multiplier | Scaled integer |
| `--get-sustained-power-and-thm-limit` | SMU | Read factory fused sustained power and thermal ceiling | Packed power and temp |
| `--get-overclocking-support` | SMU | Read fused overclocking capability bitmask | Bitfield flags |
| `--get-max-cpu-clk` | SMU | Read maximum allowed core frequency limit | Frequency in MHz |
| `--get-min-gfx-clk` | SMU | Read minimum allowed graphics clock limit | Frequency in MHz |
| `--get-max-gfx-clk` | SMU | Read maximum allowed graphics clock limit | Frequency in MHz |
| `--get-curr-gfx-clk` | SMU | Read instantaneous graphics clock frequency | Frequency in MHz |
| `--get-core-performance-order` | SMU / HSMP | Read preferred core ranking order | Packed core identifiers |
| `--get-coper` | SMU / HSMP | Query Curve Optimizer offset or PSM margin | Offset value |
| `--get-cogfx` | SMU / HSMP | Query iGPU Curve Optimizer offset | Offset value |
| `--get-pbo-fused-power-limit` | SMU | Read factory fused PPT sustained power limit | Power in mW |
| `--get-pbo-fused-slow-limit` | SMU | Read factory fused PPT slow power limit | Power in mW |
| `--get-pbo-fused-fast-limit` | SMU | Read factory fused PPT fast power limit | Power in mW |
| `--get-pbo-fused-apu-slow-limit` | SMU | Read factory fused APU slow power limit | Power in mW |
| `--get-pbo-fused-vrmtdc-limit` | SMU | Read factory fused VRM TDC current limit | Current in mA |
| `--get-pbo-fused-vrmsoc-current` | SMU | Read factory fused VRM SoC current limit | Current in mA |
| `--get-pbo-fused-tctl-temp` | SMU | Read factory fused Tctl temperature limit | Temperature in °C |
| `--get-coper-options` | SMU | Read available per-core Curve Optimizer ranges | Capability bitfield |
| `--get-cogfx-options` | SMU | Read available iGPU Curve Optimizer ranges | Capability bitfield |

### Query CLI Example

```
$ sudo zenmaster --get-pbo-scalar --get-max-cpu-clk
get-pbo-scalar [RSMU 0x6D] -> OK = 10 (0x0000000A)
get-max-cpu-clk [RSMU 0x6E] -> OK = 5750 (0x00001676)
```

In JSON mode, the returned reading is stored directly in the `returned` field:

```json
{
  "cpu": "AMD Ryzen 9 7950X 16-Core Processor",
  "family": "Raphael",
  "socket": "AM5_V1",
  "backend": "pci",
  "results": [
    {
      "arg": "get-max-cpu-clk",
      "value": 0,
      "mailbox": "RSMU",
      "opcode": 110,
      "status": 1,
      "error": null,
      "returned": 5750
    }
  ],
  "rejected": false
}
```

---

## Live Telemetry Monitoring

ZenMaster reads live telemetry from the SMU Power Management (PM) table via physical DRAM mapping.

### Key Sensor Readout (`--sensors`)

```
$ sudo zenmaster --sensors
CPU Temp    :     52.3 °C
CPU Load    :     14.2 %
Socket Power:     38.6 W
iGPU Clock  :    600.0 MHz
Mem Clock   :   3000.0 MHz
```

When run with `--json`, `--sensors` produces structured telemetry consumed by monitoring daemons:

```bash
sudo zenmaster --sensors --json
```

```json
{
  "stapm_limit": null,
  "stapm_value": 28.4,
  "tctl_temp": 52.3,
  "cclk_busy": 14.2,
  "socket_power": 38.6,
  "gfx_clk": 600.0,
  "gfx_temp": 46.0,
  "mem_clk": 3000.0
}
```

### Formatted PM Table (`--table`)

The `--table` command parses architecture-specific floats across the PM table buffer. It prints active power thresholds, electrical current rails, thermal temperatures, and per-core boost limits. See [[PM Table and Monitoring]] for detailed field mappings across processor generations.

### Raw Hexadecimal Dump (`--dump-table`)

For driver development or reversing table revisions, `--dump-table` outputs raw 32-bit words alongside byte offsets:

```
$ sudo zenmaster --dump-table
[0x0000] 0x00540004 (float: 7.707e-40)
[0x0004] 0x41E80000 (float: 29.000)
[0x0008] 0x420C0000 (float: 35.000)
...
```

---

## Periodic Loop (`--reapply=N`)

Host firmware or OEM power management utilities can overwrite SMU registers during runtime power transitions. To enforce parameters against BIOS resets, `--reapply=N` runs a persistent foreground loop executing every N seconds:

```bash
sudo zenmaster --stapm-limit=35000 --fast-limit=45000 --reapply=10
```

The loop runs until terminated by `SIGINT` (`Ctrl-C`) or `SIGTERM`. Minimum allowed interval is 1 second. For unattended background execution, configure a systemd service unit on Linux, a launchd daemon on macOS, or a Scheduled Task on Windows.

---

## Platform-Specific Options

### macOS IOPCIBridge Backend (`--iopci`)

On macOS, ZenMaster defaults to DirectHW.kext when present. Systems running macOS without kernel extensions can pass `--iopci` to direct SMU requests through the user client bridge:

```bash
sudo zenmaster --info --iopci
```

PM table telemetry is unavailable under `--iopci` due to Apple Silicon and Intel sandbox memory restrictions. Standard mailbox tuning and queries remain fully operational.

---

## Help Screen Example

The `--help` output queries hardware to present available commands for the host CPU:

```
$ zenmaster --help

ZenMaster - AMD Power Management Tool

Usage: zenmaster [OPTIONS] [TUNING ARGS...]

Options:
  --info           Show CPU and backend info
  --json           Machine-readable JSON output
  --reapply=N      Re-apply settings every N seconds (foreground)
  --version        Show version and check PyPI for a newer release
  --table          Show labeled power metrics table
  --dump-table     Dump raw PM table floats with hex offsets
  --sensors        Show compact live sensor readings

Tuning arguments for AMD Ryzen 9 7950X 16-Core Processor (Raphael, AM5_V1):

  Power limits:
    --stapm-limit=<mW>                 Sustained Power Limit (STAPM LIMIT)
    --fast-limit=<mW>                  Actual Power Limit (PPT LIMIT FAST)
    --slow-limit=<mW>                  Average Power Limit (PPT LIMIT SLOW)
    --ppt-limit=<mW>                   Platform Package Tracking power limit
    ...

Version: 1.2.1 by HorizonUnix under GPL-3.0 License
```

---

## Common Usage Examples

Inspect platform hardware and verified driver stack:
```bash
sudo zenmaster --info
```

Apply mobile power and thermal profile:
```bash
sudo zenmaster --stapm-limit=25000 --fast-limit=30000 --slow-limit=28000 --tctl-temp=88
```

Apply all-core Curve Optimizer undervolt:
```bash
sudo zenmaster --set-coall=-25
```

Set independent Curve Optimizer offsets per core:
```bash
sudo zenmaster --set-coper=0:-30 --set-coper=1:-20 --set-coper=2:-15
```

Query factory fused silicon limits in JSON:
```bash
sudo zenmaster --get-pbo-fused-power-limit --get-pbo-fused-tctl-temp --json
```

Monitor live metrics in tabular view:
```bash
sudo zenmaster --sensors
```
