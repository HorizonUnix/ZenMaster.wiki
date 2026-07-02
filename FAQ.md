# FAQ

### Is ZenMaster the same as RyzenAdj?

It's a pure-Python reimplementation with the same argument names and SMU semantics, so it's a drop-in for most uses. Differences: you install it with `pip` (no compiler), it uses PawnIO instead of WinRing0 on Windows, `--help` is dynamic, output can be JSON, and it's importable as a library. See the comparison on the [README](https://github.com/HorizonUnix/ZenMaster).

### Does it work on Intel?

No. ZenMaster is AMD-only and refuses to run on non-AMD CPUs.

### Do I need a kernel module on Linux?

Usually no, PCI direct access works on most systems. You only need the `ryzen_smu` module when **Secure Boot** is enabled, because kernel lockdown blocks raw PCI access. See **[[Installation]]**.

### Why does Windows need a separate driver?

User-space can't touch PCI config space directly on Windows. ZenMaster uses [PawnIO](https://github.com/namazso/PawnIO), a Microsoft-signed kernel driver with a narrow IOCTL interface, unlike WinRing0 (used by RyzenAdj), which has known CVEs and grants full physical-memory access. You install the PawnIO driver once; ZenMaster bundles the SMU module it loads into it.

### Does ZenMaster work on macOS?

Only on a Hackintosh; real Macs don't have AMD CPUs. It reaches the SMU through DirectHW.kext, or a kext-free fallback that can tune but not read the PM table. See **[[Installation]]** and **[[How ZenMaster Talks to the SMU]]**.

### Can OpenCore's spoofed SMBIOS confuse CPU detection on a Hackintosh?

No. ZenMaster reads `machdep.cpu.family`/`machdep.cpu.model` straight off CPUID via `sysctlbyname`, not SMBIOS, so a spoofed model name doesn't affect which chip ZenMaster thinks it's talking to.

### Are my settings permanent?

No. ZenMaster writes directly to the SMU at runtime; nothing is persisted. A reboot returns everything to firmware defaults. To keep settings applied, use `--reapply=N` or a startup service.

### How do I keep settings from being reset by other software?

Run the reapply loop: `sudo zenmaster --stapm-limit=15000 --reapply=15`. It re-applies on a timer until stopped.

### What units do the values use?

Power is **milliwatts** (`15000` = 15 W), current is **milliamps** (`40000` = 40 A), temperature is **°C**, clocks are **MHz**. `--oc-volt` takes a VID, not a voltage. Full list in **[[Tuning Arguments]]**.

### Why was my argument rejected?

Either it's not supported on your CPU, the value is out of range, or the SMU needs a prerequisite state (e.g. OC mode). The status on the output line tells you which. See **[[Troubleshooting]]**.

### How do I undervolt?

Use Curve Optimizer offsets. Negative values lower voltage: `sudo zenmaster --set-coall=-20` for all cores, or `--set-coper` per core. Test for stability and back off if it crashes.

### Can I read current power/temperature?

Yes, on CPUs with a PM table: `sudo zenmaster --table`. The `VALUE` rows are live readings; the `LIMIT` rows are what's set. See **[[PM Table and Monitoring]]**.

### Can I use ZenMaster from my own program?

Yes. `import zenmaster` for Python (see **[[Library API]]**), or drive the CLI with `--json` from any language.

### Which CPUs are supported?

First-gen Ryzen (Summit Ridge / Zen 1) through Ryzen 9000 and Strix Halo, APU and desktop. Run `zenmaster --info` to confirm detection. PM table support is a narrower list, see **[[PM Table and Monitoring]]**.

### How do I update?

```bash
pip install -U zenmaster
```

Check without updating: `zenmaster --version`, or `zenmaster.check_update()` from code.

### Is it safe?

It writes directly to the SMU, so wrong values can cause instability, throttling, or a hard lock. Nothing persists across reboot, so recovery is a restart, but tune incrementally and at your own risk.

### What license is it under?

GPL-3.0, by HorizonUnix.
