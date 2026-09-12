# Power Management (PM) Table and Telemetry

The Power Management (PM) table is a continuous telemetry buffer maintained in DRAM by the AMD System Management Unit (SMU). The SMU periodically writes real-time sensor metrics to this buffer via direct memory access (DMA), including per-rail power consumption, voltages, temperatures, core frequencies, residency states, and active power limits.

ZenMaster interfaces directly with the SMU to query the table's version, allocate and retrieve the physical buffer address, trigger telemetry transfers, and decode both system-wide and per-core sensor metrics.

Accessing the PM table requires administrative privileges (`root` on Linux/macOS, elevated Administrator on Windows) to communicate with the SMU mailbox and map physical memory. On macOS, reading the PM table requires `DirectHW.kext` because memory mapping (`IOConnectMapMemory`) is necessary; the kext-free `IOPCIBridge` (`--iopci`) path is restricted to PCI configuration space and supports tuning commands only.

---

## PM Table Architecture and SMU Mailbox Protocol

Retrieving the PM table involves a three-stage mailbox sequence executed over the RSMU or MP1 interface:

1. **Table Version Query (`ver_op`)**:
   The driver issues `ver_op` to the SMU. The SMU returns a 32-bit unsigned integer (e.g., `0x00540004`) representing the telemetry table layout revision.
2. **Buffer Address Query (`addr_op`)**:
   The driver issues `addr_op` with an architecture-specific flag (`extra`) in `Arg0`. The SMU returns the base physical memory address where the table is staged. If `addr_64bit` is enabled, the 64-bit address is assembled from mailbox registers `Arg0` (bits [31:0]) and `Arg1` (bits [63:32]) as `(Arg1 << 32) | Arg0`. On 32-bit platforms, the physical address is read directly from `Arg0`.
3. **Telemetry DMA Transfer Trigger (`transfer_op`)**:
   The driver issues `transfer_op` with `extra` in `Arg0` to instruct the SMU to copy the current telemetry block from internal SRAM to the physical DRAM buffer. If the SMU reports status `0xFD` (`SMU_REJECTED_PREREQ`), the driver uses `transfer_with_retry` with backoff delays of 0.1s and 0.5s.
4. **Physical Memory Read**:
   The driver maps the physical address and reads `size` bytes, where `size` is resolved from `TABLE_SIZES[ver]` or defaults to `0x1000` (4096 bytes). On Windows, the signed PawnIO driver manages resolution, updating, and memory copying in kernel space via `ioctl_resolve_pm_table`, `ioctl_update_pm_table`, and `ioctl_read_pm_table`.

```
+---------------+     ver_op            +---------------+
|               | --------------------> |               |
|               | <-------------------- |               |
|               |     version (uint32)  |               |
|               |                       |               |
|   ZenMaster   |     addr_op(extra)    |    AMD SMU    |
|    Driver     | --------------------> |   Firmware    |
|   (OS/PCI)    | <-------------------- |               |
|               |     phys addr (32/64) |               |
|               |                       |               |
|               |   transfer_op(extra)  |               |
|               | --------------------> |               |
|               | <-------------------- |               |
|               |     SMU_OK (0x01)     +---------------+
|               |                               |
+---------------+                               | DMA Transfer
        |                                       v
        | Read physical bytes       +-----------------------+
        +-------------------------> |  Physical DRAM Buffer |
                                    +-----------------------+
```

---

## 46-Family PM Table Command Matrix (`PM_TABLE_CMDS`)

ZenMaster defines command mappings for 46 AMD CPU families across desktop, mobile, and server platforms in `zenmaster/pmtable.py`. Each entry defines the 5-tuple:

$$\text{PM\_TABLE\_CMDS}[\text{family}] = (\text{ver\_op}, \text{addr\_op}, \text{transfer\_op}, \text{addr\_64bit}, \text{extra})$$

| Family | Generation / Platform | `ver_op` | `addr_op` | `transfer_op` | `addr_64bit` | `extra` |
|---|---|---|---|---|---|---|
| `SummitRidge` | Zen 1 Desktop (Ryzen 1000) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `PinnacleRidge` | Zen+ Desktop (Ryzen 2000) | `0x0C` | `0x0B` | `0x3D` | `False` | `3` |
| `Threadripper` | Zen 1 HEDT (1900X-1950X) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `Naples` | Zen 1 Server (EPYC 7001) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `Colfax` | Zen+ HEDT (Threadripper 2000) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `RavenRidge` | Zen APU (Ryzen 2000G / 2000U) | `0x0C` | `0x0B` | `0x3D` | `False` | `3` |
| `RavenRidge2` | Zen APU Revision | `0x0C` | `0x0B` | `0x3D` | `False` | `3` |
| `Picasso` | Zen+ APU (Ryzen 3000G / 3000U) | `0x0C` | `0x0B` | `0x3D` | `False` | `3` |
| `Dali` | Zen APU (Athlon 3000 Series) | `0x0C` | `0x0B` | `0x3D` | `False` | `3` |
| `Pollock` | Zen Embedded APU | `0x0C` | `0x0B` | `0x3D` | `False` | `3` |
| `FireFlight` | Subor Custom APU | `0x0C` | `0x0B` | `0x3D` | `False` | `3` |
| `Rome` | Zen 2 Server (EPYC 7002) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `CastlePeak` | Zen 2 HEDT (Threadripper 3000) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `Matisse` | Zen 2 Desktop (Ryzen 3000) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `Milan` | Zen 3 Server (EPYC 7003) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `Chagall` | Zen 3 HEDT (Threadripper 5000WX) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `Vermeer` | Zen 3 Desktop (Ryzen 5000) | `0x08` | `0x06` | `0x05` | `True` | `0` |
| `Renoir` | Zen 2 APU (Ryzen 4000) | `0x06` | `0x66` | `0x65` | `False` | `0` |
| `Lucienne` | Zen 2 APU Refresh (Ryzen 5x00U) | `0x06` | `0x66` | `0x65` | `False` | `0` |
| `Cezanne_Barcelo` | Zen 3 APU (Ryzen 5000G / 5x25U) | `0x06` | `0x66` | `0x65` | `False` | `0` |
| `VanGogh` | Zen 2 Custom APU (Steam Deck) | `0x06` | `0x66` | `0x65` | `False` | `0` |
| `Mendocino` | Zen 2 Mobile (Ryzen 7x20U) | `0x06` | `0x66` | `0x65` | `False` | `0` |
| `Rembrandt` | Zen 3+ APU (Ryzen 6000) | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `PhoenixPoint` | Zen 4 APU (Ryzen 7040) | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `PhoenixPoint2` | Zen 4 APU Small Core Variant | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `HawkPoint` | Zen 4 APU Refresh (Ryzen 8040) | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `HawkPoint2` | Zen 4 APU Refresh Small Core | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `SonomaValley` | Zen 4 Embedded APU | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `StrixPoint` | Zen 5 / Zen 5c APU (Ryzen AI 300) | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `KrackanPoint` | Zen 5 / Zen 5c APU (8-core) | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `KrackanPoint2` | Zen 5 / Zen 5c APU Variant | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `StrixHalo` | Zen 5 High-Performance APU | `0x06` | `0x66` | `0x65` | `True` | `0` |
| `Raphael` | Zen 4 Desktop (Ryzen 7000) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `DragonRange` | Zen 4 Mobile HX (Ryzen 7045HX) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `StormPeak` | Zen 4 HEDT (Threadripper 7000WX) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `Genoa` | Zen 4 Server (EPYC 9004) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `Bergamo` | Zen 4c Server (EPYC 97x4) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `Siena` | Zen 4c Edge / Telco (EPYC 8004) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `Turin` | Zen 5 Server (EPYC 9005) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `TurinDense` | Zen 5c Server (EPYC 97x5) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `GraniteRidge` | Zen 5 Desktop (Ryzen 9000) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `FireRange` | Zen 5 Mobile HX (Ryzen 9045HX) | `0x05` | `0x04` | `0x03` | `True` | `0` |
| `Medusa1` | Zen 6 Client Architecture | `0x04` | `0x06` | `0x05` | `True` | `0` |
| `OlympicRidge` | Zen 6 Server Architecture | `0x04` | `0x06` | `0x05` | `True` | `0` |
| `Medusa2` | Zen 6 Mobile Architecture | `0x04` | `0x06` | `0x05` | `True` | `0` |
| `Dhyana` | Hygon Dhyana x86 | `0x08` | `0x06` | `0x05` | `True` | `0` |

---

## 86-Entry PM Table Size Matrix (`TABLE_SIZES`)

The SMU changes table byte length and structural layouts between microcode revisions. ZenMaster maps 86 distinct version identifiers to exact byte sizes in `zenmaster/pmtable.py`. Unlisted versions fall back to `DEFAULT_TABLE_SIZE = 0x1000` (4096 bytes).

ZenMaster v1.2.0 added 28 struct sizes, expanding coverage across StormPeak workstation platforms, Strix Point and Krackan Point APUs, Granite Ridge and Fire Range desktop/mobile silicon, and Strix Halo.

### Complete Version Size Matrix

| PM Table Version | Size (Hex) | Size (Bytes) | Target Microarchitecture / Silicon Class | Status in v1.2.0 |
|---|---|---|---|---|
| `0x00000400` | `0x948` | 2376 | Raphael Engineering Sample | New in v1.2.0 |
| `0x001E0001` | `0x568` | 1384 | Raven Ridge / Picasso APU | Existing |
| `0x001E0002` | `0x580` | 1408 | Raven Ridge / Picasso APU | Existing |
| `0x001E0003` | `0x578` | 1400 | Raven Ridge / Picasso APU | Existing |
| `0x001E0004` | `0x608` | 1544 | Raven Ridge / Picasso APU | Existing |
| `0x001E0005` | `0x608` | 1544 | Raven Ridge / Picasso APU | Existing |
| `0x001E000A` | `0x608` | 1544 | Picasso Embedded APU | Existing |
| `0x001E0101` | `0x608` | 1544 | Picasso APU Revision | Existing |
| `0x00240003` | `0x18AC` | 6316 | CastlePeak / Matisse (Zen 2 Multi-CCD) | Existing |
| `0x00240503` | `0xD7C` | 3452 | CastlePeak / Matisse | Existing |
| `0x00240603` | `0xAB0` | 2736 | CastlePeak / Matisse | Existing |
| `0x00240703` | `0x7E4` | 2020 | CastlePeak / Matisse | Existing |
| `0x00240802` | `0x7E0` | 2016 | CastlePeak / Matisse | Existing |
| `0x00240803` | `0x7E4` | 2020 | CastlePeak / Matisse | Existing |
| `0x00240902` | `0x514` | 1300 | CastlePeak / Matisse (Zen 2 Single-CCD) | Existing |
| `0x00240903` | `0x518` | 1304 | CastlePeak / Matisse (Zen 2 Single-CCD) | Existing |
| `0x002D0008` | `0x1AB0` | 6832 | Milan / Vermeer / Chagall (Zen 3 Server/Desktop) | Existing |
| `0x002D0803` | `0x894` | 2196 | Milan / Vermeer / Chagall | Existing |
| `0x002D0903` | `0x594` | 1428 | Milan / Vermeer / Chagall | Existing |
| `0x00370000` | `0x794` | 1940 | Renoir / Lucienne APU | Existing |
| `0x00370001` | `0x884` | 2180 | Renoir / Lucienne APU | Existing |
| `0x00370002` | `0x88C` | 2188 | Renoir / Lucienne APU | Existing |
| `0x00370003` | `0x8AC` | 2220 | Renoir / Lucienne APU | Existing |
| `0x00370004` | `0x8AC` | 2220 | Renoir / Lucienne APU | Existing |
| `0x00370005` | `0x8C8` | 2248 | Renoir / Lucienne APU | Existing |
| `0x00380005` | `0x1BB0` | 7088 | Vermeer / Chagall (Zen 3 Desktop & Threadripper) | Existing |
| `0x00380505` | `0xF30` | 3888 | Vermeer / Chagall | Existing |
| `0x00380605` | `0xC10` | 3088 | Vermeer / Chagall | Existing |
| `0x00380705` | `0x8F0` | 2288 | Vermeer / Chagall | Existing |
| `0x00380804` | `0x8A4` | 2212 | Vermeer / Chagall | Existing |
| `0x00380805` | `0x8F0` | 2288 | Vermeer / Chagall | Existing |
| `0x00380904` | `0x5A4` | 1444 | Vermeer / Chagall (Single-CCD) | Existing |
| `0x00380905` | `0x5D0` | 1488 | Vermeer / Chagall (Single-CCD) | Existing |
| `0x003F0000` | `0x7AC` | 1964 | Van Gogh APU (Steam Deck) | Existing |
| `0x00400001` | `0x910` | 2320 | Cezanne / Barcelo APU | Existing |
| `0x00400002` | `0x928` | 2344 | Cezanne / Barcelo APU | Existing |
| `0x00400003` | `0x94C` | 2380 | Cezanne / Barcelo APU | Existing |
| `0x00400004` | `0x944` | 2372 | Cezanne / Barcelo APU | Existing |
| `0x00400005` | `0x944` | 2372 | Cezanne / Barcelo APU | Existing |
| `0x00450004` | `0xAA4` | 2724 | Rembrandt APU (Zen 3+) | Existing |
| `0x00450005` | `0xAB0` | 2736 | Rembrandt APU (Zen 3+) | Existing |
| `0x004C0003` | `0xB18` | 2840 | Phoenix Point APU (Zen 4) | Existing |
| `0x004C0004` | `0xB1C` | 2844 | Phoenix Point APU (Zen 4) | Existing |
| `0x004C0005` | `0xAF8` | 2808 | Phoenix Point APU (Zen 4) | Existing |
| `0x004C0006` | `0xAFC` | 2812 | Phoenix Point APU (Zen 4) | Existing |
| `0x004C0007` | `0xB00` | 2816 | Phoenix Point APU (Zen 4) | Existing |
| `0x004C0008` | `0xAF0` | 2800 | Phoenix Point / Hawk Point APU | Existing |
| `0x004C0009` | `0xB00` | 2816 | Phoenix Point / Hawk Point APU | New in v1.2.0 |
| `0x00540000` | `0x828` | 2088 | Raphael Dual-CCD (Zen 4 Desktop 12/16-core) | Existing |
| `0x00540001` | `0x82C` | 2092 | Raphael Dual-CCD | Existing |
| `0x00540002` | `0x87C` | 2172 | Raphael Dual-CCD | Existing |
| `0x00540003` | `0x89C` | 2204 | Raphael Dual-CCD | Existing |
| `0x00540004` | `0x8BC` | 2236 | Raphael Dual-CCD / EPYC 4004 | Existing |
| `0x00540005` | `0x8C8` | 2248 | Raphael Dual-CCD | Existing |
| `0x00540100` | `0x618` | 1560 | Raphael Single-CCD / Dragon Range (6/8-core) | Existing |
| `0x00540101` | `0x61C` | 1564 | Raphael Single-CCD / Dragon Range | Existing |
| `0x00540102` | `0x66C` | 1644 | Raphael Single-CCD / Dragon Range | Existing |
| `0x00540103` | `0x68C` | 1676 | Raphael Single-CCD / Dragon Range | Existing |
| `0x00540104` | `0x6A8` | 1704 | Raphael Single-CCD / Dragon Range | Existing |
| `0x00540105` | `0x6B4` | 1716 | Raphael Single-CCD / Dragon Range | Existing |
| `0x00540108` | `0x6BC` | 1724 | Raphael Single-CCD / Dragon Range | New in v1.2.0 |
| `0x00540208` | `0x8D0` | 2256 | Raphael Dual-CCD Revision | New in v1.2.0 |
| `0x005C0002` | `0x1E3C` | 7740 | StormPeak (Zen 4 Threadripper 7000WX, 12 CCDs) | New in v1.2.0 |
| `0x005C0003` | `0x1E48` | 7752 | StormPeak (Zen 4 Threadripper 7000WX, 12 CCDs) | New in v1.2.0 |
| `0x005C0102` | `0x1A14` | 6676 | StormPeak (Zen 4 Threadripper 7000WX, 8 CCDs) | New in v1.2.0 |
| `0x005C0103` | `0x1A20` | 6688 | StormPeak (Zen 4 Threadripper 7000WX, 8 CCDs) | New in v1.2.0 |
| `0x005C0202` | `0x15EC` | 5612 | StormPeak (Zen 4 Threadripper 7000WX, 6 CCDs) | New in v1.2.0 |
| `0x005C0203` | `0x15F8` | 5624 | StormPeak (Zen 4 Threadripper 7000WX, 6 CCDs) | New in v1.2.0 |
| `0x005C0302` | `0xD9C` | 3484 | StormPeak (Zen 4 Threadripper 7000WX, 4 CCDs) | New in v1.2.0 |
| `0x005C0303` | `0xDA8` | 3496 | StormPeak (Zen 4 Threadripper 7000WX, 4 CCDs) | New in v1.2.0 |
| `0x005C0402` | `0x974` | 2420 | StormPeak (Zen 4 Threadripper 7000WX, 2 CCDs) | New in v1.2.0 |
| `0x005C0403` | `0x980` | 2432 | StormPeak (Zen 4 Threadripper 7000WX, 2 CCDs) | New in v1.2.0 |
| `0x005D0008` | `0xD54` | 3412 | Strix Point (Zen 5 / Zen 5c 12-core APU) | New in v1.2.0 |
| `0x005D0009` | `0xD54` | 3412 | Strix Point (Zen 5 / Zen 5c 12-core APU) | New in v1.2.0 |
| `0x005D000A` | `0xD54` | 3412 | Strix Point (Zen 5 / Zen 5c 12-core APU) | New in v1.2.0 |
| `0x005D000B` | `0xD54` | 3412 | Strix Point (Zen 5 / Zen 5c 12-core APU) | New in v1.2.0 |
| `0x00620105` | `0x724` | 1828 | Granite Ridge & Fire Range (Zen 5 Single-CCD) | New in v1.2.0 |
| `0x00620205` | `0x994` | 2452 | Granite Ridge & Fire Range (Zen 5 Dual-CCD) | New in v1.2.0 |
| `0x00621102` | `0x724` | 1828 | Granite Ridge & Fire Range (Zen 5 Single-CCD Rev) | New in v1.2.0 |
| `0x00621202` | `0x994` | 2452 | Granite Ridge & Fire Range (Zen 5 Dual-CCD Rev) | New in v1.2.0 |
| `0x0064010C` | `0xE50` | 3664 | Strix Halo (Zen 5 16-core APU) | New in v1.2.0 |
| `0x0064020C` | `0xE50` | 3664 | Strix Halo (Zen 5 16-core APU) | New in v1.2.0 |
| `0x00650004` | `0xB74` | 2932 | Krackan Point (Zen 5 / Zen 5c 8-core APU) | New in v1.2.0 |
| `0x00650005` | `0xB78` | 2936 | Krackan Point (Zen 5 / Zen 5c 8-core APU) | New in v1.2.0 |
| `0x00650006` | `0xB80` | 2944 | Krackan Point (Zen 5 / Zen 5c 8-core APU) | New in v1.2.0 |
| `0x00650007` | `0xD54` | 3412 | Krackan Point (Zen 5 / Zen 5c 8-core APU) | New in v1.2.0 |

---

## Dynamic Multi-CCD Per-Core Telemetry Decoding

Per-core telemetry decoding in `zenmaster/sensors.py` extracts telemetry across multiple physical Core Complex Dies (CCDs) without hardcoding core counts per CPU marketing name.

### 1. Active Physical CCD Resolution (`smu.get_ccd_count()`)

Hardware fuse registers located on the System Management Network (SMN) record the physical manufacturing state of silicon chiplets. ZenMaster reads SMN registers `0x5D218` (`ccd_fuse1`) and `0x5D21C` (`ccd_fuse2`). On Zen 1 and Zen+ processors (Family 23, model != 113), an offset of `+0x40` is added (`0x5D258` and `0x5D25C`).

The active physical CCD count is resolved via bitfield arithmetic:

```python
ccd_fuse1 = 0x5D218
ccd_fuse2 = 0x5D21C
if family_int == 23 and model_int != 113:
    ccd_fuse1 += 0x40
    ccd_fuse2 += 0x40

present = read_smn(ccd_fuse1)
down = read_smn(ccd_fuse2)

disabled = ((down & 0x3F) << 2) | ((present >> 30) & 0x3)
enabled = ((present >> 22) & 0xFF) & ~disabled
count = enabled.bit_count()
ccd_count = count if count > 0 else 1
```

### 2. Candidate Core Count Expansion

The decoding function `read_core_sensors(data, ver, ccd_count)` determines candidate core slots using the family prefix `(ver >> 16) & 0xFF` and sub-ID `(ver >> 8) & 0xFF`:

- Raphael Dual-CCD (`0x54`), Granite Ridge Dual-CCD (`0x62`), Strix Halo (`0x64`), Matisse/Vermeer Multi-CCD (`0x24`, `0x2D`, `0x38`): initial candidate count is 16 cores.
- Strix Point and Krackan Point (`0x5D`, `0x65`): initial candidate count is 12 cores.
- Picasso (`0x1E`) and Van Gogh (`0x3F`): initial candidate count is 4 cores.
- Single-CCD configurations default to 8 cores.

When `ccd_count > 1` is detected from SMN fuses, the loop boundary scales dynamically:

$$\text{core\_count} = \max(\text{core\_count}, \text{ccd\_count} \times 8)$$

This supports multi-CCD topologies up to 16 cores while allocating appropriate candidate iterations for telemetry evaluation.

### 3. Architectural Base Offsets and 4-Byte Striding

Telemetry for each candidate core index $c$ (from 0 to $\text{core\_count} - 1$) is stored as consecutive 32-bit little-endian IEEE-754 floats. The byte offset for metric $m$ on core $c$ is:

$$\text{offset}(m, c) = \text{base}(m) + c \times 4$$

| Architecture Family | Table Versions / Sub-IDs | Power Base | Volt Base | Temp Base | Clock Base | FreqEff Base | C0% Base | CC1% Base | CC6% Base |
|---|---|---|---|---|---|---|---|---|---|
| **Raphael Dual-CCD** | `0x54` (sub-ID `0x00`, `0x02`, `0x08`) | `0x494` | `0x4D4` | `0x514` | `0x554` | `0x594` | `0x5D4` | `0x614` | `0x654` |
| **Raphael Single-CCD** | `0x54` (sub-ID `0x01`) | `0x494` | `0x4B4` | `0x4D4` | `0x4F4` | `0x514` | `0x534` | `0x554` | `0x574` |
| **Granite Ridge Dual-CCD** | `0x62` (sub-ID `0x02`, `0x12`) | `0x4B4` | `0x4F4` | `0x534` | `0x574` | `0x5B4` | `0x5F4` | `0x634` | `0x674` |
| **Granite Ridge Single-CCD**| `0x62` (sub-ID `0x01`, `0x11`) | `0x534` | `0x4D4` | `0x4F4` | `0x514` | *None* | `0x594` | `0x5B4` | `0x574` |
| **Matisse / Milan / Vermeer** | `0x24`, `0x2D`, `0x38` | `0x24C` | `0x26C` | `0x28C` | `0x2EC` | `0x30C` | `0x32C` | `0x34C` | `0x36C` |
| **Strix Point / Krackan** | `0x5D`, `0x65` | `0x9D4` | `0xA04` | `0xA34` | `0xA64` | `0xA94` | `0xAB4` | `0xAD4` | `0xAF4` |
| **Strix Halo** | `0x64` | `0xB90` | `0xBD0` | `0xC10` | `0xC50` | `0xC90` | `0xCD0` | `0xD10` | `0xD50` |
| **Renoir (Standard)** | `0x37` (`ver != 0x00370005`) | `0x300` | `0x320` | `0x340` | `0x3A0` | *None* | *None* | *None* | *None* |
| **Renoir (Revision)** | `0x37` (`ver == 0x00370005`) | `0x31C` | `0x33C` | `0x35C` | `0x3BC` | *None* | *None* | *None* | *None* |
| **Cezanne (Standard)** | `0x40` (`ver != 0x00400001`) | `0x320` | `0x340` | `0x360` | `0x3C0` | *None* | *None* | *None* | *None* |
| **Cezanne (Revision)** | `0x40` (`ver == 0x00400001`) | `0x304` | `0x324` | `0x344` | `0x3A4` | *None* | *None* | *None* | *None* |
| **Rembrandt / Phoenix** | `0x45`, `0x4C` | `0x320` | `0x340` | `0x360` | `0x3C0` | *None* | *None* | *None* | *None* |
| **Van Gogh** | `0x3F` | `0x238` | `0x248` | `0x258` | `0x288` | *None* | *None* | *None* | *None* |
| **Picasso** | `0x1E` (Clock offset `0x1C0`, / 1000) | `0x180` | `0x1A0` | `0x624` | `0x1C0` | *None* | *None* | *None* | *None* |

### 4. Down-Fused Core Filtering

Desktop processors with down-fused cores (such as 12-core models Ryzen 9 5900X, 7900X, and 9900X, or 6-core models Ryzen 5 5600X, 7600X, and 9600X) use the same physical PM table struct layout as their fully enabled 16-core or 8-core counterparts. Down-fused cores report `0.0`, negative numbers, or non-finite values across telemetry slots.

ZenMaster validates extracted metrics against boundary thresholds:

```python
# Discard inactive, down-fused, or unpopulated core entries
if power is None or power <= 0.0 or power >= 500.0:
    continue
if volt is None or volt <= 0.0 or volt >= 2.0:
    continue
if temp is None or temp <= 0.0 or temp >= 130.0:
    continue
if clk is None or clk <= 0.0 or clk >= 10.0:
    continue
```

Only core indices that satisfy all physical bounds are returned in `CoreSensors`. For a 12-core processor on a dual-CCD layout, cores 6 and 7 on CCD0 and cores 14 and 15 on CCD1 are dropped. The resulting list contains 12 active `CoreSensors` instances with hardware core index numbering intact.

---

## Command-Line Monitoring Options

ZenMaster provides three CLI commands for inspecting PM table telemetry.

### 1. Live Sensor and Per-Core Readout (`--sensors`)

Executing `zenmaster --sensors` displays active system-level sensors followed by the per-core telemetry table:

```
$ sudo zenmaster --sensors
CPU Temp    :     64.2 °C
CPU Load    :     18.4 %
Socket Power:     48.7 W
STAPM Value :     42.1 W
iGPU Clock  :   2200.0 MHz
iGPU Temp   :     58.1 °C
Mem Clock   :   3000.0 MHz

+------+----------+---------+---------+-----------+---------+-----+------+------+
| Core | Power(W) | Volt(V) | Temp(C) | Freq(GHz) | FreqEff | C0% | CC1% | CC6% |
+------+----------+---------+---------+-----------+---------+-----+------+------+
|    0 |    4.821 |   1.215 |    58.4 |     4.850 |   4.820 |  42 |    8 |   50 |
|    1 |    0.812 |   0.920 |    52.1 |     3.200 |   1.140 |   5 |   12 |   83 |
|    2 |    5.124 |   1.230 |    61.2 |     4.925 |   4.901 |  58 |    5 |   37 |
|    3 |    0.650 |   0.905 |    50.3 |     3.000 |   0.450 |   2 |    3 |   95 |
|    4 |    0.720 |   0.910 |    51.0 |     3.100 |   0.820 |   4 |    6 |   90 |
|    5 |    4.410 |   1.200 |    56.7 |     4.750 |   4.710 |  36 |   10 |   54 |
|    8 |    3.950 |   1.185 |    55.2 |     4.600 |   4.550 |  30 |   15 |   55 |
|    9 |    0.540 |   0.890 |    49.8 |     2.800 |   0.210 |   1 |    2 |   97 |
|   10 |    0.580 |   0.895 |    50.1 |     2.900 |   0.340 |   2 |    3 |   95 |
|   11 |    4.110 |   1.190 |    56.0 |     4.650 |   4.610 |  32 |   11 |   57 |
|   12 |    0.510 |   0.885 |    49.2 |     2.700 |   0.180 |   1 |    1 |   98 |
|   13 |    0.620 |   0.900 |    50.5 |     3.050 |   0.410 |   2 |    4 |   94 |
+------+----------+---------+---------+-----------+---------+-----+------+------+
```

In dual-CCD processors with disabled cores (e.g. Ryzen 9 7900X), unpopulated slots (`6`, `7`, `14`, `15`) are automatically omitted by the sanity filter. Optional columns (`FreqEff`, `C0%`, `CC1%`, `CC6%`) are displayed only when supported by the underlying PM table revision.

### 2. Labeled PM Table View (`--table`)

Executing `zenmaster --table` outputs decoded telemetry fields alongside the corresponding CLI tuning parameter that adjusts each limit:

```
$ sudo zenmaster --table
PM Table Version: 0x00540004
+-----------------------+-----------+----------------------+
|         Name          |   Value   |      Parameter       |
+-----------------------+-----------+----------------------+
| PPT LIMIT FAST        |    88.000 | fast-limit           |
| PPT VALUE FAST        |    48.712 |                      |
| PPT LIMIT SLOW        |    88.000 | slow-limit           |
| PPT VALUE SLOW        |    46.240 |                      |
| THM LIMIT CORE        |    85.000 | tctl-temp            |
| THM VALUE CORE        |    64.200 |                      |
| TDC LIMIT VDD         |    75.000 | tdc-limit            |
| TDC VALUE VDD         |    38.410 |                      |
| EDC LIMIT VDD         |   150.000 | edc-limit            |
| EDC VALUE VDD         |    62.150 |                      |
+-----------------------+-----------+----------------------+
```

`LIMIT` rows show configured thresholds; `VALUE` rows show real-time SMU readings.

### 3. Raw Hexadecimal and Float Table Dump (`--dump-table`)

For hardware verification or inspecting unmapped offsets, `zenmaster --dump-table` outputs raw 32-bit dwords in hexadecimal and IEEE-754 single-precision float representations:

```
$ sudo zenmaster --dump-table
+--------+------------+-----------+
| Offset |    Data    |   Value   |
+--------+------------+-----------+
| 0x0000 | 0x42B00000 |    88.000 |
| 0x0004 | 0x4242D917 |    48.712 |
| 0x0008 | 0x42B00000 |    88.000 |
| 0x000C | 0x4238F5C3 |    46.240 |
| 0x0010 | 0x42AA0000 |    85.000 |
| 0x0014 | 0x42806666 |    64.200 |
+--------+------------+-----------+
```

---

## Programmatic JSON Telemetry Schemas

Passing `--json` formats monitoring output as machine-readable JSON across all PM table commands.

### `--sensors --json` Schema

Emits a dictionary of system-wide sensor properties combined with a `cores` array of individual core objects:

```json
{
  "tctl_temp": 64.2,
  "cclk_busy": 18.4,
  "socket_power": 48.7,
  "stapm_value": 42.1,
  "gfx_clk": 2200.0,
  "gfx_temp": 58.1,
  "gfx_power": null,
  "gfx_volt": null,
  "mem_clk": 3000.0,
  "cores": [
    {
      "core": 0,
      "power": 4.821,
      "volt": 1.215,
      "temp": 58.4,
      "clk": 4.850,
      "freqeff": 4.820,
      "c0": 42.0,
      "cc1": 8.0,
      "cc6": 50.0
    },
    {
      "core": 1,
      "power": 0.812,
      "volt": 0.920,
      "temp": 52.1,
      "clk": 3.200,
      "freqeff": 1.140,
      "c0": 5.0,
      "cc1": 12.0,
      "cc6": 83.0
    }
  ]
}
```

### `--table --json` Schema

Emits the PM table version identifier and an ordered list of decoded telemetry fields:

```json
{
  "pm_table_version": "0x00540004",
  "fields": [
    {
      "name": "PPT LIMIT FAST",
      "value": 88.0,
      "flag": "fast-limit"
    },
    {
      "name": "PPT VALUE FAST",
      "value": 48.712,
      "flag": ""
    },
    {
      "name": "THM LIMIT CORE",
      "value": 85.0,
      "flag": "tctl-temp"
    }
  ]
}
```

### `--dump-table --json` Schema

Emits byte offsets, 32-bit hexadecimal data words, and unpacked float values for the entire table:

```json
{
  "pm_table": [
    {
      "offset": "0x0000",
      "data": "0x42B00000",
      "value": 88.0
    },
    {
      "offset": "0x0004",
      "data": "0x4242D917",
      "value": 48.712
    }
  ]
}
```

---

## Python Library Telemetry Integration

For scripts and monitoring daemons, the `zenmaster` package exposes high-level telemetry functions.

```python
from zenmaster import detect, smu

info = detect()

if smu.pm_table_supported(info.family):
    # Retrieve system-wide telemetry
    sensors = smu.read_pm_sensors(info.family)
    if sensors:
        print(f"Package Temp : {sensors.tctl_temp} °C")
        print(f"Package Power: {sensors.socket_power} W")

    # Retrieve per-core telemetry
    cores = smu.read_pm_core_sensors(info.family)
    if cores:
        for c in cores:
            print(f"Core {c.core:2d}: {c.clk:6.3f} GHz, {c.power:6.3f} W, {c.temp:5.1f} °C")
else:
    print(f"PM table is not supported on family '{info.family}'")
```

For advanced buffer decoding and raw access functions (`read_pm_table_full`, `read_core_sensors`, `read_sensors`), refer to **[[Library API]]** and **[[How ZenMaster Talks to the SMU]]**.
