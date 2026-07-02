# Library API

ZenMaster is built to be embedded: in tuning utilities, dashboards, daemons, automation. The package ships type hints (`py.typed`), has zero mandatory dependencies, and behaves the same on Linux, Windows, and macOS. Non-Python apps can also drive the CLI with `--json` (see [[CLI Usage]]).

```python
import zenmaster
print(zenmaster.__version__)
```

## Top-level exports

```python
from zenmaster import (
    detect, resolve, CpuInfo,     # CPU detection
    apply, ApplyResult,           # high-level preset application
    runner,                       # opcode tables / arg lookup (no root)
    smu, SmuStatus,               # low-level SMU access + status codes
    table, read_sensors, PmSensors,   # PM table decode
    read_pm_sensors,              # read + decode the PM table in one call
    init, close, ensure_backend, active_backend,  # backend lifecycle
    is_available, module_status, ModuleStatus,    # driver/module status
    module_version, module_version_ok, driver_name,
    unavailable_reason,           # ready "why can't I apply" message
    secure_boot_enabled,          # Linux Secure Boot state (False elsewhere)
    pm_table_supported,           # does this family have a PM table
    send_mp1, send_rsmu, query_mp1, query_rsmu,   # raw mailbox access
    read_pm_table, read_pm_table_version, read_pm_table_full,
    send_arg,                     # apply one encoded value to every mailbox
    check_update,                 # PyPI update check
    ZenMasterError,               # exception base
    BackendUnavailable, SMUNotInitialized, UnsupportedCPU,
)
```

Everything above is also reachable on its submodule (`smu.module_status()`, `table.read_sensors()`, …). The top-level names exist so apps never have to import from the platform-specific `zenmaster.linux` / `zenmaster.windows` / `zenmaster.macos` themselves; `smu.py` already does that dispatch for you.

---

## CPU detection: no privileges needed

```python
from zenmaster import detect

info = detect()
info.name              # "AMD Ryzen 7 7840U"
info.family            # "PhoenixPoint"   (codename used everywhere else)
info.arch              # "Zen 3 - Zen 4"
info.type              # "Amd_Apu" | "Amd_Desktop_Cpu" | "Intel" | "Unknown"
info.cpu_family_int    # 25
info.cpu_model_int     # 116
info.cpu_stepping_int  # 1
```

`detect()` reads `/proc/cpuinfo` on Linux, `PROCESSOR_IDENTIFIER` on Windows, and `sysctlbyname` on macOS. It never needs root, and its result is cached for the life of the process, so calling it a second time doesn't re-parse anything. `info.family` is the codename you pass to every other call.

### Resolving from your own values

If your app already has the CPU name and the family/model/stepping integers from somewhere else, say a config file or a "what if this were a different chip" override, skip `detect()` and feed them in directly:

```python
from zenmaster import resolve

info = resolve("AMD Ryzen 9 7950X", 25, 97)   # name, cpu_family, cpu_model
info.family   # "Raphael"
info.type     # "Amd_Desktop_Cpu"
```

`resolve(name, cpu_family_int, cpu_model_int, cpu_stepping_int=0) -> CpuInfo` runs the same codename/type logic as `detect()` but on whatever you pass it, and unlike `detect()`, it's never cached; every call recomputes from its arguments, since it exists for exactly the case where you don't want the live-detected chip. Keep in mind that only `info.family` from a real `detect()` call should ever be handed to an SMU-writing function like `send_arg` or `apply`; feeding a made-up family into those sends real opcodes for that family to whatever hardware is actually attached. Use `resolve()` for display and preset-matching, not for deciding what to write.

`CpuInfo` is a `dataclass`:

```python
@dataclass
class CpuInfo:
    name: str
    arch: str
    family: str
    type: str
    cpu_family_int: int
    cpu_model_int: int
    cpu_stepping_int: int = 0
```

---

## Looking up what a CPU supports: no privileges needed

The `runner` module is pure data: socket maps and opcode tables. None of it touches hardware, so it works without root and on any machine, including one you don't own.

```python
from zenmaster import runner

runner.get_socket("Renoir")              # "FP6_AM4"
runner.get_supported_args("Renoir")      # ['stapm-limit', 'fast-limit', ...]
runner.all_known_args()                  # frozenset of every arg across all families
runner.is_flag_arg("enable-oc")          # True  (takes no value)
runner.is_flag_arg("stapm-limit")        # False (takes a value)
runner.is_supported("Renoir")            # True if the family has any opcode table at all

# Every (is_mp1, opcode) pair an arg maps to on a family
runner.lookup("Renoir", "stapm-limit")   # [(True, 0x14), (False, 0x31)]
```

`is_mp1=True` means the MP1 mailbox, `False` means RSMU. An argument can map to several pairs; `apply()` tries each.

---

## Initializing the SMU: needs root/admin

```python
from zenmaster import smu, BackendUnavailable

try:
    backend = smu.init()      # "ryzen_smu" | "pci" (Linux), "pawnio" (Windows), "directhw" | "iopci" (macOS)
except BackendUnavailable as e:
    # no driver, not root, Secure Boot, kext missing: the message says which
    print(e)
    raise SystemExit(1)

smu.active_backend()          # the active backend string, or None
```

`smu.init()` is idempotent; calling it again just returns the same backend without re-initializing. It raises `BackendUnavailable` (a `ZenMasterError`, which subclasses `RuntimeError`) on failure, with a message describing exactly what's missing. How each platform picks its backend, and why, is covered in full on [[How ZenMaster Talks to the SMU]].

When you're done, `smu.close()` releases whatever `init()` acquired (the Windows PawnIO handle, macOS's DirectHW/IOKit connection, the Linux file descriptor) and clears the cached state, so a later `init()` starts fresh:

```python
smu.close()
```

This matters for anything long-running that wants to drop access and reacquire it later rather than holding the handle for its whole lifetime; nothing calls it for you automatically.

### Readiness without exceptions

If you'd rather not catch exceptions, the facade gives you the same answers as plain values:

```python
from zenmaster import smu

smu.ensure_backend()       # init(), but returns the backend str, or None; never raises
smu.is_available()         # is the driver present at all?
smu.unavailable_reason()   # None if usable, else a ready-to-show message (defers to init())
```

`unavailable_reason()` is the one-call "why can't I apply?": it returns `None` when the SMU is usable, otherwise the exact message `init()` would have raised.

### Driver / module status

```python
from zenmaster import smu

st = smu.module_status()   # ModuleStatus
st.ok           # True if the driver is present and new enough
st.version      # a version string, or "unknown"
st.min_version  # "0.1.7" on Linux, "" where there's no minimum (PawnIO, DirectHW)
st.reason       # None when ok; else one of the strings below

smu.driver_name()       # "ryzen_smu" (Linux) | "PawnIO" (Windows) | "DirectHW"/"IOKit PCI" (macOS)
smu.module_version()    # the driver version string
smu.secure_boot_enabled()   # Linux SB state; always False on Windows/macOS
```

`ModuleStatus` is a `dataclass`; the same data powers the CLI's `Driver:` line under `--info`. `reason` distinguishes several states that used to collapse into one on Linux: `"not_installed"` (no `ryzen_smu` anywhere), `"unsigned"` (present but not signed for Secure Boot), `"not_loaded"` (installed and signed, just not loaded right now), `"too_old"` (loaded but below the minimum version), and `"unknown"` (loaded but its version couldn't be read).

---

## Applying a preset: the high-level path

`apply()` is the same translation layer the CLI uses: parse a preset string, look up opcodes, send to the SMU, collect a result per attempt.

```python
from zenmaster import apply, detect, smu

info = detect()
smu.init()

results, rejected = apply("--stapm-limit=15000 --tctl-temp=90", info.family)

for r in results:
    if r["error"]:
        print(r["arg"], "->", r["error"])
    else:
        print(r["arg"], r["mailbox"], hex(r["opcode"]),
              "->", smu.status_name(r["status"]))

if rejected:
    print("at least one argument was not accepted")
```

Signature:

```python
def apply(args_str: str, family: str) -> tuple[list[ApplyResult], bool]
```

- `args_str`: a preset string in CLI syntax (`"--name=value --flag ..."`).
- `family`: `info.family` from a real `detect()` call, not a `resolve()`-derived override (see the note above).
- Returns `(results, rejected)`. `rejected` is `True` if any argument failed to parse, wasn't supported on this family, or was rejected on every mailbox it maps to.

### `ApplyResult`

Every result is a `TypedDict` with a stable set of keys:

```python
class ApplyResult(TypedDict):
    arg: str            # normalized name, e.g. "stapm-limit"
    value: int          # value sent (after scaling / unsigned wrap)
    mailbox: str        # "MP1" | "RSMU"  ("" on a parse error)
    opcode: int         # SMU opcode  (0 on a parse error)
    status: int         # SmuStatus value
    error: str | None   # None on success; message on a parse/lookup error
    returned: int | None  # value read back for get-* queries, else None
```

Notes:
- `error` is `None` on success. Parse/lookup failures (unknown arg, missing value, an unparseable value, unclosed quote) come back as a single result with `error` set and no SMU call made, and `rejected` is `True` for all of these.
- For `get-*` queries, `returned` holds the read-back value when the query succeeded.
- Names are normalized to lowercase/hyphen form, so `--STAPM_LIMIT` and `--stapm-limit` produce the same `arg`.

Flag and query examples:

```python
apply("--enable-oc", info.family)        # flag, no value
apply("--power-saving", info.family)

results, _ = apply("--get-pbo-scalar", info.family)
for r in results:
    if r["returned"] is not None:
        print(r["arg"], "=", r["returned"])
```

---

## Low-level SMU access

When you want to send a specific opcode yourself, skip `apply()` and use `smu` directly. Look up the opcode with `runner.lookup` first.

```python
from zenmaster import smu, runner, detect

info = detect()
smu.init()

# Write: send_mp1 / send_rsmu return an SmuStatus code
for is_mp1, op in runner.lookup(info.family, "stapm-limit"):
    rc = smu.send_mp1(info.family, op, 15000) if is_mp1 \
         else smu.send_rsmu(info.family, op, 15000)
    print(smu.status_name(rc))

# Read: query_mp1 / query_rsmu return (status, [arg0..arg5])
status, out = smu.query_rsmu(info.family, 0x6D)   # get-pbo-scalar
if status == smu.SMU_OK:
    print("scalar =", out[0])
```

Signatures:

```python
smu.send_mp1(family, op, arg0=0)   -> int
smu.send_rsmu(family, op, arg0=0)  -> int
smu.query_mp1(family, op, arg0=0)  -> tuple[int, list[int]]
smu.query_rsmu(family, op, arg0=0) -> tuple[int, list[int]]
```

Calling any of these before `smu.init()` raises `SMUNotInitialized`, on every platform, from the same kind of check.

If you do your own value encoding (Curve Optimizer offsets, say) but want the "try every mailbox this arg maps to" logic, use `send_arg`, the primitive under `apply()`:

```python
from zenmaster import smu

# ensure_backend + lookup + per-mailbox send
for mailbox, opcode, status in smu.send_arg(info.family, "fast-limit", 35000):
    print(mailbox, hex(opcode), smu.status_name(status))
```

`send_arg(family, name, value) -> list[(mailbox, opcode, status)]` takes an already-encoded integer value (no scaling, no unsigned wrap; that's `apply()`'s job) and returns one tuple per mailbox the arg maps to. It raises `UnsupportedCPU` if `family` has no opcode table at all, and only swallows `OSError`/`struct.error`/`ctypes.ArgumentError` as a hardware rejection; anything else propagates as a real exception instead of looking like the SMU said no.

### Status codes

```python
from zenmaster import SmuStatus
from zenmaster import smu

smu.SMU_OK                # SmuStatus.OK == 0x01
smu.SMU_FAILED            # 0xFF
smu.SMU_UNKNOWN_CMD       # 0xFE
smu.SMU_REJECTED_PREREQ   # 0xFD
smu.SMU_REJECTED_BUSY     # 0xFC

smu.status_name(0x01)     # "OK"
```

`SmuStatus` is an `IntEnum`, so the `SMU_*` constants compare equal to plain ints and to the enum members.

---

## PM table

```python
from zenmaster import smu, detect
info = detect()
smu.init()

if smu.pm_table_supported(info.family):
    data, ver = smu.read_pm_table_full(info.family)   # (bytes, int) | None in one call
```

`read_pm_table_full` fetches the table and its version word together and is the one to reach for if you want both; `read_pm_table(family)` and `read_pm_table_version(family)` are thin wrappers around it for callers who only need one or the other. Decode the raw bytes yourself, or use the bundled decoder:

```python
from zenmaster.table import read_table
rows = read_table(data, ver)     # list[(label, value, arg_flag)]
```

This is the decoder behind `--table` (RyzenAdj-style limit/value pairs).

### Named sensors: `read_pm_sensors` / `PmSensors`

For monitoring you usually want named values, not a flat table. `read_pm_sensors` reads *and* decodes in one call (it calls `ensure_backend()` for you):

```python
from zenmaster import smu

s = smu.read_pm_sensors(info.family)   # PmSensors | None
if s:
    print(s.tctl_temp, s.cclk_busy, s.socket_power, s.gfx_clk)
```

`PmSensors` is a `dataclass`; any field not mapped for your table version is `None` (the same coverage RyzenAdj's `get_*` sensors have):

```python
@dataclass
class PmSensors:
    stapm_limit: float | None;  stapm_value: float | None
    fast_limit: float | None;   fast_value: float | None
    slow_limit: float | None;   slow_value: float | None
    tctl_temp: float | None;    cclk_busy: float | None
    socket_power: float | None; gfx_clk: float | None
    gfx_temp: float | None;     mem_clk: float | None
```

`smu.read_pm_sensors(family) -> PmSensors | None` returns `None` when the family has no PM table. The same data powers the CLI's `--sensors`. If you already hold the raw bytes, decode them directly with `table.read_sensors(data, ver) -> PmSensors`.

---

## Exceptions

```
ZenMasterError(RuntimeError)
├── BackendUnavailable     # smu.init() couldn't bring up a backend
├── SMUNotInitialized      # an SMU call before smu.init()
└── UnsupportedCPU         # a family with no opcode/socket mapping
```

All subclass `RuntimeError`, so existing `except RuntimeError` code keeps working; catch as narrowly or broadly as suits you.

```python
from zenmaster import smu, BackendUnavailable, ZenMasterError

try:
    smu.init()
except BackendUnavailable as e:
    ...   # specific
except ZenMasterError as e:
    ...   # any ZenMaster error
```

---

## Update check

```python
import zenmaster
newer = zenmaster.check_update()    # a version string if one exists, else None
```

It queries PyPI with a short timeout and returns the newer version string, or `None` if you're current or PyPI is unreachable.

---

## Examples ported from RyzenAdj

These are the two canonical RyzenAdj `lib`/Python samples, rewritten against ZenMaster. ZenMaster needs no `ctypes`, no `.so`/`.dll` on the path, and no WinRing0 driver copy; `import zenmaster` is the whole setup. Each `read_pm_table` / `read_pm_sensors` call reads the table fresh, so there's no separate refresh step.

### 1. Live PM-table dump

The RyzenAdj `get_table_values` monitor, ported. Reads the raw table once per second and prints every float in a terminal grid:

```python
import os, sys, time, struct
import zenmaster
from zenmaster import smu

info = zenmaster.detect()

if smu.ensure_backend() is None:
    sys.exit("ZenMaster could not get initialized (run as root/admin)")

print("pmtable version: {:x}".format(smu.read_pm_table_version(info.family)))

input("Press any key to show all pmtable values...")

while True:
    data = smu.read_pm_table(info.family)
    if not data:
        sys.exit("PM table is not available on this platform/family")
    values = struct.unpack("<{:d}f".format(len(data) // 4), data[: (len(data) // 4) * 4])

    columns, lines = os.get_terminal_size()
    table_columns = columns // 16          # 16 chars per table entry
    os.system("cls" if sys.platform == "win32" else "clear")
    table_rows = 0
    for index, value in enumerate(values):
        sys.stdout.write("{:3d}:{:8.2f}\t".format(index, value))
        if index % table_columns == table_columns - 1:
            sys.stdout.write("\n")
            table_rows += 1
            if table_rows >= lines - 1:
                sys.stdout.write("{:d} More entries ...".format(len(values) - 1 - index))
                break
    if index % table_columns != table_columns - 1:
        sys.stdout.write("\n")
    sys.stdout.flush()
    time.sleep(1)
```

### 2. Hold a preset against drift

The RyzenAdj `get_fast_limit` reapply loop, ported. Watches the live fast limit and re-applies the whole preset whenever it drifts off 35 W. `read_pm_sensors(...).fast_limit` replaces `get_fast_limit`, and a single `apply()` call replaces the per-field `set_*` calls:

```python
import sys, time
import zenmaster
from zenmaster import smu

info = zenmaster.detect()

if smu.ensure_backend() is None:
    sys.exit("ZenMaster could not get initialized (run as root/admin)")

preset = ("--fast-limit=35000 --slow-limit=22000 --slow-time=30 "
          "--tctl-temp=97 --apu-skin-temp=50 --vrmmax-current=100000 --max-performance")

print("Monitor if fast limit is not 35W")
while True:
    sensors = smu.read_pm_sensors(info.family)
    limit = round(sensors.fast_limit) if sensors and sensors.fast_limit is not None else None
    if limit != 35:
        print("reapply limits, because old limit was {}".format(limit))
        results, rejected = zenmaster.apply(preset, info.family)
        for r in results:
            if r["error"] or r["status"] != smu.SMU_OK:
                sys.stderr.write("{:s} -> {:s}\n".format(
                    r["arg"], r["error"] or smu.status_name(r["status"])))
    time.sleep(3)
```

> RyzenAdj's per-field error codes (`is not supported on this family` / `… on this SMU` / `rejected by SMU`) map onto ZenMaster's per-result `error` / `status`; `apply()` already collects one result per argument, so there's no manual error table to maintain. If you only want the reapply behavior with no custom logic, the CLI does it directly: `sudo zenmaster <preset> --reapply=3`.

---

## Full runnable example

A complete script lives in [`examples/demo.py`](https://github.com/HorizonUnix/ZenMaster/blob/main/examples/demo.py) in the repo. Install with dev extras to run the tests:

```bash
pip install "zenmaster[dev]"
pytest
```
