# Third-party NVIDIA driver RE — what they found, how, and what (if anything) applies to our cleanroom

Date: 2026-12-27. The audit searched GitHub/the literature for existing reverse-engineering of
the NVIDIA driver that could inform our work. Two projects are substantive and were read in
full. This doc records **what they found and how** (understanding), an **honest applicability
assessment** for our cleanroom, and one **verified coverage extension**. Cleanroom boundary
stated up front: nothing here is adopted as spec; their addresses are for *different binaries*
(x64 621.12, Linux x86_64 580) than our primary targets (ARM64 621.47, Linux 620.85.02),
so no address transfers. We use their work as (a) independent corroboration and (b) leads we
verify in our own binaries.

## 1. Orbmu2k/NvidiaGsyncTweaks — hidden VRR registry values (nvlddmkm.sys 621.12, x64)

**What they found.** The display driver builds a **248-entry settings table** (their fn
`16A2A90`); every entry is `0x18` bytes `{wchar_t* name; DWORD* dest; DWORD default}`. A loop
(`16A4D93`) calls a reader (`195C7C0(name,dest)`) per entry, which reads a REG_DWORD from the
**adapter's driver registry key** via `ZwOpenKey` (path at `adapter+0x4568`) + `ZwQueryValueKey`;
missing values fall back to the table default. The key is
`HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\000N`
(Windows hands the miniport `...\Control\Video\{GUID}\0000`, a REG_LINK to the class key).
Settings are read **once at adapter start**. Separately, RM reads its ASCII-named values via a
helper (`1708F0`): per-adapter driver key (`IoOpenDeviceRegistryKey(PLUGPLAY_REGKEY_DRIVER)`) →
`...\Services\nvlddmkm` → RM-internal store, at display-RM construction (`149350`).

The headline value: **`vrrFrameSplitBehavior`** (default `0x80000055`) selects the LFC (frame
doubling) multiplier — bits 0-7 stickiness, bit16 lowest-fit, bit17 disable-stickiness. NVIDIA's
default engages LFC at ~58-65 FPS, causing 1x↔2x (60↔120 Hz) flicker/stutter on high-refresh
OLEDs; setting lowest-fit moves the switch point to the panel's real VRR minimum (~48 Hz).

**Methodology** (transferable): decompile → locate the settings-table builder → trace the
`ZwQueryValueKey` reader loop → extract names/offsets/defaults from the driver's own table →
rate each value's effect by confidence. They verified NVAPI interface IDs against
`nvapi64_impl.dll`'s `nvapi_QueryInterface` table (16-byte `{ptr,id}` entries, 2099 of them).

**Verified in our binary** (ARM64 621.47 `nvlddmkm.sys`, 103,534,312 B):
- Kernel-registry API imported from `ntoskrnl.exe`: `ZwOpenKey`, `ZwQueryValueKey`,
  `ZwCreateKey`, `ZwSetValueKey`, `ZwQueryKey`, `IoOpenDeviceRegistryKey`.
- RM value names present (ASCII): `RmVrrMaxFrameDeltaOverride`@0xf2ec40,
  `RmInternalVrrMclkOn2h1or`@0xf2f198, `RmCLFCDisable`@0xf8a0c8, `RMDisableVESADisplayID20`@
  0xf2ef48, `RMEnableMSCGConfig`@0xf2ef78, `RMOnDemandVBlank`@0xf2ebe8.
- VRR settings names present (UTF-16): `vrrFrameSplitBehavior`@0x15a1758,
  `enableVrrFrameSmoothing`@0x15a13e0, `vrrDeflickerMaxUs`@0x15a16d0, `enableAdaptiveSync`,
  `VRRAlwaysOn`, `vrrMaxRRx1k`, `disableOSVRR`, `forceVrrTearingMode`, `vrrNBTestMode`,
  `anomalousFrametimeDetectionCooldown`, `vrrSmartDetection`, `enableVrrFlipMetering`.
- `NvAdminDevice`@0xf1e160 (UTF-16); `CurrentControlSet`@0xdd3c02, `Control\Class`@0x1907806,
  `Services\nvlddmkm`@0xf0f6c6 (UTF-16). The class GUID is **not** a literal (built at runtime /
  via PnP REG_LINK — consistent with their model).

**This is a coverage extension**: our registry census (docs 44–72) covered **user-mode
`RegQueryValueEx*` imports in the Display.Driver DLLs**. The display miniport reads its settings
via **kernel `Zw*`** — a surface that census never covered. The names + API are confirmed present
in our binary. (Full table enumeration would mean locating the table-builder in our ARM64 binary
using their methodology; that is audit-coverage work, not a Linux perf lever.)

## 2. QuixiAI/nvdriver — "artificial restrictions" (Linux nv-kernel.o_binary 580.178.04, x86_64)

**What they found.** A centralized software-locking system keyed off a "brand switchboard"
(`OBJGPU+0x5419..0x5420`: `bIsGeForce/bIsQuadro/bIsTesla/bIsTitan/bIsVgx/bIsNvs`), gating:
- **PCIe P2P** blocked on Ampere+ GeForce/Titan via a 50-entry `.rodata` table (`0x05d59820`)
  whose first three entries match *before* the PCIe-switch allowlist entry — so even two 4090s
  behind an allowlisted PLX switch get P2P zeroed.
- **Resizable BAR** left at 256 MiB by default (`NVreg_EnableResizableBar` off).
- **Arch cutoff** `arch <= 0x15` excludes Maxwell/Pascal/Volta from the open module; `<= 0x17`
  on vGPU hosts.
- **Hypervisor/vGPU**: CPUID scans (`KVMKVMKVM`), per-cloud-provider PCI allowlists, 20-min/24-hr
  unlicensed-GRID throttle timers.
- **NVENC brand caps** + quiet GeForce downgrades (skips PCIe config tuning, disables perf mode
  `0x90`, restricts extra clock/perf domains to Quadro/Tesla, masks GR workstation caps).

**Methodology** (notable): a clean-room `#![no_std]` Rust reconstruction of the 580 kernel
driver, verified by **Unicorn binary oracles** (load the original x86_64 function + the Rust impl
on identical inputs, diff every return status / output byte / MMIO access — 28,889 registers,
2096/2096 RM controls at 0-diff) and **side-by-side VFIO VM runs** on 8× Tesla V100 (stock vs
Rust driver, unmodified userspace, FNV-1a output digests, 0-diff).

## 3. Honest applicability to our cleanroom

Our cleanroom (docs/03) is: **GTX 1650 Max-Q (TU117, arch 0x16) on Ubuntu 26.04, reversible
changes only** (env vars / runtime modes; no BIOS, no reboot, no driver replacement).

| project | applicable? | why |
|---|---|---|
| **nvdriver** | **No** | It *replaces the kernel driver* — not reversible, violates the cleanroom rule. Its unlocks target multi-GPU AI / datacenter / vGPU, not a single Turing gaming laptop. Our TU117 is arch 0x16, **not** excluded by the `arch<=0x15` cutoff (that hits Maxwell/Pascal/Volta). ReBAR is BIOS-gated (docs 03/46 already rejected). The "GeForce downgrades" (perf mode, PCIe tuning) are real software limits but lifting them needs driver replacement, and their effect on a TU117 *gaming* workload is unproven. |
| **Orbmu2k** | **Methodology yes, lever no** | Reversible registry methodology + backups is exactly cleanroom-shaped, and it explicitly supports the **GTX 16 series** (incl. 1650). **But the lever is a Windows registry tweak**, and our live target is **Linux/Ubuntu**. The Linux driver exposes **no equivalent env knob** (our getenv censuses, docs 40/41, found none for VRR/LFC). So the *understanding* transfers; the specific perf lever does not apply to our machine. |

**Bottom line, stated plainly**: neither project gives our Linux GTX 1650 Max-Q cleanroom a new
*reversible* performance lever. nvdriver is a driver replacement (out of scope, wrong workload);
Orbmu2k's fix is Windows-only. The performance levers that *do* apply to our machine remain
docs/03/44/54: shader-cache tuning, persistence mode, clock-lock/undervolt (+4-5 fps class),
CPU power policy. This is recorded so the audit does not overclaim these sources.

## 4. What genuinely transfers

1. **Understanding** (the user's stated first step): the driver's restriction architecture —
   brand switchboard, registry settings table read at adapter start, escape-header framing —
   enriches the audit's mental model and explains *why* certain consumer features are gated.
2. **Independent corroboration** of our cleanroom findings: their `NvlEscapeHeader`
   (`"NVDA"`/`"NV**"`, 48 B) and `0x08DE0008`→`NvAdminDevice` match what we found independently
   (docs 37, 55). Two cleanrooms reaching the same structure is stronger evidence than one.
3. **Coverage extension**: the kernel registry surface of `nvlddmkm.sys` (verified above) —
   documented so the registry audit is no longer silent about it.

## 5. Limits

- Their addresses/offsets are for different binaries (x64 621.12; Linux x86_64 580);
  none transfer to our ARM64 621.47 / Linux 620.85.02 targets. Only structural facts + names,
  verified in our binary, are used.
- The 248-entry settings table was **not** re-enumerated in our ARM64 binary (string-level
  confirmation only); doing so would apply their methodology to our binary — optional future
  audit-coverage work, not a perf lever.
- nvdriver's claims are its own; we did not run its driver or verify its 0-diff parity.
- Nothing written to any registry or system (read-only throughout).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Verification-round notes (2026-12-27)
- The lead's version is recorded as "x64 621.12" in the lead inventory and doc 74; this doc's
  "621.12/621.47" added an unexplained second version. Aligned to 621.12 in place (if Orbmu2k in
  fact covered 621.47 as well, that is not recorded anywhere in the audit's notes).
- The corroboration separates the numbers now: **their** `NvlEscapeHeader` is 48 B (`"NVDA"/"NV**"`);
  **our** independently-found NVDA-magic struct is 36 B (x86) / 32 B (ARM64) — same shape (magic +
  validation pattern), different width. The match is structural, not size-identical.
