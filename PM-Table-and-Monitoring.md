# PM Table and Monitoring

The **PM table** is a block of live telemetry the SMU writes to memory: current power draw, temperatures, currents, and the limits in effect. ZenMaster can read it and present it three ways: a full labeled table (`--table`), a compact sensor readout (`--sensors`), or a raw float dump (`--dump-table`).

All three require elevated privileges (**root** on Linux/macOS, **Administrator** on Windows), because reading the table goes through the SMU. On macOS, the PM table also needs DirectHW.kext specifically; the kext-free `--iopci` path can tune but can't map physical memory, so it can't read the table.

## Which CPUs have a PM table

PM table support is per-family. Covered families:

> Raven Ridge, Picasso, Dali, Pollock, Renoir, Lucienne, Cezanne/Barcelo, Van Gogh (Steam Deck), Mendocino, Rembrandt, Phoenix Point, Hawk Point, Strix Point, Krackan Point, Strix Halo.

This is mostly APUs and mobile parts. If your family has a table, `zenmaster --help` shows the `--table` / `--dump-table` options; if not, they are hidden and the commands report that the table is unavailable.

Check programmatically:

```python
from zenmaster import detect, smu
info = detect()
print(smu.pm_table_supported(info.family))
```

---

## `--table`: labeled view

```
$ sudo zenmaster --table

PM Table Version: 0x00450005
+-----------------------+-----------+----------------------+
| STAPM LIMIT           |    15.000 | stapm-limit          |
| STAPM VALUE           |    12.441 |                      |
| PPT LIMIT FAST        |    20.000 | fast-limit           |
| PPT VALUE FAST        |    14.880 |                      |
| THM LIMIT CORE        |    90.000 | tctl-temp            |
| THM VALUE CORE        |    67.125 |                      |
+-----------------------+-----------+----------------------+
```

Each row is **label**, **value**, and (where applicable) the **tuning argument** that controls that limit. `LIMIT` rows are what you set; `VALUE` rows are what the CPU is doing right now. So `--table` is the way to confirm a limit actually took effect: set `--stapm-limit`, then read it back here.

Fields shown (when present in your table version) include STAPM / PPT fast / PPT slow / APU limits and values, the TDC/EDC VDD and SOC currents, the Tctl core temperature, APU and dGPU skin temperatures, the STAPM/slow time constants, and the CCLK boost setpoint / busy values. Fields that don't exist in your table version are omitted.

JSON form:

```bash
sudo zenmaster --table --json
```

```json
{
  "pm_table_version": "0x00450005",
  "fields": [
    { "name": "STAPM LIMIT", "value": 15.0, "flag": "stapm-limit" },
    { "name": "STAPM VALUE", "value": 12.44, "flag": "" }
  ]
}
```

---

## `--sensors`: compact live readout

Where `--table` shows every limit/value pair, `--sensors` shows just the key live sensors (CPU temp and load, socket power, iGPU clock/temp, memory clock) and omits any your table version doesn't map:

```
$ sudo zenmaster --sensors
CPU Temp    :     64.0 °C
CPU Load    :     38.5 %
Socket Power:     41.2 W
iGPU Clock  :   2400.0 MHz
Mem Clock   :   2400.0 MHz
```

The real win is `--json`, which emits the full structured sensor object (a `PmSensors`), so a monitoring script consumes it directly instead of parsing `--table` labels:

```bash
sudo zenmaster --sensors --json
```

The sensor coverage matches RyzenAdj's `get_*` getters per table version: a field is shown only when that table revision maps it (so on some parts you'll see only temperature and the STAPM value). In the library this is one call: `smu.read_pm_sensors(family)` returns a `PmSensors`. See **[[Library API]]**.

---

## `--dump-table`: raw floats

For reverse-engineering or debugging field offsets, dump the table as raw 32-bit floats with their hex byte offsets:

```
$ sudo zenmaster --dump-table
| 0x0000 |    15.000 |
| 0x0004 |    12.441 |
| 0x0008 |    20.000 |
| 0x000C |    14.880 |
...
```

JSON form pairs each offset with its value:

```bash
sudo zenmaster --dump-table --json
```

```json
{
  "pm_table": [
    { "offset": "0x0000", "value": 15.0 },
    { "offset": "0x0004", "value": 12.44 }
  ]
}
```

---

## How the table is read

The fetch path differs by platform and backend, but the decoded result is the same everywhere:

- **Linux, `ryzen_smu` loaded**: read from the module's `/sys/kernel/ryzen_smu_drv/pm_table` sysfs file.
- **Linux, PCI direct**: ask the SMU for the table's physical address, trigger a transfer, then read it back over `/dev/mem`. This is subject to the kernel's `CONFIG_STRICT_DEVMEM`; if your kernel forbids `/dev/mem` access to that region, use the `ryzen_smu` module instead.
- **Windows**: the SMU returns the physical address, and PawnIO reads that memory back through the same `RyzenSMU.bin` module it uses for everything else.
- **macOS, DirectHW.kext**: the SMU returns the physical address, then DirectHW's IOKit client maps it (`IOConnectMapMemory`) so ZenMaster can read it directly. The kext-free `--iopci` path can't do this step at all, since `IOPCIBridge`'s diagnostics client only reaches config space, not physical memory.

The version word (e.g. `0x00450005`) selects which field-offset layout to decode, since the table layout changes between SMU firmware revisions. See [[How ZenMaster Talks to the SMU]] for the full mailbox-level detail behind each of these.

If you're building monitoring on top of ZenMaster, use the library: `smu.read_pm_sensors(family)` reads and decodes in one call to a named `PmSensors` object, `smu.read_pm_table_full(family)` gives you the raw `bytes` and version word together in one fetch, or `smu.read_pm_table(family)` / `smu.read_pm_table_version(family)` split that into two calls if you only need one half. The **[[Library API]]** page has two complete monitoring scripts (a live table dump and a hold-against-drift reapply loop, both ported from RyzenAdj).
