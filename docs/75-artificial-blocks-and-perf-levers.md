# NVIDIA's artificial performance/capability blocks — and the levers that remove them

Date: 2026-12-27. Research pass requested by the user: "improvements in performance or manual
blocks fixed by nvidia or similar." This catalogs the software-enforced capability blocks NVIDIA
imposes independently of silicon ("manual blocks"), the performance levers that remove or work
around them, and — critically — **what actually applies to our cleanroom target hardware**.

Cleanroom framing (unchanged from docs 73–74): third-party RE is the **lead**, our artifacts are
the **spec**. The primary lead here is the `nvdriver` project's reverse-engineering audit of
NVIDIA **580.178.04** `nv-kernel.o_binary` ("artificial restrictions" REA). Their specific
addresses/offsets are **not adopted**; every mechanism below was re-located and, where noted,
re-verified in **our own** artifacts (Linux 620.85.02 `nv-kernel.o_binary`, 595.112.07 open-module
source, 620.85.02 userspace libs). Version deltas are called out, never hidden.

## 0. Our artifacts used for verification

| artifact | version | role |
|---|---|---|
| `zword-samples/nv-kernel.o_binary` | **620.85.02** (x86-64, not stripped, 19.5 MB, 21 k symbols) | RM core — brand caps, P2P, CUDA-limit, PCIe |
| `tooling/nvsrc/kernel-open/nvidia/nv-pci.c` (+ `nv-reg.h`) | **595.112.07** (open source, the live driver's source) | Resizable-BAR gate — directly readable |
| `work-opencode/pkg/libnvidia-encode.so.620.85.02` | 620.85.02 | NVENC API surface (session caps enforced via brand caps) |
| `work-opencode/pkg/libcuda.so.620.85.02` | 620.85.02 | CUDA runtime (issues the CUDA-limit control) |

Naming note: 580.x used generated `_nvNNNNNNrm` symbol names; **620.85.02 uses readable names**
(`deviceCtrlCmd*`, `cl*`, `kbif*`, `gpuboostmgr*`). That is why we could re-locate each mechanism
by name in our binary rather than trusting a foreign address.

## 1. The manual blocks (software-enforced, independent of silicon)

Each row: what NVIDIA enforces, where, whether we verified it in **our** artifacts, and whether it
applies to the audit's cleanroom target — a **GTX 1650 Max-Q (TU117, Turing, arch `0x16`)** on
Ubuntu with nvidia-open.

| # | Block | Mechanism (lead: nvdriver REA) | Enforced in | Verified in our artifacts? | TU117 1650 Max-Q |
|---|---|---|---|---|---|
| B1 | **CUDA "Force-P2" memory downclock** | `libcuda` issues `NV0080_CTRL_CMD_PERF_CUDA_LIMIT_SET_CONTROL` (`0x0080_1909`) on context create; RM drops GDDR6/GDDR6X from factory P0 to P2 during CUDA compute (~−3% VRAM bw) | kernel RM control + GSP/PMU | **YES — disassembled** (§2.2): `deviceCtrlCmdKPerfCudaLimitSetControl_IMPL` ref-counts clients at `+0x1a0`, issues ctrl `0x802009` on 0→1; `deviceKPerfCudaLimitCliDisable` issues `0x802004` to release | **Applies** (GDDR6 variant; CUDA compute only) |
| B2 | **Resizable BAR1 gated off by default** | `nv-pci.c` skips `pci_resize_resource()` unless `NVreg_EnableResizableBar` set; BAR1 stuck at 256 MiB, starving P2P / CPU-direct VRAM | open-source kernel module | **YES — source-level** (§2.1): `nv-pci.c:204 if (NVreg_EnableResizableBar == 0) skip`; `nv-reg.h:780 __NV_ENABLE_RESIZABLE_BAR EnableResizableBar` | Mechanism present; **low practical value** (Turing laptop rarely supports ReBAR) |
| B3 | **Brand/SKU classification feeding feature caps** | `OBJGPU + 0x5419..0x5420` brand flags (`bIsGeForce/Quadro/Tesla/Titan/...`); `0x0080_0294` `GPU_GET_BRAND_CAPS` returns brand bits to userspace (feeds NVENC session capping) | kernel RM control | **PARTIAL — symbol-level**: `deviceCtrlCmdGpuGetBrandCaps*` present; `GeForce`×87 / `Quadro`×15 brand strings present in 620.85.02 | **Applies** (it is the gate for B4) |
| B4 | **NVENC concurrent-session cap on GeForce** | userspace `libnvidia-encode.so` caps concurrent encode sessions when brand caps return 0 (GeForce); vGPU capacity throttled separately | userspace NVENC lib + kernel brand caps | **PARTIAL**: `libnvidia-encode.so.620.85.02` is the NvEnc API wrapper (`NvEncOpenEncodeSessionEx`, `NvEncGetEncodeCaps`); the cap itself is brand-driven (B3), not a plain string | **Applies** — most user-visible block for a 1650 (streaming/recording) |
| B5 | **Perf-mode `0x90` disabled on GeForce** | `_nv050389rm` clears perf mode `0x90` when `bIsGeForce` | kernel RM | lead only (name is 580.x-specific; not re-located in 620.85.02 by that name) | **Applies** (per lead) |
| B6 | **GR workstation cap masking on GeForce** | `_nv033663rm/_nv033662rm/_nv031590rm` mask GR cap words (`0x5f0`, `0x5f4`, `0x1604`) on non-Quadro | kernel RM | lead only | **Applies** (per lead; OpenGL/GR feature ceiling) |
| B7 | **PCIe P2P & BAR1-P2P brand/chipset block** | `_nv058012rm` 50-entry table; Entries 0–2 zero P2P R+W on **Ampere+ GeForce/Titan** *before* the PCIe-switch allowlist; BAR1-P2P-disable bit `0x800` on Ampere+ consumer | kernel RM | **mechanism present**: `clInitChipsetGpuPeerAccessCaps_IMPL`, `clFindFHBAndGetChipsetInfoIndex_IMPL`, `chipsetInfo` data, `ForceP2P` registry string (×3) in 620.85.02 | **Does NOT apply** — block is Ampere+ (`arch ≥ 0x25`); TU117 is `0x16`, and consumer Turing has no P2P silicon anyway |
| B8 | **GSP-RM / open-module arch cutoffs** | `_nv031458rm`: bare-metal rejects `arch ≤ 0x15` (excl. Maxwell/Pascal/Volta); vGPU host rejects `arch ≤ 0x17` | kernel RM | lead only | **Does NOT cut us off** — TU117 `0x16 > 0x15`, so GSP-RM is supported (we run nvidia-open) |
| B9 | **GRID/vGPU licensing, hypervisor CPUID, per-CSP PCI allowlists, 20-min/24-h throttling** | `_nv036615rm` CPUID scan; `_nv054160rm`/`_nv031028rm` PCI ID allowlists; `_nv033873rm` unlicensed timers | kernel RM | **not found in 620.85.02 CPU-RM binary** (`GridLicenseEnforcement`/`Unlicensed*Timeout` strings = 0 hits) → likely moved into GSP firmware or dropped on this path | **Does NOT apply** (datacenter/vGPU) |
| B10 | **MIG / compute-mode / ECC brand gates** | `_nv057895rm/_nv057833rm/_nv057906rm` gate with `0x56` | kernel RM | lead only | **Does NOT apply** (datacenter; TU117 has no MIG silicon) |

**Reading:** of the ten blocks, only **B1 (CUDA Force-P2)**, **B3/B4 (brand → NVENC cap)**, and —
per the lead — **B5/B6 (perf-mode, GR caps)** are real for the 1650 Max-Q. The headline
multi-GPU/P2P/GRID/MIG restrictions (B7, B9, B10) are datacenter or Ampere+ and **do not touch a
Turing laptop GPU**. This matters: it is tempting to import the whole nvdriver catalog, but most of
it is irrelevant to our hardware. We say so plainly rather than overselling.

## 2. Verified evidence from our own artifacts

### 2.1 Resizable-BAR gate — source-level (595.112.07, the live driver's source)

`tooling/nvsrc/kernel-open/nvidia/nv-pci.c`:
```c
:204    if (NVreg_EnableResizableBar == 0)
:206        nv_printf(NV_DBG_INFO, "NVRM: resizable BAR disabled by regkey, skipping\n");
...
:255    r = pci_resize_resource(pci_dev, NV_GPU_BAR1, requested_size, 0);
```
and `nv-reg.h:768,780`:
```c
 * Option: EnableResizableBar
#define __NV_ENABLE_RESIZABLE_BAR EnableResizableBar
```
This is a literal, readable "manual block": BAR1 expansion is opt-in via a module regkey and is
**off by default**. No RE needed — it is open source. (nvdriver's parity doc claims their replacement
driver expands BAR1 by default; we note the claim, we do not adopt it.)

### 2.2 CUDA Force-P2 (B1) — disassembled in our 620.85.02 binary

`deviceCtrlCmdKPerfCudaLimitSetControl_IMPL` (`0x305e40`, 0xce B) — the handler for the control
`libcuda` sends on context creation:
```asm
305e44  mov 0x130(%rdi),%rax ; mov 0xe8(%rax),%rax   ; -> GPU obj
305e52  cmpb $0x0,0xa80(%rax) ; jne ret              ; gate A (+0xa80) -> no-op
305e5b  cmpb $0x0,0x59b(%rax) ; jne ret              ; gate B (+0x59b) -> no-op
305e64  mov 0x1a0(%rdi),%edx                         ; client ref-count
305e6f  cmpb $0x0,(%rsi)                             ; request enable?
305e74  add $0x1,%edx ; mov %edx,0x1a0(%rdi)         ; ++count
305e84  je  305ec8 (ret 0)                           ; if count was already >0, nothing to apply
305ea4  mov $0x802009,%ecx                           ; RM ctrl 0x802009 = APPLY limit
        ... call (GSP/PMU)                           ; P0 -> P2 memory downclock happens there
```
`deviceKPerfCudaLimitCliDisable` (`0x305da0`, 0x9d B) — the release path:
```asm
305da6  cmpb $0x0,0xa80(%rsi) ; jne ret              ; same gate A
305dbb  mov 0x1a0(%rdi),%eax ; test/je               ; if count==0 skip
305de6  mov $0x802004,%ecx                           ; RM ctrl 0x802004 = RELEASE limit
305df7  movl $0x0,0x1a0(%rbx)                        ; count = 0
```
**What this establishes (ours, not the lead's):** the CPU-RM side of the Force-P2 block is a
ref-counted "apply/release" of a perf limit via RM controls `0x802009` (apply) / `0x802004`
(release), gated by flags at `+0xa80`/`+0x59b`. The actual clock delta (P0→P2, e.g. 8500→8250 MHz)
is executed **downstream in GSP firmware / PMU**, which is a closed component — so the *values* are
a documented limit (§5), but the *control path* is ours and verified. nvdriver's `disable_cuda_p2=1`
is described as ignoring `0x0080_1909`; the corresponding release primitive here is `0x802004`.

### 2.3 Symbol-level presence in 620.85.02 (mechanisms exist, re-located by name)

- Brand caps: `deviceCtrlCmdGpuGetBrandCaps__EXPORT` / `_VF`; strings `GeForce`×87, `Quadro`×15.
- P2P chipset caps: `clInitChipsetGpuPeerAccessCaps_IMPL`, `clFindFHBAndGetChipsetInfoIndex_IMPL`,
  `chipsetInfo` (data), `CliGetSystemP2pCapsV2_IMPL`; registry string `ForceP2P`×3.
- PCIe relaxed ordering: `kbifPcieConfigEnableRelaxedOrdering_*` / `...DisableRelaxedOrdering_*`
  (per-arch GB100/GH100/GM107/…); regkey string `EnablePCIERelaxedOrderingMode`×1.
- Laptop power / NVPCF: `cliresCtrlCmdSystemNVPCFGetPowerModeInfo_IMPL`; GPU boost: `gpuboostmgr*`.
- GSP firmware archives: `kgspBinArchiveBooterLoadUcode_AD102_*` (boot data present).

## 3. Performance improvements / levers (and their honesty rating)

Split into (a) levers that remove a block, and (b) community tweaks. Each is rated for the 1650.

**(a) Block-removal levers**
- **CUDA Force-P2 (B1):** keeping factory P0 during CUDA compute recovers the ~3% VRAM-bandwidth
  the P2 drop costs (nvdriver measured +3.0–3.1% on an RTX 4060 GDDR6). On the 1650 Max-Q this only
  matters for CUDA/compute workloads, not games. Lever primitive in our binary: `0x802004` release.
- **NVENC session cap (B4):** raising concurrent-session count matters only for multi-stream encode
  (e.g. many simultaneous recordings). A single OBS/stream use is unaffected.
- **Resizable BAR (B2):** large BAR1 helps CPU-direct VRAM mapping / P2P — but a Turing laptop
  GPU generally lacks ReBAR support, so expect no gain here.

**(b) Community tweaks — honest rating for a TU117 laptop on Linux**
- **Power/ persistence (real, supported):** `nvidia-smi -pm 1` (persistence mode — keeps the driver
  and GSP-RM resident, avoids re-init latency between processes) and "Prefer maximum performance"
  power mode. These are NVIDIA-supported and the highest-value, lowest-risk levers.
- **Clock locking (real, supported):** `nvidia-smi -lgc <min>,<max>` pins GPU clocks, removing
  downclock latency at the cost of idle power/heat. Supported via NVML; measure before/after.
- **Windows-only registry keys (NOT applicable):** `PowerMizerEnable`, `PerfLevelSrc`,
  `DisableDynamicPstate`, `RmGpsPsEnablePerCpuCoreDpc`, etc. are community-derived **Windows**
  registry experiments; they have no Linux equivalent and several are explicitly unsupported. We do
  **not** carry them into the Linux cleanroom target. (Recorded so no future doc re-imports them.)
- **GSP firmware toggle (Windows `EnableGpuFirmware`):** the 1650 already runs GSP-RM on nvidia-open;
  this is a non-lever for us.

## 4. What this changes for the audit

- **Coverage:** adds a verified map of NVIDIA's artificial blocks, with the TU117-irrelevant ones
  explicitly excluded (B7/B9/B10). Prevents the audit from chasing datacenter/Ampere+ restrictions
  that cannot affect the cleanroom target.
- **Cleanroom:** the one disassembled mechanism (B1) was re-derived in our 620.85.02 binary by
  readable name; the lead's 580.x addresses were not used. ReBAR is open-source proof. The rest are
  marked "lead only" rather than dressed up as verified.
- **Live-system relevance:** the actionable levers for the user's GTX 1650 Max-Q are persistence
  mode + clock locking (+ optionally the CUDA-limit release for compute work). Everything else in the
  nvdriver catalog is either already active (GSP-RM) or hardware-inapplicable.

## 5. Limits (honest)

- **Version scope:** lead REA is 580.178.04; our verified artifacts are 620.85.02 (RM) and 595.112.07
  (open-module source). Mechanism names/offsets shift between versions; we verified by name/behavior,
  not by trusting foreign addresses. Per-version deltas are not claimed beyond what we disassembled.
- **GSP firmware interiors are closed:** the actual clock/voltage values behind `0x802009`/`0x802004`
  (and the P0→P2 delta) execute in GSP-RM/PMU firmware, which is a proven-limit interior (docs 73,
  and the GSP-RM naming limits). We verified the CPU-RM control path, not the firmware math.
- **Userspace enforcement (B4):** the NVENC session cap lives in `libnvidia-encode.so` driven by
  brand caps; we confirmed the API surface and the brand-caps gate, but did not extract the exact
  session-count constant from the lib.
- **"Lead only" rows (B5, B6, B8, B10):** mechanism attributed to the nvdriver REA; not independently
  re-located in our 620.85.02 binary in this pass. Flagged, not verified.
- **Cleanroom:** nvdriver is a *replacement* driver (out of scope to adopt); its RE findings are used
  strictly as a research lead. No third-party disassembly is treated as spec.

Doc 06 §6: 33 ✅ / 0 ⚠️.