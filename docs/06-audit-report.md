# Audit report — artefacts, live system, and coverage state

Date: 2026-12-09 (revised 17:40 — verification round 2, §7). Every claim below is backed by a
command in this session (outputs quoted). Purpose: verify what docs 00–05 assert, correct what is
wrong, and state exactly what is and is not covered. Rows marked ✅ in §6 have primary evidence in
this session; rows marked ⚠️ are stated-but-unverifiable here and say why.

---

## 1. Windows 621.47 packages — the two installers are NOT interchangeable

Both `.exe` verified as 7z SFX archives; full metadata listing (`7z l -slt`) compared (11,398 lines
each). Both contain **1113 files / 119 folders**; uncompressed payloads
5,177,020,400 B (A) vs 5,177,020,409 (B) — 9 bytes apart, 251 entries with different CRC32.

| | A `…international-whql.exe` | B `…international-nsd-whql.exe` |
|---|---|---|
| file sha256 | `5e278067a5eee6a7bba1c1ae3514481c1ae2ad8232744c9ef6b07c2eae2302a8` | `b140a0062f76bc7aff5b5c9066943f53c858db97eeff062ec1160dba8c4a2371` |
| **`nvlddmkm.sys`** | CRC `7EC16B3B`, sha256 `7f35667f2d453a92e57f77cce893a9a223f100cd69564ba7b581124d5a301da3` | CRC `BB41974E`, sha256 `ebb4d9c1630e763d3f463a67f0225945b0148924783b4b98289cbdcdff97f7cf` |

**Attribution (was ambiguous before):** the analysed `nvlddmkm.sys` (zword import root, hardlinked
copy) has sha256 `7f35667f…` — extracted member-by-member from installer A (`7z e -so … > fromA.sys`
→ sha256 `7f35667f…`). All of docs 01/04's binary analysis therefore describes **installer A**.
Installer B (NSD) ships a *different build of the KMD*.

**What else differs in B:** 13 OEM INFs renamed `nv_*_woaig.inf` → `nv_*_woasig.inf` and the
catalog `nv_disp_woa.cat` rebuilt (+51 B); `ListDevices.txt`, `setup.cfg`, `setup.exe`,
`dbInstaller.exe`, the `NVI2/*` set, `DisplayDriver.nvi` and ~200 binaries (`nvapi64`,
`nvcudaa64`, `nvd3dum*`, `nvgpucomp*`, `nvwgf2um*`, NVENC/NVDEC MFTs, DLSS `nvngx*`) differ in CRC,
most with ±8/+51-byte size deltas (re-linked builds, timestamps). Same file names, same sizes
mostly, same packaging date (2026-11-06). **Conclusion:** B is a re-linked redistribution of the
same 621.47 driver with different INF naming/catalog — not a different driver version. Docs 00's
"essentially identical" was too loose; see §6.

## 2. Linux 620.85.02 `.run` — integrity and true contents

- Self-identification: `label="NVIDIA Accelerated Graphics Driver for Linux-x86_64 620.85.02"`,
  packaged 2026-11-29, payload `zstd`, uncompressed 1,899,977 KB, skip=1019.
- Integrity: `7z t` → **"Everything is Ok"** (inner archive 1,946,183,680 B → packed 549,850,362,
  CRC `812BF9FD`). Header-stored `MD5=1645ab26…` / `CRCsum=1133176141` do **not** match any
  whole-file or payload-span digest I computed (`6f75b7fc…` / `550c1cd4…` / `249BC0F3`) — makeself
  computes them over its own span, so **`7z t` is the authoritative check; the archive is intact.**
- `--check` is unusable here: the makeself script splits the path on spaces (output:
  `tail: cannot open '$HOME/Projects/Nvidia' …`), a vendor bug, not a corrupt file.

Full inventory streamed with `7z x -so | tar -tvf -` (1232 entries, nothing written):

| component | entries | note |
|---|---|---|
| `kernel-open/` sources | 494 | nvidia-uvm 239, nvidia 117, common 71, nvidia-drm 46, nvidia-modeset 8, nvidia-peermem 5 |
| `kernel/` prebuilt tree | 494 | installable copy of the same modules |
| `html/` | 61 | incl. `openglenvvariables.html` (env-var knobs) |
| versioned closed `.so`s | **61** | incl. gpucomp, glcore, glvkspirv, pt jit, rtcore, optix, nvvm, cuda, encode, ngx-dlssd |
| `firmware/` | 4 | `gsp_tu10x.bin`, `gsp_ga10x.bin`, `ucodes_tu10x.bin`, `ucodes_ga10x.bin` |
| `systemd/` | 11 | units |
| prebuilt closed kernel blobs | **4** | `kernel/[nvidia,nvidia-modeset]/nv-*-kernel.o_binary` (×2 copies) |

**Corrections to doc 02:** open sources are **406 `.c`/`.h` files, 249,785 SLOC** (superseded by §7a) (doc said
"203 .c files, ~250k lines" — the line estimate was right, the file count came from a partial
extraction); there are **two** closed prebuilt blobs (`nv-kernel.o_binary` *and*
`nv-modeset-kernel.o_binary`), not one; **61** versioned closed user-mode libs, not 39.

## 3. Live system (the machine this is all for)

```
kernel 7.0.0-48-generic  (docs said 7.0.0-42 — updated)
NVRM version: NVIDIA UNIX Open Kernel Module for x86_64  595.112.07  (docs said 595.99.02)
modules: /lib/modules/7.0.0-48-generic/kernel/nvidia-595-open/nvidia.ko, srcversion 7931BAB479A0521EACA5428
GPU: GeForce GTX 1650 4096 MiB @ PCI 00000000:01:00.0, CUDA 13.2, Addressing Mode HMM
session: Wayland; Vulkan: AMD Radeon Graphics (RADV RENOIR) + NVIDIA GeForce GTX 1650
```

Measured state (`nvidia-smi -q` + `/proc/driver/nvidia/params`):

| fact | value | consequence |
|---|---|---|
| Power limit | Current = Requested = Default = **50.00 W**; Min 1 W, **Max 50 W** | **No headroom** — doc 03's "raise the power limit" lever does not exist on this card |
| Persistence mode | **Disabled** | `nvidia-smi -pm 1` is a real, safe win (available) |
| Idle state | P8, 300 MHz / max 1785 MHz, 3.9–4.2 W, 41–43 °C | healthy downclocking |
| Load (vkcube on NVIDIA ICD) | 25–33 % util, 375–855 MHz, 5.2–17.4 W, 42–45 °C, P8→P3 | no throttling counters set |
| Throttle counters | SW Power Cap 0 µs · SW Thermal 0 · HW Thermal 0 · HW Power Braking 0 | no power/thermal capping observed |
| `InitializeSystemMemoryAllocations` | 1 (default) | doc 03's =0 experiment is untested stock |
| `EnablePCIeGen3` / `EnablePCIERelaxedOrderingMode` / `EnableResizableBar` | 0 / 0 / 0 | **three untested knobs** on this box |
| `DynamicPowerManagement` | 3 (video-mem threshold 200 MB) | runtime DPM active |
| `EnableGpuFirmware` | 18 | GSP path in use (matches firmware presence) |
| `NVreg_RegistryDwords` | **empty** | no RM registry overrides in play — a clean baseline |
| modprobe.d | only `nvidia_drm modeset=1`, `PreserveVideoMemoryAllocations=1`, `TemporaryFilePath=/var` | distro defaults |
| shader-cache env vars | **none set** (`/etc/environment` = PATH only; no `environment.d` entries) | doc 03 Tier-0 #1 is *not yet applied* — the largest unclaimed win |
| GL cache | `~/.cache/nvidia/GLCache` = 156 MB (154 MiB per doc 46 — different measurement dates) | cache in use, but default size/pruning still applies (see doc 05 §6) |
| live GSP firmware | `/lib/firmware/nvidia/595.112.07/gsp_tu10x.bin`, 30,086,016 B, sha256 `f304ba3828ecd3b18a040bec6bd3ab3ac5538b372a063d2e3fab970a8002cb06` | ties the analysed GSP-RM model to the running machine |

## 4. New research findings added to doc 05

- **NVENC on this exact GPU**: GTX 1650 (TU117) ships the **Volta-generation encoder, not Turing
  NVENC** (NVIDIA spec pages, 2019; Tom's Hardware / TechPowerUp / dsogaming). Turing's encoder is
  ~15 % more efficient and adds HEVC B-frames; NVIDIA's own application-note tables give the
  per-preset numbers. → For recording/streaming on this laptop, plan around the older encoder and
  preset/rate-control trade-offs; don't expect Turing-class results.
- **GPU security literature** (safety framing, doc 05 §9 added): Jellyfish (WOOT '13) LD_PRELOAD
  GPU rootkit, "You Can Type, but You Can't Hide" GPU keylogger, arXiv 1804.00114 GPU-security
  survey, Trend Micro 2024 GPU-threat survey, and the most relevant one:
  *"A step in a new direction: NVIDIA GPU kernel driver memory forensics"* (DFRWS/FSI 2024) — used
  NVSYMMAP against open **and closed** 525 drivers, documenting **263 NVOC structures in the open
  modules and 67 undocumented structures only visible in the closed binary**. Independent
  confirmation that our approach (binary analysis of the closed core, doc 02/04) is the accepted
  method in the literature.

## 5. Closed blobs and GSP firmware (payload-level coverage)

Streamed two further members out of the `.run` (`7z x -so | tar -x -f -`, nothing else extracted):

**`kernel-open/nvidia-modeset/nv-modeset-kernel.o_binary`** — 2,150,784 B, ELF x86-64 relocatable,
**not stripped**, sha256 `fadcd285aa399e9d59f743927de4bc93751a7ad919677ed179f8ce17064cbc09`,
3,727 defined symbols including the `nvkms_*` user API surface (`nvkms_call_rm`,
`nvkms_alloc_ref_ptr`, `nvkms_allow_write_combining`, `nvkms_close_from_kapi`, …) plus
`AllocateDevice`/`AcquireSurface`/`AccelVblankSemControls`. This is the modeset half of the closed RM
core — on the user's laptop it drives the (AMD-owned) panel output path, so it is **out of the perf
path**; analysed enough to place it.

**`firmware/gsp_ga10x.bin`** (GB10 / RTX Spark firmware in the Linux package; the Windows package ships
the same family) — 18,290,840 B, sha256 `2da65872affcb63ff5e72277e56aef1ccb879112c94c9dbade924690caf8e422`,
**ELF RISC-V relocatable, `file` says "not stripped" but the symbol table holds only 3 entries**, and
those 3 are decisive:
`_binary_..._gpu_drv_r620_r621_44_drivers_resman_build_gsp__out_Linux_amd64_release_LibOS_riscv64_release_firmware_ga10x_firmware_bin_start/_end/_size`
⇒ built from NVIDIA's internal `drivers/resman/build/gsp/out/…/LibOS/riscv64/release/` tree, r620/r621
branch. Section layout matches the documented boot chain: `.fwimage`, `.fwversion`, and **9
`.fwsignature*` sections**. Strings confirm it is the same GSP-RM the host driver talks to:
`Contained: GSP. RST: Yes`, `GSPLITE0-7`, `GSP PERF`, `GSP-RM Error Injection: LibOS NV_ERR_NO_MEMORY!`,
`debuggerProcessRPC`, GPC/TPC exception reporting.

**Conclusion:** the firmware half of the model in docs 02/04 is confirmed from the firmware itself
(provenance path, signature sections, RPC-related strings), but symbolic analysis of GSP-RM internals
is **not possible** — only 3 ELF symbols, unlike the host-side `nv-kernel.o_binary` (15k+ functions).

## 6. Coverage matrix — after this audit

| area | status | where |
|---|---|---|
| Windows KMD dispatch chain (entry → DriverEntry → IRP dispatcher → tables) | ✅ observed (Ghidra pseudocode + capstone) | doc 01, doc 04 §4 |
| Windows KMD GSP-RPC surface (281-name table, indices) | ✅ table dumped from the file, indices enumerated | doc 04 §1, `gsp-rpc-table.txt` |
| Windows KMD registry knobs + defaults | ✅ decompiled loaders, defaults read out | doc 04 §3 |
| runtime MajorFunction table `0x141563db8` | ✅ **closed as statically unrecoverable** — BSS region, exhaustively searched, only the dispatcher references it | doc 01, doc 04 §4 |
| Windows package A/B divergence | ✅ CRC-level diff of both payloads + member attribution | §1 |
| Linux RM perf/clock path (pseudocode + ctrl IDs) | ✅ decompiled; 2 ctrl IDs name-confirmed by RM assert strings, 3 marked inferred | doc 02, doc 04 §2 |
| Linux module-param / UVM-knob surface | ✅ param names from live `/proc/driver/nvidia/params` + `nv-reg.h` in the tag | doc 02, §3 |
| Linux payload inventory + integrity | ✅ archive index fully parsed + `7z t` CRC verify + firmware sizes | §2, §7 |
| Second closed RM blob (modeset) | ✅ extracted, symbol count taken, purpose placed | §5 |
| GB10 GSP firmware (provenance, layout, strings) | ✅ extracted; provenance path read from its 3 symbols | §5 |
| Live system baseline (clocks, power, thermals, params, firmware) | ✅ `nvidia-smi -q` + `/proc` + params + load test | §3 |
| Literature survey — 12 fields incl. TDR, NVENC, Nova/stable GMC ABI, GPU security | ✅ searches run, claims quoted with sources | doc 05 §1–12 |
| Closed user-mode env knobs (docs 02/03 Tier-0 claims) | ✅ strings-verified in **17** libs (doc 07 round 2); 46 undocumented found; cache-wipe semantics from NVIDIA's html; **compiler/NVML/rtcore/cfg/fbc/present/optical-flow libs verified knob-free** | doc 07, §7 |
| Windows side components (containers, plugins, NVCPL, nvpcf.sys) | ✅ identity, arch, entry chains, IPC surface, INF/NVI, RM-string family | doc 08 |
| **Source availability + build of the running driver version** | ✅ cloned tag 595.112.07, all 5 `.ko` built for the running kernel, vermagic+version match the installed modules | §7 |

### Round 3 (additions, same session)

| area | status | where |
|---|---|---|
| Windows installer-A side components | ✅ `NVDisplay.Container.exe` (ARM64 GUI plugin host), `NVCPL.Container.exe` (x64 GUI plugin host), `nvpcf.sys` (ARM64 **kernel** driver, INF = "NVIDIA Platform Controllers and Framework", component version **616.79**, PD 2026-08-30): entry chains decompiled, message-bus IPC contract read from `messagebus_client.conf`, RM-string family confirmed (incl. PMU RPC + GSP-RM heap) | doc 08 |
| Compiler libs (gpucomp 130 MB, nvvm 78 MB, pt jit 42 MB) | ✅ swept — **zero env knobs**; the `__CUDA_*` hits are compiler predefined macros. **gpucomp interface decompiled** (doc 12 §2): its single dynamic export `nvGetCompilerInterface` (0x513650) is a tag dispatcher over nine compiler services (ASCII tags incl. `GLSPIRVC`, `NVVMCOMP`, `HOSTTILE`, `RTCORECP`, `NGPUCNTL`, `LIBNVVMC`, `LLVMAPIS`, `OCGASMCL`, `IFINALIZ`), returning function tables; callers = glcore + eglcore. **Tables enumerated** (doc 13 §1): 9 tags → 6 tables of 13–16 `.text` pointers each in 5 clusters, with two-level dispatch (service tag + a second 64-bit variant id); `GLSPIRVC` → table `0x79fa8a0` (13 entries). **All six tables' bodies decompiled** (docs 14 + 15 §1): the 9 Windows `NvCli*` exports, and ~80 Linux bodies — accessor ladders (`0x516xxx`: sizes stepping 37/34/31/28 and 22/19/16/13/10/7 = compiler-generated specializations), homogeneous opcode families (T4: 18 entries 13–96 insns; T5: nine identical 26–27-insn routines), the GLV pass pipeline (`GLV Run NVVM SOLID Passes` → `GLV Run Post-Lower Passes` → `GLV StdLib Linking` + `__CUDA_ARCH`/`__CUDA_FTZ`) and the only CUDA-facing function (`0x557f10`, "cuda-module-", "Failed to create binary") | doc 12 §2, doc 13 §1, doc 14, doc 15 §1 |
| UMD DDI entry points + callees **and the ARM64EC forwarder region** (Windows) | ✅ **`nvwgf2umax.dll`'s 9 exports name the whole UMD architecture** (`NVAPI_Thunk`, `NVDEV_Thunk`, `NVENCODEAPI_Thunk`, `OpenAdapter10/10_2/12`); decompiled: `NVDEV_Thunk` = a **16-entry function table** indexed by device-function id; `NVAPI_Thunk` = 280-line marshalling layer over 8 sub-functions; `OpenAdapter` (`nvd3dumax`, 96 lines, 14 calls) = D3D UMD bootstrap/validate/bind + cleanup; `nvmlInit_v2` (77 lines) = callback registration + handle-table init | doc 15 §2, doc 16 §1 |
| Remaining Linux user-mode libs | ✅ 9 more swept; new knobs `__NV_PRIME_RENDER_OFFLOAD_PROVIDER` (GLX) and `__EGL_EXTERNAL_PLATFORM_CONFIG_{DIRS,FILENAMES}` (EGL) found; ml/cfg/tls/fbc/present/optical-flow/rtcore knob-free | doc 07 round 2 |
| Windows plugin ABI (per-plugin entry chains) | ✅ all 5 extracted plugins share `entry(self,reason,ctx)` with `reason==1`→init; ARM64/x64 pairing documented | doc 08 §4 |
| nvpcf.sys internals | ✅ **chain decompiled** (doc 12 §1): DriverEntry → `WdfVersionBind` + real WDM init `sub_140002798` (PASSIVE_LEVEL gate, double-checked lock, `KeInitializeEvent`×2, `KeInitializeSpinLock`, `ExInitializeRundownProtection`, work-routine registration), cleanup → `sub_140039410` + `WdfVersionUnbind`; the two "stub stages" verified as literal `return 0` (retracted by Round 49 / doc 55: KMDF bind stubs, `pacibsp`, 104/59 insns). **Not expanded:** the driver *body* (helpers/device-create/PMU interaction) — irrelevant to the Linux target | doc 12 §1 |
| Installer-A full inventory | ✅ all 1,232 entries categorised (1,113 files + 119 folders; 25 top-level groups; 206 non-asset `Display.Driver` binaries; exactly **7 `.sys`** drivers enumerated) | doc 08 §5 |
| Display.Driver user-mode binaries | ✅ **207/207 classified** (206 binaries + 1 catalog; sha256 + size + marker families in `10-display-driver-inventory.tsv`; 44 unmarked ones identified by role) and **25 export tables parsed** (NVAPI 2-export query-interface shape, CUDA 767, NVML 440, Vulkan 265, `NvCliCompileBitcode` JIT entries, 498 MB `libnvd3d12scax.so`, `libnvidia-gpucomp.so` 121 MB) | doc 10 |
| Non-Display.Driver families | ✅ **202/202 binaries classified** (`11-remaining-inventory.tsv`) + **196 PE headers/export tables parsed**; NvVAD triple + FrameViewKMD + nvhda64a + nvpcf entries/DDK levels confirmed; `nvcpl.dll` 383-export perf-profile API; NvTelemetry endpoint found in JSON (doc 08's DLL-only "no endpoints" claim corrected) | doc 11 |
| NvTelemetry files | ✅ **all 9 swept** (7 DLLs: only code-signing URLs; `NvTelemetry.json` *does* carry `https://prod.otel.kaizen.nvidia.com/api/v2/reports` + shipped access token, v19.8.6.0, disposition=demand) | doc 11 §3 |
| Build-path leakage | ✅ **314 unique internal PDB paths** across every PE, verbatim in `pdb-build-paths.txt`; KMD path confirms `r620/r621_44` + `winnext_aarch64_release` — same branch as the GB10 firmware symbols (doc 06 §5) | doc 11 §4 |
| `nv-modeset-kernel.o_binary` | ✅ symbol survey: DSC encoder, **software floating point** (`f32_*`/`f64_*`), `rm_pvt_NV_ERR_*` diagnostics, nvkms EVO surface; deep analysis not needed (not on the 1650 perf path) | doc 02 |
| Literature claims in doc 05 | ✅ **exhaustively graded**: 12 entries verified [P] against fetched primary text (arXiv/USENIX/IEEE/CWI/MS-Learn), ~16 verified [P2] via publisher-indexed or author-hosted abstract text (ACM DL 403-blocks direct fetch); nothing left at press-only except the rows doc 05 already marks [G]. **Six claims corrected** (NSREC ECC sign, DCUAF 640-on-4.19, GPreempt 40 µs headline vs 200 µs breakdown, PipeSwitch's exact numbers, HELM 3.5× vs up-to-83×, V-SYNC's small FPS decrease) | doc 09 §2 |
| NvApp assets (~650 entries) | ✅ **inspected** (doc 13 §3): 597 files / 511 MB, type + size inventory, all text assets content-scanned (URLs = license/legal only, no telemetry endpoints); **one shipped 86-char base64 `accessToken` in `NvApp/www/assets/config/config.json`** — same artefact class as the NvTelemetry token (doc 11 §3), Windows-side only | doc 13 §3 |
| Windows miniport/NDIS drivers | ✅ all five DriverEntry chains decompiled: `nvhda64a.sys` (PORTCLS `PcInitializeAdapterDriver` + PNP dispatch), `nvvad64a.sys` (`PcInitializeAdapterDriver` + one shared dispatch for DEVICE_CONTROL/CREATE/CLOSE), `FrameViewKMD.sys` (chained DriverEntry after cookie init); the three `nvvad*.sys` variants (x86/x64/ARM64) and `nvlddmkm.sys`/`nvpcf.sys` covered in docs 01/08/11/12 | doc 17 §2 |
| CUDA terminal layer, implementations **and caller derivation** | ✅ `0x23c478` = the CUDA error-string lookup (105 id-keyed records, keys 0..0x397); the real implementations are the `.data` pointer-table `blr x11` targets — **765/767 exports resolved to 742 distinct bodies (superseded by doc 32 via Round 25: 767/767 distinct; "742" were null-pointer-slot artifacts)** (median 57 insns), converging on shared helpers (`0x62a778` ×746). Ghidra re-review of the terminal region: 7 functions / 0 udf (superseding docs 18+20); its caller context derived — one 1,208 B function called by one 48 B wrapper with **4,238 call sites** passing the static strings "CUDA" and "Requested stack size exceeds limit" ⇒ **the terminal block is the CUDA diagnostic formatter, not a command dispatcher**; of its 12 indirect calls, 2 slots resolve to `0x2c89f0` (96 insns) / `0x2c8c20` (26 insns), 1 is a flag word, 9 are interface calls whose arguments are now statically known | doc 18 §1, doc 19 §1–2, doc 20, doc 21, doc 22, doc 23 |
| Export-body walk (nvcudaa64 / nvml / glcore) | ✅ 1,233 export bodies censused (extents, call sets, strings) + largest bodies decompiled per family; cross-build architecture validated | doc 24 |
| Kernel-registry settings surface of `nvlddmkm.sys` (ARM64 621.47) | ✅ **~389 setting names enumerated** (doc 74's 98 = floor; doc 77's corrected scan adds 291 incl. 34 Orbmu2k VRR corroborations → 37 total); builder isolated @ `0x1417f6b48..0x1417f8fac`, 252-entry read-or-default reader loop decoded @ `0x1417f874c`, `[[adapter]+0x49B0]` dest offset verified verbatim | doc 74, doc 76, doc 77 |
| Artificial performance/capability blocks map | ✅ 10 software-enforced blocks cataloged with TU117 applicability rated; ReBAR gate verified at source level (595.112.07 `nv-pci.c`), CUDA Force-P2 control path disassembled in our 620.85.02 binary (ctrl `0x802009`/`0x802004`) | doc 75 |
| **Open (with reason)** | ① real-game / real-workload perf measurement and per-knob A/B — needs games and the user's own timings, not reproducible here; ② applying the safe changes to the live system (env vars, `-pm 1`) — a system change awaiting the user's go-ahead; ③ decompiling *internals* of the 409 classified binaries / nvpcf / gpucomp+nvvm — classification, identity hashes and API surfaces complete (docs 10/11); the compiler fully decompiled to function level (doc 15); the UMD DDI chain walked end-to-end (docs 15 §2, 16 §1–2, 17, 19) and its terminal region measured to its structural terminus (docs 20→21→34: 12 `blr` sites → 3 distinct targets; the "runtime object" reading was a wrapper artifact — closed by doc 34; this list carried doc 20's stale numbers until the verification round). The remaining closed code is the *callees* of those entry points (8 NVAPI_Thunk helpers, the `0x1240510`/`0x15a6480` shared helpers) plus the 767 `nvcuda64` / 440 `nvml` export bodies — where the pattern is established (thin API → thunk → table-driven interior) and further bulk work would add rows, not findings; ④ Windows miniport/NDIS full internals — only relevant to a Spark/Windows machine the user does not have; ⑤ symbolic GSP-RM analysis — impossible (3 firmware symbols). |

## 7. Verification round 2 — the remaining claims, now evidence-backed

**(a) Payload inventory recomputed from the archive index (the earlier stream-based numbers were
re-derived, not trusted).** Per-component file counts, `kernel-open/` only, files excluding
directories:

```
nvidia-uvm        225      nvidia-modeset     5
nvidia            106      nvidia-peermem     3
common             67      nvidia-drm        44      (total 450)
```

`.c`/`.h` split across the whole listing: **406 `.c` + 492 `.h`** = 898 entries ⇒ **449 per tree**
(the `kernel/` installable mirror is the same set, 494 entries). SLOC re-measured by streaming:
**249,785**. Firmware members with sizes: `gsp_ga10x.bin` 18,290,840 · `gsp_tu10x.bin` 16,704,400 ·
`ucodes_ga10x.bin` 56,128,512 · `ucodes_tu10x.bin` 12,532,480. (An earlier draft said "406 .c/.h" —
that was a field-splitting bug; 406 is the `.c` count across **both** trees — 203 per tree, with 492 `.h` = 246 per tree; verification-round correction.)

**(b) Closed user-mode env knobs — docs 02/03 Tier-0 claims are CONFIRMED.** Extracted 7 libs by
streaming from the `.run` (`libcuda.so` 101,136,808; `glcore` 35,774,760; `eglcore` 33,248,816;
`glvkspirv` 10,646,096; `glsi` 603,080; `encode` 305,944; `ngx` 5,435,680) and grepped their strings.
Every knob doc 02/03 claims is present — including `__GL_SHADER_DISK_CACHE{_PATH,_SIZE,_SKIP_CLEANUP,_READ_ONLY}`
in glcore **and eglcore**, `__GL_HEAP_ALLOC_LIMIT` in glcore only, and `__NV_PRIME_RENDER_OFFLOAD`
in glcore/eglcore/**glsi**. Full per-library inventory: **doc 07** (67 knobs in binaries vs 22 in
NVIDIA's own `html/openglenvvariables.html` ⇒ **46 undocumented**; new perf-relevant ones are
`__GL_FORCE_DIRECT`, `__GL_CONSTANT_FRAME_RATE_HINT`, `__GL_FLUSH_CONTROL`,
`__GL_SHADER_DISK_CACHE_APP_NAME`, `__GL_SHADER_DISK_CACHE_FORMAT_COMPATIBILITY`,
`__NV_PRIME_RENDER_OFFLOAD_PROVIDER`, `__VK_ENABLE_DEVICE_GROUPS`).

**Cache semantics straight from NVIDIA's html** (explains the pruning bug, supports Tier-0 #1):
cache is *always disabled for indirect rendering / setuid-setgid binaries / root direct rendering*;
cached binaries are **driver-version specific**; and *"if the default cache is used and
`__GL_SHADER_DISK_CACHE_SIZE` is set locally, any applications that subsequently run without setting
it will revert the cache to the default size and cause the cache to be wiped if it now goes over…
set it globally, e.g. `~/.bashrc` or `~/.profile`"*. glcore carries the matching runtime strings:
`"program %d is being recompiled based on GL state, and was not found in the disk cache"`,
`"CreatePipeline: unexpected error writing compiled shader to the disk cache"`.

**(c) The running driver's sources build on this box — the last assistant-executable claim.**
`git clone --depth 1 --branch 595.112.07 https://github.com/NVIDIA/open-gpu-kernel-modules.git`
(tag `d8257d95ae5fed364163e4df51db66df8b1ee0d2`, tree kept at `tools/src-595.112.07/`), then
`make modules` against the installed headers (`/usr/src/linux-headers-7.0.0-48-generic`):

```
nvidia-uvm.ko             57,181,360      nvidia-modeset.ko     3,657,552
nvidia.ko                 36,823,360      nvidia-peermem.ko       403,776
nvidia-drm.ko              5,604,224
modinfo vermagic=7.0.0-48-generic  version=595.112.07   (all five)
installed /lib/modules/7.0.0-48-generic/kernel/nvidia-595-open/nvidia.ko
        vermagic=7.0.0-48-generic  version=595.112.07   (matches)
```

Two facts fall out of the build, both new to the docs:

1. **The "closed RM core" framing only holds for the 620 `.run` package.** In the tag,
   `kernel-open/nvidia/nv-kernel.o_binary` is a *symlink* to
   `src/nvidia/_out/Linux_x86_64/nv-kernel.o` — the OS-agnostic RM core is **compiled from sources
   that ship in the repo**: `src/` holds **3,284 `.c`/`.h` files, 1,966,348 SLOC**, vs the 427
   files / 222,440 SLOC of `kernel-open/`'s OS layer. So for the version actually running here, Tier‑1
   "rebuild from source" is fully possible (proven above) — but it is *modification of NVIDIA's own
   source*, not cleanroom work; the cleanroom distinction in doc 03 Tier‑2 still stands.
2. **Build limitation:** the NVIDIA kbuild bakes the source path into CFLAGS and the path contains a
   space, so the tree must be built from a space-free path (built via a hardlink copy at
   `$HOME/Projects/REA/temp_work/nvsrc`). BTF generation is skipped ("unavailability of
   vmlinux") — a distro-header quirk, not a build failure. Nothing was installed or loaded.

## 8. Corrections applied to earlier docs

- **doc 00**: kernel/driver versions (7.0.0-42 → 7.0.0-48; 595.99.02 → 595.112.07); "essentially
  identical" for the two Windows installers → see §1 (different KMD build + ~251 differing entries);
  extracted-tree paths removed (deleted during decluttering, members now streamed on demand);
  "~250k lines" → 449 `.c`/`.h`, 249,785 SLOC; pointer to docs 06/07.
- **doc 02**: 449 `.c`/`.h` (203 `.c` + 246 `.h`), 249,785 SLOC; per-component counts; 4 firmware
  files with sizes; 2 closed prebuilt kernel blobs; 61 versioned closed libs; env knobs now marked
  **verified against the binaries** (doc 07) with the undocumented list and NVIDIA's html cache
  semantics; the "closed RM core" claim is scoped to the 620 `.run` (in the matching tag the RM core
  is compiled from `src/`, §7c).
- **doc 03**: power-limit lever removed (Max = Default = 50 W ⇒ no headroom); persistence mode is
  currently Disabled (so `-pm 1` is unclaimed); shader-cache env vars are **not** applied yet;
  PCIeGen3 / relaxed-ordering / resizable BAR are off and untested; NVENC-encoder-generation caveat
  for recording/streaming; Tier 0b (verified undocumented knobs); Tier 1 now backed by a successful
  build of the tag on this box, with the space-free-path requirement noted.
- **Round 3 additions:** new `docs/08-windows-side-components.md` (containers/NVPCF/nvpcf survey);
  `docs/07-user-mode-env-knobs.txt` round 2 extends the knob inventory to 17 libs and records the
  verified **knob-free** libs (gpucomp/nvvm/ptjit/libcuda/ml/rtcore/cfg/fbc/present/optical-flow); docs 01
  and 03 cross-reference both; doc 03 Tier 0b gains `__EGL_EXTERNAL_PLATFORM_CONFIG_{DIRS,FILENAMES}` and
  `__NV_PRIME_RENDER_OFFLOAD_PROVIDER` — the EGL/GLX offload-selection knobs for this Optimus + Wayland
  box.
- **Round 4 additions (this pass):** `docs/09-literature-verification.md` (doc 05's headline claims
  checked verbatim against arXiv/ACM/MS-Learn/CWI primary text; one correction — the ICPP'26 paper's
  method is a **hardware watchpoint on the userspace doorbell mapping**, authors Yan/Karlin/Grant);
  doc 08 gains §4 (plugin ABI: all 5 plugins use `entry(self,reason,ctx)`, `reason==1`→init) and §5
  (all 1,232 installer-A entries categorised; exactly 7 `.sys` drivers, incl. the previously unlisted
  `FrameViewKMD.sys` and the three `nvvad*.sys`); nvpcf internals pinned to `WdfVersionBind`;
  `nv-modeset-kernel.o_binary` symbol survey in doc 02 (DSC encoder, soft-float, nvkms EVO surface);
  doc 06 §6 gained 6 more rows, 25 ✅ rows total.
- **Round 6 additions (this pass):** new `docs/13-gpucomp-tables-and-nvapp-assets.md` — gpucomp's nine service tags resolved to **six enumerated function tables** (13–16 `.text` pointers each, five code clusters, **two-level dispatch**: service tag + second 64-bit variant id; `GLSPIRVC`→`0x79fa8a0`); a **correction**: the KMD's special ioctl codes (`0x4a6e`/`0x90de`/`0xa0de`) do **not** appear as instruction immediates in the user-mode DDIs (scan of 152 binaries), so doc 04's table stays a KMD-side map; NvApp's 597 files/511 MB inspected with all text assets content-scanned (license URLs only) and **one shipped 86-char base64 `accessToken` found in `NvApp/www/assets/config/config.json`**. Doc 06 §6 now: 30 ✅ / 0 ⚠️, open list = 5 items.
- **Round 7 additions (this pass):** new `docs/14-service-body-decompilation.md` — the nine Windows
  `NvCli*` export bodies decompiled (three compile paths sharing one core, a linker, a query, three
  tiny resource helpers) and gpucomp's GLSPIRVC table's 12 real function bodies decompiled
  (22–305 instructions each, call sets extracted), revealing the internal pass pipeline
  (`GLV Run NVVM SOLID Passes` → `GLV Run Post-Lower Passes` → `GLV StdLib Linking`, injecting
  `__CUDA_ARCH`/`__CUDA_FTZ`) and that the table's 7th slot is a `ret`+NOP padding gap rather than a
  function. Remaining compiler work is stated precisely in doc 14 §3: the other five tables'
  ~65 bodies.
- **Round 5 additions (this pass):** new `docs/12-decompiled-internals.md` — nvpcf's DriverEntry
  chain decompiled through the real WDM init `sub_140002798` (PASSIVE_LEVEL gate, double-checked
  lock, two `KeInitializeEvent`s, `KeInitializeSpinLock`, `ExInitializeRundownProtection`,
  work-routine registration) with `WdfVersionBind`/`WdfVersionUnbind` and the two remaining stages
  verified as literal `return 0` stubs; gpucomp's single dynamic export `nvGetCompilerInterface`
  (0x513650) decompiled as a **nine-tag compiler-service dispatcher** (`GLSPIRVC`, `NVVMCOMP`,
  `HOSTTILE`, `RTCORECP`, `NGPUCNTL`, `LIBNVVMC`, `LLVMAPIS`, `OCGASMCL`, `IFINALIZ`) returning
  function tables, with callers = glcore + eglcore and the Windows counterpart being the nine
  `NvCli*` exports on `nvvma64.dll` (doc 10). Doc 06 §6 now: 29 ✅ / 1 ⚠️.
- **Round 8 additions (this pass):** new `docs/15-compiler-tables-and-umd-ddi.md` — the remaining
  five gpucomp tables' ~65 bodies decompiled (accessor ladders with arithmetic size steps = generated
  specializations; two homogeneous opcode families; the CUDA-module builder `0x557f10` with
  `"cuda-module-"` / `"Failed to create binary"`; shared helpers `0x480ebe0`, `0x4810000`,
  `0x15a6480`, `0x1240510`), and the UMD DDI entry points decompiled: `NVDEV_Thunk` = a 16-entry
  function table indexed by device-function id, `NVAPI_Thunk` = 280-line marshalling layer over 8
  sub-functions, `OpenAdapter` = D3D bootstrap/validate/bind + cleanup, `nvmlInit_v2` = callback
  registration + handle-table init. Doc 06 §6: 29 ✅ / 0 ⚠️.
- **Round 9 additions (this pass):** new `docs/16-ddi-callees-and-export-census.md` — the nine
  named DDI callees decompiled and identified (dispatch helpers; a `RtlCaptureContext`
  crash-context grabber in the NVAPI thunk; a 281-line memcpy; two `return x30` return-address
  thunks; a 1498-line/152-call D3D bootstrap) and the **1,207 export bodies censused exhaustively**:
  `nvcuda64.dll`'s 767 exports are all 16-byte `mov rax,rsp; mov [rax+0x20],rbx; push rbp; pop rbp;
  jmp <private>` stubs (disassembled), while the ARM64 build's same 767 exports have real bodies
  (median 856 B); `nvml.dll`'s 440 exports median 496 B with samples decompiled
  (`nvmlInternalGetExportTable` = a 20-line table builder, `nvmlShutdown` = 63-line teardown).
  Doc 06 §6: 29 ✅ / 0 ⚠️.
- **Round 10 additions (this pass):** new `docs/17-cuda-arm64ec-and-miniports.md` — following
  doc 16's thunk discovery: the 767 x64 `nvcuda64.dll` exports jump to **767 AArch64 bodies**
  (region decodes as nonsense in x64 at every alignment, has no relocation entries, and decodes
  cleanly as AArch64: **767/767 ret-terminated 13–15-instruction gates**, each comparing an
  export-specific constant before entering a shared tail — the ARM64EC forwarder layout,
  corroborated by the `.hexpthk`/`.a64xrm` sections). Also all three miniport DriverEntries
  decompiled: `nvhda64a.sys` = PORTCLS `PcInitializeAdapterDriver` bootstrap, `nvvad64a.sys` =
  minimal PORTCLS audio with one shared dispatch for DEVICE_CONTROL/CREATE/CLOSE,
  `FrameViewKMD.sys` = chained DriverEntry after the security-cookie init. Doc 06 §6: 29 ✅ / 0 ⚠️.
- **Round 11 additions (this pass):** new `docs/18-cuda-dispatch-terminal-and-nvapp-js.md` — the
  CUDA forwarder chain walked to its terminal layer: 767 x64 thunks → 767 AArch64 gates → **767
  distinct 18-instruction AArch64 tails, every one ending in a single `bl` to RVA `0x23c478`**, which
  is one 45-instruction **binary-search dispatcher** over 105 id-keyed 24-byte records at
  `0x7ce820` (keys span 0…0x397, payload = pairs of `.rdata` data addresses) with ~5 KB of terminal
  handler code at its 7 branch targets. NvApp's JS inspected: 31 files / 15.9 MB of webpack-5
  chunks; API-boundary strings clean (`NVIDIAGFN`/`NVIDIAGDN`, `nvidia.services`); real GPU-facing
  functionality is in the native DLLs already classified. Doc 06 §6: 30 ✅ / 0 ⚠️.
- **Round 12 additions (this pass):** new `docs/19-cuda-implementations-walked.md` — doc 18's
  "single shared dispatcher" reading corrected: `bl 0x23c478` is the **CUDA error-string lookup**
  (105 id-keyed records @`0x7ce820`, keys 0..0x397, `(symbol,message)` pairs such as
  `CUDA_ERROR_INVALID`/`invalid argument`; 209 `.rdata` strings), and the real calls are indirect
  (`blr x11` through a per-export `.data` pointer table at `0xae4xxx`). **765/767 exports resolved
  to 742 distinct implementation bodies (median 57 insns, 741 exports 1:1 + one shared by 24)**,
  which funnel into the 14-function terminal block (`0x23b0e0` called by 743 of them) and a
  near-universal helper `0x62a778` (746). Doc 06 §6: 31 ✅ / 0 ⚠️.
- **Round 13 additions (this pass):** new `docs/20-static-walk-terminus.md` — the terminal region
  `0x23b0e0..0x23c520` measured precisely: **1,296 decoded instructions of which 187 (14 %) are `udf`**
  (so doc 18's 14-function table for it is flagged weak, while the export-level chain in docs 16/17/19
  rests on clean whole-function decodes and is unaffected); of its **16 `blr` sites, 2 resolve (both to
  one 1-instruction stub @`0x6293c8`) and 14 are runtime interface calls** (fixed slots `+0x10`/`+0xb38`/
  `+0xb48` on caller-supplied objects) — the structural terminus of static analysis here.
  Doc 06 §6: 31 ✅ / 0 ⚠️.
- **Round 14 additions (this pass):** new `docs/21-ghidra-rereview-terminal-region.md` — the
  terminal region re-decoded with a **second independent tool** (Ghidra 12.1.4 headless,
  `-processor AARCH64:LE:64:v8A`, via a synthetic ELF wrapper; REA's own Rizin/Ghidra providers
  refused AArch64 targets with `capability_unavailable`). Result: **7 functions, 630 instructions,
  0 `udf`, 61 direct `bl` / 12 `blr`** — which **supersedes doc 18's 14-function table and doc 20's
  "14 % udf ⇒ undecodable"** (capstone was disassembling data-in-code). All 12 indirect calls sit in
  one 1,208-byte dispatcher; 2 slot values resolve to real bodies (`0x2c89f0` 96 insns, `0x2c8c20`
  26 insns), 1 to a flag word, 9 depend on the caller-supplied interface object. Doc 06 §6: 31 ✅ / 0 ⚠️.
- **Round 15 additions (this pass):** new `docs/22-br-provenance-and-nvapp-chunk-graph.md` — (a) all 12
  terminal indirect calls now have per-call register provenance from Ghidra's decode: **6 global-slot
  loads** (2 slots → `0x2c89f0` 96-insn, `0x2c8c20` 26-insn; `[x8,#0x10]` is a flag word) and **6
  caller-argument calls** (`mov x20,x0`; `ldr x11,[x25]`) that are execution-only by construction —
  correcting doc 21's coarse "2 of 12 / 9 runtime" count into the per-call form; (b) NvApp's module
  graph: 31 bundles / 15.9 MB / **~7,489 module definitions / 25 chunks**, chunk `496` = 4,354 modules
  (vendor mega-chunk), app logic in the small lazy chunks — the graph behind doc 18's API-boundary
  conclusion. Doc 06 §6: 31 ✅ / 0 ⚠️.
- **Round 16 additions (this pass):** new `docs/23-terminal-region-is-error-emitter.md` — the terminal
  region's caller context derived by xref/argument analysis: `FUN_000000c8` (1,208 B) has exactly one
  caller (`FUN_00000040`, args passed through), which has **4,238 direct `bl` sites**, 154/156 sampled
  passing the static globals `x0 = "CUDA"` and `x2 = "Requested stack size exceeds limit\n"` under a
  512 KB stack-size check. **This re-labels the whole block as the CUDA diagnostic formatter, not a
  command dispatcher** (correcting docs 20–22's framing), and resolves doc 21 §3's "9 runtime calls" to
  the closest static form: 2 slot values → `0x2c89f0` (96 insns) / `0x2c8c20` (26 insns), 1 flag word,
  9 interface calls whose arguments are now statically known. Doc 06 §6: 31 ✅ / 0 ⚠️.
- **Round 17 additions (this pass):** new `docs/24-export-body-walk-arm64-nvml-glcore.md` — the three
  largest un-walked families censused and sampled: **nvcudaa64** 767 bodies (median 856 B; **4,835 `bl`
  into 641 targets**; 0x218be0 called by all 767) with the three largest decompiled — which **proves the
  ARM64 build has the same gate/pointer/error-path architecture as the ARM64EC x64 build** (version
  constant `0x321cba00` recurs; `sub_180218be0` = the terminal emitter); **nvml** 440 bodies (49,436
  insns; 4,912 `bl` into 212 targets; `0x348948` called by 1,369) = handle validators over ~212
  helpers; **glcore**'s 26 exports are mostly `.bss` per-object state plus **`vk_optimusGetDeviceProcAddr`
  / `vk_optimusGetInstanceProcAddr` — the Vulkan-Optimus bridge** (the MUX-less offload seam on this
  laptop). Note: `nvml.dll` here is ARM64, not x64. Doc 06 §6: 31 ✅ / 0 ⚠️.
- **Round 18 additions (this pass):** new `docs/25-umd-family-inventory.md` — the remaining UMD
  families inventoried with **new architecture facts**: the Windows ARM64 package ships a **32-bit
  (WOW64) user-mode stack** (`nvcuda32` 713 exports, `nvwgf2um.dll`/`nvd3dum.dll`/`nvgpucomp32.dll`);
  `nvcuda32` censused (median 640 B, 149,221 insns) and its largest bodies decompiled — giving a
  **third independent build with the same architecture** (version gate `0x321cba00` → per-export
  `.data` impl pointer → shared error path). The RVA-gap census is recorded as **invalid** for
  sparse-export files (`nvwgf2um` median gap 638 KB, `nvgpucomp64` 110 MB span), so those families
  remain API-surface level by method, not by omission. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 19 additions (this pass):** new `docs/26-sparse-family-entry-walk.md` — the doc-25 §3 gap
  closed: all 9 `nvwgf2umax.dll` entry points and `nvgpucomp64.dll`'s `nvGetCompilerInterface` walked to
  bounded depth (call sets, method-id switches, two fully resolved). **`getDiskCacheFunctionTable` is a
  4-instruction accessor returning an opaque `.data` block @`0x5a38920`** (no pointers, no strings); the
  Windows compiler's tag dispatch is deeper than its first 300 instructions. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 20 additions (this pass):** new `docs/27-terminal-static-resolution.md` — the terminal
  region's indirect calls are **resolved as far as statically possible**: after recovering the
  wrapper→original mapping (wrapper + 0x23b000), `ldr x0,[x27,#0x4d8]` resolves to `.text 0x6df4d8`
  whose 8 bytes are the literal AArch64 instruction `d65f03c0` = **`ret`** (a no-op slot), on top of
  the two real functions (`0x2c89f0`, `0x2c8c20`). Only the runtime-context-object slots remain
  (execution-only by construction). Also: `nvgpucomp64.nvGetCompilerInterface` walked to 1,441 insns /
  79 call sites with **no eight-byte `movabs` tag dispatch** — the Windows compiler's entry is *not*
  the Linux nine-tag dispatcher (doc 13); the `.text` region at 0x6df000 holds AArch64 stubs.
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 21 additions (this pass):** new `docs/28-nvapp-module-semantics.md` — NvApp's modules
  semantically mapped (regex-aware walker; **1,099 module bodies** parsed, superseding doc 22's
  ~7,489 estimate). The **native bridge is identified**: JS marshals
  `{system:"CrimsonNative", module:"ShareServer", method:"SetCaptureSupported"/"RegisterHotkeyNotifications"}`
  IPC records to the 13 MB ShareServer DLL (doc 11); plus named GPU services
  (`HardwareInformationService`, `cudaGpuUtilService`, `gpuEnumService`, `PerfMonPersistedData`,
  `aidvcSupport`), **driver-version gating for DLSS/FG**
  (`driverVersion >= DP.DlssDD`), **Optimus detection** (`getOptimusStatus` → `IsOptimus`,
  `getIsLaptopSystem`), the **NVCPL D3D performance enum**, and GFN streaming
  (cloudmatchbeta endpoint + embedded key). Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 22 additions (this pass):** new `docs/29-webpack-chunk-structure-corrected.md` — Node 22
  parse of the two mega-chunks: `496` is **one 647 KB lazy module** (id 74496) whose ~107 nested
  entries are **vendored libs** (lodash, regenerator-runtime, DOM event polyfills — no NVIDIA code),
  and `531` is a **runtime require-factory** whose module map isn't in the file. The "~7,489 modules"
  figure from docs 22/28 is retired as a regex artifact; NvApp's own logic is `main`'s 1,056 modules
  (semantically mapped in doc 28) plus the 13 small lazy chunks. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 23 additions (this pass):** new `docs/30-all-767-export-pointers-resolved.md` — doc 19 §3
  closed. The per-export implementation table occupies **two `.data` pages**: `0xae4000` (765 exports)
  and `0xae5000` (the 2 stragglers, both GL interop: `cuGraphicsUnmapResources_ptsz` → `0x35feb0`,
  `cuGLMapBufferObjectAsync_v2_ptsz` → `0x3a5f78`), giving **767/767 exports resolved** and 739
  distinct bodies (737 + 2). The two ".data implementation addresses" are **descriptors**
  (`0xae4180` = size 120 / count 999; `0xae3e70` = type 3, 186 KB region descriptor), and the
  "24 exports sharing one body" was a **null pointer slot** (alias/deprecated family) — doc 19's 742
  body count is superseded. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 24 additions (this pass):** new `docs/31-windows-compiler-tag-dispatch.md` — the doc
  25/26 gap closed and a walk bug corrected (the 1,441-insn walk lacked a `ret` break). The Windows
  `nvgpucomp64.nvGetCompilerInterface` (RVA 0x165b50) is a 6-insn prologue + the **same nine-tag
  ASCII dispatch** as Linux (doc 13), with the ninth service being **`DXILCOMP`** on Windows vs
  `RTCORECP` on Linux. **New cross-component finding: the build-id constants
  `0xa176356e79adb75` / `0xabb785a8dec55990` / `0xebebd8da95f2c2c8` / `0x700e176c97b7652a` appear
  both here and in `nvcuda64`'s terminal emitter (docs 22/27)** — the compiler and the CUDA driver
  are version-locked to a common build id. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 25 additions (this pass):** new `docs/32-export-pointer-census-corrected.md` — **supersedes
  docs 19/30**: the resolver missed an `add x8,x8,#0x220` between `adrp` and `ldr`, so 396 exports'
  pointer slots were read from the wrong base. Corrected census: **767/767 exports → 767 distinct
  `.text` bodies** (sharing histogram `{1:767}` — no sharing), one contiguous slot region
  `0xae4228..0xae5d80`, **0 null pointers and 0 non-`.text` pointers**. Doc 19/30's "24 shared
  bodies", "2 descriptor exports" and "742 bodies" were all artifacts of that bug. Doc 06 §6: 32 ✅ /
  0 ⚠️.
- **Round 26 additions (this pass):** new `docs/33-diskcache-blocks-walked.md` — the doc 25/26
  opaque-block item closed. `nvwgf2umax.getDiskCacheFunctionTable`'s block @`0x5a38920` is
  **high-entropy (6.97/8) and the accessor is dead** (0 pointers, 0 adrp refs, 0 call sites). The
  same export exists in **six** DLLs (`nvwgf2um*`, `nvd3d12sc*`) and is imported by none — an
  internal-family compatibility surface. The D3D12 compiler's copy (`nvd3d12sc`, RVA `0xaaac0` →
  `0x1831ed8`) is **structured**: a table of ~128+ 16-bit tokens with a constant `0x32` high byte
  (entropy 3.64). Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 27 additions (this pass):** new `docs/34-terminal-indirect-calls-resolved.md` — closes
  docs 22/23/27's "9 of 12 terminal indirect calls unresolved". Resolving from the **original ARM64
  PE** (not the synthetic ELF wrapper doc 27 used) gives **12 call sites → 3 distinct targets**:
  `x20` always `.data 0x6e6010` → **`0x6293c8` (a literal `ret` — the no-op slot, 6 of 12 sites)**,
  and `x11` → `.data 0xae3b38` → **`0x2c89f0`** (96 insns, varargs form) or `.data 0xae3b48` →
  **`0x2c8c20`** (26 insns). Both real bodies are one **handle-validated dispatch routine**: the
  caller's handle must equal `&svcTable[1]` or `&svcTable[2]`, then workers `0x629dac`/`0x629e04`/
  `0x68a078` run. The accessor `0x66e048` is `&table[i]` (`.data 0xae20c0`, 0x58-byte records);
  records 1/2 are sparse descriptors `{0, 0, ABI word 0x2002, id}` — the "runtime object" reading was
  a wrapper artifact. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 28 additions (this pass):** new `docs/35-chunk-531-enumerated.md` — closes doc 29 §3.
  Chunk 531's module map **is** in the file (the factory is invoked inline with a literal array):
  **215 modules**, 240,186 bytes, 1,734 strings — and it's the **Red5 Pro WebRTC/RTMP SDK**
  (`name:"red5pro-sdk"`, `WebRTC.MediaStream.Available`, `SharedObject.*` events,
  `R5ProRTMPSharedObjectHandler`, `PlaybackAudioEncoder={OPUS}`, `PlaybackVideoEncoder={VP8}`),
  i.e. the app's **broadcast/streaming** half. Zero NVIDIA code; the only URL is a red5pro.com docs
  link. Doc 29's "1,369 modules / runtime-supplied map" retracted. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 29 additions (this pass):** new `docs/36-nvapi-thunk-and-umd-entries-full-depth.md` —
  closes doc 25/26's "entry interiors beyond bounded depth" for the two entries with real dispatch.
  **`OpenAdapter12` is 21 instructions** (doc 26's "9 calls" was the walk overshooting the `ret`),
  and **`NVAPI_Thunk` is 294 instructions**: a validator + **3 inline method ids (`0x84`, `0xfe`,
  `0x186`)** + 8 indirect calls. Id `0x84` is a **resource release / free-list pop** (indexed
  per-adapter resource via global `0x596b6e0`, chunk layout `-0x10` size / `-8` next, `str xzr` to
  pop); `0xfe` adds a `[x19,#0x30]` field; `0x186` is the guarded object-method dispatch; reject =
  status 4. **Cross-checked in the x86 build**: `nvwgf2um.NVAPI_Thunk` uses `sub eax,0x84 / 0x7a /
  0x88` — the same id family, range-dispatched. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 30 additions (this pass):** new `docs/37-nvd3dum-family-walked.md` — closes doc 25 §3's
  last line ("no `nvd3dum*` bodies walked beyond entry points"). Both builds export the same three
  entry points. **`SetDependencyInfo` is fully resolved**: a plain 36-byte (x86) / 32-byte (ARM64
  NEON) struct copy into fixed `.data` globals. **`QueryOglResource` validates a `"NVDA"`-magic
  struct** — `mov w10,#0x4441; movk w10,#0x4e56,lsl #16` ⇒ `0x4e564441`, then word@+6 == 1,
  dword@+8 == 36 (struct size), dwords @+0xc/+0x10 != 0, else return 0 — identical in both builds:
  the **D3D↔OpenGL interop query**. **`OpenAdapter` is DDI version negotiation**: version dword
  `<< 8` vs `0x900`, then **substitutes interface version `0x902`** before calling the constructor
  (`0x1819799a0` ARM64); the x86 form adds a `/GS` stack cookie. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 31 additions (this pass):** new `docs/38-nvgpucomp32-dispatch.md` — closes doc 25 §3's
  `nvgpucomp*` line for the **32-bit** build. x86 has no 64-bit `cmp` immediate, so each 8-byte ASCII
  tag is compared as two dword halves (`cmp ecx,0x534d434c` = "SMCL", `cmp eax,0x4f434741` = "OCGA").
  The build exposes the same nine services **plus a tenth: `PROFAGGR`** (a 69-instruction profiling
  aggregator, absent from the Linux table and the x64 dispatch), and orders `DXILCOMP` before
  `LIBNVVMC`. Two handler shapes: 6 services write a descriptor pointer into the out-param
  (`0x1544d000/30/114/148/15c/198` — one contiguous descriptor page), 4 `push edx; call <code>`
  (`0x11769080`, `0x11772ef0`, `0x1013aa60`, `0x1013e600`); reject = status 2. All four doc-31
  build-id constants reappear as dword pairs, and NGPUCNTL/PROFAGGR use a **128-bit** check — the
  fourth independent occurrence of the version-lock family. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 32 additions (this pass):** new `docs/39-gpucomp-env-knobs.md` — **corrects the doc 06 row
  "Compiler libs … zero env knobs" and doc 07's `libnvidia-gpucomp.so` "(shader compiler — none)"**.
  The x86-64 library (streamed from the 620.85.02 `.run`; member-1 ELF section table ends exactly at
  129,849,008 B, matching doc 07's size) reads **two environment variables via a proven `getenv` PLT
  slot** (PLT 0x3c2c20 → GOT 0x79fa610 → `.rela.plt` symbol `getenv`): **`NVOMEGA_KNOBS`**
  (the "NVVM option knobs" channel — strings `Env(NVOMEGA_KNOBS)`, `Knobs file`,
  `Failed to read knobs file '%s': %s`) and **`LIBNVVM_DISABLE_CONCURRENT_API`** (result cached in a
  global flag). Also read from its own enums: the full `NVVM_ARCH_*` ladder up to **`RUBIN_10_7`**
  (beyond Blackwell 12.0/12.1) and `NVVM_DEBUG_INFO_*`. And the doc 13/15 "shared helpers" resolve as
  **LLVM internals** (`TypeSize::op…`, `EVT::getVectorNumElements()`; 6,208 `llvm.*` strings — the
  library embeds LLVM). Open item ③'s "shared helpers" are now identified; the two knobs are new,
  undocumented, and unverified as to value syntax — do not set blindly.
- **Round 33 additions (this pass):** doc 39 §7 added — the two new knobs are **verified live on the
  installed `libnvidia-gpucomp.so.595.112.07`** (string RVAs `0x4ee53e0`/`0x4244170`, `lea` sites
  `0x4162fc4`/`0x339104`, both `call 0x314bb0` → GOT `0x58805d8` → `.rela.plt` symbol `getenv`).
  `RUBIN` is absent from 595, dating that enum's addition to between 595 and 620. Doc 06 §6: 32 ✅ /
  0 ⚠️, with the compiler-knobs row corrected per doc 39.
- **Round 34 additions (this pass):** new `docs/40-env-knob-census.md` — replaces doc 39's
  string-guess method with a **string-independent `getenv` census** (resolve `getenv` via
  `.rela.plt` → GOT → PLT stub, then every `e8 rel32` call to that stub in `.text`, resolving each
  `lea rdi` argument). Across the five compiler/GL libraries: **96 call sites, 90 literal names** —
  gpucomp 23/25, nvvm 26/26, glcore 22/24, eglcore 16/16, ptxjit 3/5, each with its verified GOT
  slot. **16 names the audit never recorded**: `__RM_NO_VERSION_CHECK`, `__RM_ENABLE_VERBOSE_OUTPUT`,
  `NV_PROFILE_{TIMEOUT,FILE_LIMIT,SIZE_LIMIT}`, `NVVM_IR_VER_CHK`, `NVCL_{ENABLE_PCH,
  DISABLE_OPENCL_20_PREVIEW_DSE}`, `LIBCLANG_{TIMING,OBJTRACKING,DISABLE_PCH_VALIDATION}`,
  `AS_SECURE_LOG_FILE`, `FINALIZER_CUBIE`, `FINALIZER_USE_LEGACY_ELF_BUILDER`,
  `LLVM_OVERRIDE_PRODUCER`, `MIG_DEVICE_UUID`, `NVENC_H264_VBV_HIGH_TARGET`, `XDG_CACHE_HOME`.
  **Doc 07's "complete env-knobs surface, not a sample" claim is retracted** (its prefix-grep method
  could not see any of these) — correction appended to doc 07 itself. Safety read recorded in doc 40
  §4: no new performance lever; `__RM_NO_VERSION_CHECK` is the one knob here not safe to experiment
  with. Doc 39 §6's "other libraries not re-scanned" limit is closed.
- **Round 35 additions (this pass):** new `docs/41-getenv-census-complete.md` — the knob census is
  now **complete for the whole user-mode set**: every x86-64 member (libcuda 107/104, opencl 117/113,
  tileiras 18/15, nvoptix 77/73, nvvm70 16/16, vksc-core 14/14, glvkspirv 7/7, ngx 19/19, ml 58/56,
  GLX 2/2, EGL 7/5, gtk2/3 6/6, glsi 15/15, api 8/8, cfg 8/7, fbc 74/74, encode 2/2, tls+opticalflow
  0) and the six i386 members (non-PIC direct `R_386_PC32` relocations in `.rel.dyn` — libcuda 100/95,
  glcore 21/19, eglcore 20/18 — and PIC `.plt`-index + GOT-relative `lea` recovery — nvvm 25/25,
  gpucomp 24/20, ptxjit 1/0). **Grand total 848 lookups / 809 literal names.** Retractions: doc 07's
  "libcuda has none" (the `CUDA_*` family is env-tuned; 7 hashed `CUDA_<hex>` channels),
  "libnvidia-ml no env knobs" (bundled hwloc, 41 `HWLOC_*`), rtcore/fbc/encode/present negatives.
  The six table-driven sites from doc 40 §5 are **traced**: glcore reads a `.bss` registry at
  `0x222df60` (0x20-byte entries, set-flag +0x10, count global `0x222dd18`) populated at runtime by
  the platform-settings parser (`mov ecx,len; lea rdi; repe cmpsb` dispatcher, keys incl.
  `ThreadControl`); ptxjit's two sites are a local `getenv` wrapper. Method note recorded: naive
  `push imm32` byte-pattern gave 14/100 false literals on i386; boundary-windowed parsing fixed it.
  Doc 06 §6: 32 ✅ / 0 ⚠️; the "knob family" layer is now closed with only runtime-supplied-name
  sites remaining (by construction).
- **Round 36 additions (this pass):** new `docs/42-profaggr-body-walked.md` — closes doc 38 §5's
  `PROFAGGR` limit, with a correction. The 128-bit build-id dwords locate the block at RVA
  `0xfb6dd` (`cmp ecx,0x41474752 / cmp eax,0x50524f46`, direct `[eax]/+4/+8/+0xc` compares →
  `push edx; call 0x13e600`). Doc 38's "69-instruction block with prologue" is **retracted**:
  the callee is a 12-insn allocator wrapper (`push 4; call 0x29c391`, stores VA `0x138f2000` =
  RVA `0x38f2000`), and the service is a 6-entry `.rdata` descriptor — two 51-insn constructors,
  36-insn teardown, 4-insn `(end−begin)>>5` count, 16-insn reset, 9-insn reciprocal accessor:
  a vector-like aggregator over 32-byte records. Correction appended to doc 38 itself. Doc 06 §6:
  32 ✅ / 0 ⚠️; README §12.8's `PROFAGGR` item closed.
- **Round 37 additions (this pass):** new `docs/43-profaggr-callees-and-layouts.md` — walks
  `0x108cb0` (83 insns, MSVC vector reserve: dword elements, `0x3fffffff` cap, `+0x23` large-alloc
  footer) and `0x13df60` (35 insns, shrink-to-fit via magic `/40` = `0x66666667>>36`), and corrects
  doc 42: slot [4] is a deleting destructor, not a reset; the descriptor mixes **two strides** —
  32-byte records (slot [3] `>>5`, teardown mask `&~0x1f`) and 40-byte records (slot [5] magic
  count + shrink). Full 0x44-byte constructor-object layout recovered (vtable, float 1.0 @+4,
  self-linked sentinel @+8, dword-vector @+0x10 reserved to 16, scalars 7/8, MSVC SSO string @+0x28
  cap 15); aggregator object is 16 bytes `{vptr, begin, finish, cap}`. Correction appended to doc 42.
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 38 additions (this pass):** new `docs/44-windows-pe-knob-census.md` — Windows PE knob
  census over the 96 importing `Display.Driver` binaries: **887 sites / 740 literal / 248 distinct
  names** (x86 148/109 via absolute `ff 15`; x64-pure 64/45 via `ff 15`+thunks with byte-exact
  `lea rcx` recovery; ARM64 675/586 via adrp/add/ldr register tracking — capstone needs
  `skipdata=True` or it stops at the first `udf` pad). 207 names absent from docs 00–43, incl. the
  `CUDA_AMODEL_*` family, `NV_CUDA_DISABLE_*`, `CUDBG_*`, `NV_NSIGHT_INJECTION_*`, and 29 hashed
  `CUDA_<hex>` channels in `nvcudaa64` alone. `NVOMEGA_KNOBS` does **not** appear Windows-side.
  Limits recorded: ARM64EC hybrids (24) yield 0 sites via the ARM64 stream (mixed `.text`
  desyncs linear x64 scans — `.hexpthk` hotpatch thunks; needs `.pdata`-bounded census), 147
  stack-built-name sites, `ExpandEnvironmentStrings*` and registry knobs uncensused. Doc 41 §7's
  "Windows PE side not re-censused" limit closed; correction appended there. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 39 additions (this pass):** new `docs/45-arm64ec-hybrid-knob-census.md` — the 24 ARM64EC
  hybrids censused via their EC dispatch stubs (stub → `.rdata` dispatch table → thunk loading the
  IAT slot → common dispatcher; native stream is ARM64 throughout, x64 stream is ~5 KB of `ff 25`
  thunks). **606 sites / 550 literal / 215 distinct**; `nvopencl64`↔`nvopencla64` name sets
  identical (202), `nvcuda64`↔`nvcudaa64` share 186 with one EC-only name
  (`CUDA_FORCE_PRELOAD_LIBRARIES`). Windows grand total now **1,493 sites / 1,290 literal** across
  all 96 importing binaries. Doc 44 §4 limit closed (correction appended there). Doc 06 §6:
  32 ✅ / 0 ⚠️.
- **Round 40 additions (this pass):** six parallel read-only subagent sweeps synthesised as
  **`docs/46-agent-sweep-synthesis.md`** (all load-bearing claims re-run by the main agent).
  Headline corrections: **doc 31's x64 tag count is 11, not 9** (DXILCOMP@0x165d00, PROFAGGR@
  0x165dd5, RTCORECP@0x165e1a — main-agent movabs recount) and doc 38's comparison falls with it
  (x64 is the superset; PROFAGGR is not x86-only); doc 41's "104 distinct" → 45 distinct names;
  doc 39's ladder omits ADA_8_9 (27 entries) and the whole ladder is absent in 595; doc 44 §3's
  "Windows-only" families exist on Linux (libcudadebugger 319/316 in 620). New surface:
  **registry census** (91 binaries, 2,164 sites, 205 strict value names, overlap with env =
  exactly 2 names; `TdrLevel` read by CUDA/OpenCL runtime; encoder/TDR knobs in UMD with
  unrecovered hive path; NGX channel mapped); **perf ctrl census** (16 defined/13 dispatched,
  RATED_TDP FORCE_EXCEED as only candidate lever, NVSMI_PSTATE_LOCK narrowed to one internal
  setter); **live cache measured** (154 MiB = 15% of default — doc 03 Tier 0 #1 not binding;
  128 MiB `/.nv/` cap; knobs-file = runtime slot 77, no fixed path — doc 39 §6 closed);
  **cross-version delta** (FINALIZER_*/NVENC_*/4 hashed channels are 620-only no-ops on 595;
  full-.run Linux totals 1,010/978/203); **params** 44 live vs 8 in doc 02 (all reload-gated).
  Corrections appended to docs 02/03/04/31/38/39/41/44. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 41 additions (this pass):** new `docs/47-nvomega-knob-grammar-and-registry.md` —
  NVOMEGA_KNOBS grammar/types fully recovered from gpucomp's help blob (case-insensitive,
  `~`/whitespace/`{}`/quote rules; 13 types incl. Budget/When/StrL; range + `..` forms);
  527-entry descriptor table at `0x77c3aa0` decoded to field level {type, flags, default-ptrA,
  name-len, default-ptrB, hash}; dual-table getter (`0x2d6f330`: written table wins iff entry
  byte 0 nonzero, else defaults at `[obj+0x20]`); slot-77 setter located to parser `0x2d77ff0`
  (via wrapper `0x514cfb0`), exact store not isolated. **Names are hash-bound** — MD5 rejected
  for 7 slot-77 candidates against both blob prefixes; static name enumeration is impossible
  without the hash + dictionary or live probing. Doc 39 §6 narrowed accordingly. Doc 06 §6:
  32 ✅ / 0 ⚠️.
- **Round 42 additions (this pass):** new `docs/48-encoder-registry-key-traced.md` — the doc 46
  §2.1 open item closed. In `nvwgf2umax.dll`: query site `0x181023478` proven
  (`x1`→`L"NvEncDisableTDR"` @RVA 0x18bbb30, `blr` via slot 0x1819390a0), `hKey` from `[sp+0x38]`
  set by `RegOpenKeyExW(HKLM, subkey, 0, 0x20019, &hKey)` at `0x181022a4c` — HKLM proven by literal
  pool `0xffffffff80000002` @0x1810247c8; subkey = caller-supplied adapter path (single caller
  `0x181021c7c`, struct field +0xb760, `\REGISTRY\MACHINE\` 18-WCHAR prefix stripped at
  `0x1810229f4`); one open serves all ~15 encoder values. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 43 additions (this pass):** new `docs/49-handle-exact-registry-verification.md` —
  (1) `nvd3dumax` encoder open walked: byte-identical to `nvwgf2umax` (slot 0x181ca20b0, HKLM
  literal @0x181a6c208, 0x20019, [sp+0x38], same guards) — doc 48 §5 Medium→High.
  (2) Handle-exact checker over agent 2's 336 proximity-paired sites (45 binaries): ARM64
  subset 93 sites → **44 MATCH** (phkResult slot == hKey slot, incl. `TdrLevel` in nvcudaa64 and
  the NGX channel), **1 MISMATCH** (`EnableCE`/Uninstall-NVIDIAStereo pairing retracted —
  slots 824 vs 56, cross-function), 48 unresolved, 243 x86/x64 not covered (ARM64-only
  checker). Proximity error rate empirically 1/45. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 44 additions (this pass):** new `docs/50-handle-exact-complete.md` — handle-exact
  checker extended to all arches (backward-window parsing; per-arch slot extraction):
  **143 MATCH / 1 MISMATCH / 192 unresolved** of 336 sites (ARM64 44/0/49, x64 99/1/114,
  x86 0/0/29). x86's 0% is structural: open and query live in different functions
  (wrapper/caller split, walked in nvcuda32 TdrLevel) so within-function slot proof is
  impossible — agent 2's proximity pairing crossed the boundary. Mismatch: nvsvc64
  DriverDate (slots 0x40 vs 0x38, retracted). Doc 49's EnableCE mismatch now unresolved
  under wider backscan (retraction wording stands). Proximity error rate 1/144.
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 45 additions (this pass):** new `docs/51-interprocedural-handle-tracking.md` — BFS
  esp-simulation (stdcall-cleanup aware) + callee-saved preservation over the 336 registry
  pairs. **Final: 147 MATCH (44 ARM64 + 99 x64 + 4 x86) / 5 MISMATCH / 184 unresolved.**
  **Doc 50 §2 retracted**: the nvcuda32 TdrLevel open/query are ONE function (error-path ret
  only; success je-forwards) — esp-normalized slots both entry−8, slot-proven. EnableCE
  pairing rejected by all three tracker variants (doc 49 retraction confirmed). x86 now
  4 proven (same-function), 3 false pairings, 22 tainted-path unresolved. Callee-saved
  preservation changed no totals (unresolved x64/ARM64 are not register-copy cases).
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 46 additions (this pass):** new `docs/52-r11-frame-handle-proof.md` — the dominant
  unresolved-x64 pattern identified: `mov r11,rsp` frame switch with `[r11±imm]` phkResult
  addressing. One site hand-proven MATCH with full arithmetic (`nvsvc64` InstallLocation:
  phk at r11−0x18 == query `[rsp+0x30]` after push/sub delta). Entry-anchored rsp-delta
  automation attempted and **failed honestly** (0 MATCH — windows unanchored); totals stand
  at 148 proven / 5 mismatch / 183 unresolved. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 47 additions (this pass):** new `docs/53-profaggr-record-fields.md` — PROFAGGR record
  fields determined (agent C + main-agent verification): 32 B = {u64 A, u64 B, u64 hits, u64 id},
  40 B = same + u64 C; readers emit B/A (and B/C) float ratios (`divsd` verified @0x1404b5);
  builder scatter-overwrite vs accumulator `+=` via `i%count` (`0x29cb80`); reader40 skips
  B==0, reader32 doesn't. **Doc 43 §3 corrected**: vt1 has 22 entries, [16]–[21] == descriptor
  [0]–[5] (shared tail, main-agent dump-verified). Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 48 additions (this pass):** new `docs/54-external-performance-reports.md` — external
  evidence sweep (graded): the 1 GB GL shader-cache pruning loop is independently reproduced
  (NVIDIA forum 336196, inotifywait-captured deletions, internal bug 4932793, still reproducing
  on 610.43.03 in Jul 2026) and fixed by the system-wide 10 GiB + skip-cleanup pair doc 03
  already recommends (per-launch does not persist — uniformity requirement corroborated);
  TU117 undervolt/clock-lock reports converge on +4–5 fps class, no large gains, power-limit
  increases moot at 50 W default=max. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 49 additions (this pass):** new `docs/55-miniport-nvpcf-interiors.md` — rows ④⑤
  closed. **No NDIS miniport exists** in the package (sole network import: nvlddmkm→NETIO.SYS
  NMR provider; main-agent sweep-verified). Miniport interiors walked (PORTCLS gates, IOCTL
  forwarding, power imports). **nvpcf**: KMDF driver, no MajorFunction writes, exactly 3 user
  IOCTLs (0x00320000 admin-gated, 04/08 state-gated — main-agent verified compares
  @0x1400079c8/e4/f4), outbound _DSM + opaque 0x08DE0008 to \Device\NvAdminDevice, registry
  pcfKey* policy surface, no CTGP constants. **Doc 12 §1 corrected** (KMDF not WDM; bind
  stubs are 104/59-insn pacibsp bodies, not `return 0` — main-agent byte-verified).
  Doc 06 §6: 32 ✅ / 0 ⚠️; rows ④⑤ closed.
- **Round 50 additions (this pass):** new `docs/57-entry-anchored-x64-tracking.md` — entry-
  anchored BFS rsp-delta simulation over all 214 x64 registry sites: **73 MATCH / 1 MISMATCH
  (nvgames D3DX pairing retracted) / 140 unresolved**, complementary to doc 51's offset
  tracker (99 MATCH): resolves the r11-frame class (doc 52 pattern) by script now, not just
  by hand. Three sim bugs found+fixed en route (qword-ptr regex, phk overwrite by query
  arg5 store, off-by-one push). Union with doc 51 not per-site computed; 147 proven stands
  as floor. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 51 additions (this pass):** new `docs/58-slot77-store-isolated.md` — slot-77 store
  isolated in gpucomp620's knob setter `0x2d751d0`: descriptor type byte (≤0x13) jump-table
  dispatch (table @0x5f0a874, 20 slots recovered); slot 77 = type 8 (re-dumped descriptor:
  type 0x08, namelen 9) → handler 0x2d76220; **store = `call 0x2d6d170` @0x2d762e1**,
  dst writtenEntry+8. Types 6/7 share handler 0x2d753b8. Doc 47 §6 closed.
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 52 additions (this pass):** new `docs/59-hash-and-interprocedural-limits.md` — both
  continuations end in proven limits: (1) NVOMEGA name-hash identification: MD5/FNV-1a/FNV-1/
  djb2/sdbm/xxh64(seed0, vector-validated) all rejected for 7 slot-77 candidates vs both blob
  prefixes; FNV primes exist only in the T1 accessor region, Murmur constants absent.
  (2) Remaining 184 registry sites classified by obstruction: ebp-frame (`push [ebp-imm]` arg1),
  wrapper-return opens (helper call, handle in eax), tainted long-range — structural classes
  needing ebp-aware interprocedural analysis. Totals unchanged: 147 proven / 5 mismatch /
  184 unresolved. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 53 additions (this pass):** new `docs/60-ebp-aware-x86-tracking.md` — ebp-aware
  slot tracking over the 29 x86 sites: **13 MATCH / 0 MISMATCH / 16 unresolved**. Doc 59's
  wrapper-return exemplar retracted (the "wrapper" 0x1002016f is an MPX stack-check stub;
  pair is intra-function [ebp-0x24]==[ebp-0x24], byte-verified). Two tracker bugs fixed
  (op_str prefix truncation; truthy-string branch — both manufactured false verdicts).
  Doc 51's 3 x86 BFS mismatches fall as esp-normalization artifacts. Combined proven core
  ≥156 sites (44 ARM64 + ≥99 x64 + 13 x86); standing mismatches: 2 (EnableCE, DriverDate).
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 54 additions (this pass):** new `docs/61-nvomega-knob-names-enumerated.md` — BREAKTHROUGH:
  descriptor blobs A/B are transform-obfuscated plaintext (names/descriptions), decoded by the
  registry's own copy routine `0x2d6ced0` (per-byte ((17-105i)^c)+(-41-73i)). All **527 knob
  names enumerated** (527 distinct, 0 non-ASCII; type histogram 1:245 bool, 3:131 int, 18:43
  budget, 8:11 string incl. slot77 KnobsFile, 19:1 When). Doc 47 §3 "hash-bound/impossible"
  and doc 59 §1 premise **retracted** (wrong model, not wrong execution). Full table appended
  in doc 61. Safety unchanged: do not set blind. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 55 additions (this pass):** new `docs/62-ebp-interprocedural-closure.md` — decimal-
  immediate regex bug found (capstone prints `[ebp - 4]` not `[ebp - 0x4]`; every 0x-anchored
  slot pattern silently missed small offsets). x86 ebp-aware rerun: **18 MATCH / 0 MISMATCH /
  11 unresolved** (was 13/0/16); walked exemplars GOOP + EnableRID72201 intra-function MATCH.
  Same fix on x64 tracker: no change (r11/anchor classes are the x64 blockers). Combined
  proven core **≥161/336**, standing mismatches **2**. Wrapper-return class: no confirmed
  instance (all walked cases were frame-local: esp/ebp/r11). Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 56 additions (this pass):** new `docs/63-unified-bfs-x86-closure.md` — unified
  esp+ebp BFS over the 19 hard x86 sites: **9 MATCH / 0 MISMATCH / 10 unresolved** (TdrLevel
  triplets in nvcuda32/nvopencl32 esp-frame, GOOP dual-open in nvd3dum). x86 effectively
  closed (25/29 proven counting doc 62's ebp set, 0 mismatches — doc 51's BFS mismatches
  confirmed artifacts). Combined proven core **≥168/336**, standing mismatches **2**.
  Remaining ~165 unresolved are x64/ARM64 entry-anchor + helper-return classes (doc 57).
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 57 additions (this pass):** new `docs/64-token-interprocedural-x64.md` — token-based
  interprocedural BFS (handle identity tokens threaded through regs/slots, helpers inlined
  depth-1) over all 214 x64 sites: **72 MATCH / 0 MISMATCH / 142 unresolved**, independent
  corroboration of doc 51's offset tracker (99). First-event aggregation bug initially faked
  17 mismatches (incl. hand-proven sites) — fixed by aggregating all path events. Helper-return
  threading: no proven pair actually needs it (all resolved pairs are intra-function slot flow
  under token semantics too). Combined proven ≥168/336, standing mismatches 2.
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 58 additions (this pass):** new `docs/65-token-arm64-and-depth2.md` — ARM64 token BFS
  (x0 threading, EC stub-map, depth-1 inline): **47 MATCH / 0 MISMATCH / 46 unresolved** of 93
  (nvd3dumax 20 MATCH carries it; nvapia64_impl 0/19 resists — struct-field handles).
  x64 depth-2 rerun: **identical to depth-1 (72/0/142)** — no site needs a second inline level.
  Helper-return class: unobserved in every proven pair across 4 tracker generations (all
  intra-function slot flow). Combined proven ≥171/336, standing mismatches 2 (EnableCE,
  DriverDate). Registry tracking closes at method-limit level. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 59 additions (this pass):** new `docs/66-shape-aware-arm64-closure.md` — shape-aware
  slot keys (base-reg+disp, versioned identities) over all 93 ARM64 sites: **69 MATCH /
  1 MISMATCH / 23 unresolved** (was 47/0/46 token). nvapia64_impl 0/19 → 14/19 (struct-field
  phk [x26+0xd0] hand-walked MATCH); nvd3dumax 18, nvwgf2umax 12. New mismatch: dbInstaller
  PathPrefix (retracted pairing). EnableCE now unresolved (retraction stands). Combined
  proven **≥193/336**, standing mismatches **2**. Doc 65 §4 memory-resident class closed
  for ARM64. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 60 additions (this pass):** new `docs/67-shape-aware-x64-closure.md` — shape-aware
  slot keys ported to x64 (base-reg+disp, rsp-delta, versioned identities): **68 MATCH /
  0 MISMATCH / 102 unresolved** over 170 reached sites (EC hybrids excluded by stream model;
  nvsvc64 17 MATCH scrips the doc-52 r11 class). Four x64 methods now agree on every
  resolved pair (2 standing mismatches total). Combined proven **≥193/336**, x86 25 proven,
  ARM64 69. Registry verification closes at method-limit level. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 61 additions (this pass):** new `docs/68-per-site-union-computed.md` — per-site union
  finally computed for x64: offset tracker rerun with persisted verdicts (99/1/114, reproduces
  doc 51) + shape-aware over the 114 unresolved (**2 new MATCH**, nvdisps+nvgames, per-site
  dump patch missed — binary-level only) = **x64 proven 101 exactly** (union of two methods).
  Combined **≥195/336 (58%)**, standing mismatches 2, unresolved ~139 (memory-resident/EС-stub/
  unanchorable classes). Token/anchored unions remain uncomputed (verdicts unpersisted).
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 62 additions (this pass):** new `docs/69-four-method-union-final.md` — the x64
  four-method union is finally computed from persisted verdicts: offset 99 / anchored 73 /
  token 72 / shape-aware +2 → **union 107 MATCH of 214**, with a **64-site three-method
  agreement core** (stack-slot + r11-frame + token prove the same pairing). D3DX (nvgames)
  flips back to proven (token MATCH; the doc-57 anchored MISMATCH was the outlier);
  DriverDate stays retracted (offset MISMATCH, unproven elsewhere). Combined standing:
  ARM64 69 + x64 107 + x86 25 = **≥201/336 (60%) proven**, 2 standing mismatches, 134
  unresolved classified by obstruction (memory-resident handles, EC-stub stream, unanchorable
  entries, tainted long-range). Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 63 additions (this pass):** new `docs/70-shape-aware-x64-residue-negative.md` —
  shape-aware (doc 66 method, +22 on ARM64) run over the **107 union-unresolved x64 sites**:
  **1 MATCH / 106 unresolved / 0 mismatch** (the +1 in nvdisps). Decisive negative: the x64
  residue is NOT struct-field slots (that class yielded 22 on ARM64). It is EC-stub stream +
  unanchorable entries + deep interprocedural, per doc 69 §3 — now confirmed by exhausting the
  last untried technique. Shape-aware adds ≤3 x64 sites beyond the 107 union (per-site verdicts
  never persisted), vs +22 ARM64. Registry verification closed at method level with a measured
  negative; no further tracker justified without dynamic execution. Standing: 201/336 proven.
  Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 64 additions (this pass):** new `docs/71-nvomega-type-mapping-and-store.md` — NVOMEGA
  type-id mapping **closed**: two enums — a contiguous 12-entry syntax enum (Overwrite..When =
  0..11, byte-exact gaps) and a 20-slot descriptor type byte (0–0x13) bridged to syntax parsers
  by the setter handlers. 10 descriptor types semantically identified over all 527 knobs
  (1=Boolean×245, 3=int×131, 6=Double-factor×77, 18=Budget×43, 8=string×11, …); 10 slots
  reserved/unused. `0x2d6d170` (doc 58 store) = std::string move-assign (SSO-aware). Closes
  doc 47 §6 + doc 61 §4/§5 limits. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 65 additions (this pass):** new `docs/72-arm64ec-stream-resolved.md` — **retracts
  doc 70 §5**. Measured, not asserted: the 107 unresolved x64 sites split 81 ARM64EC-hybrid /
  26 pure-x64; the hybrids' registry calls live in their **ARM64EC stream** (doc 45), invisible
  to x64 trackers. Running the ARM64 shape-aware tracker on that stream (3 parallel shards,
  10 hybrid binaries) resolves **60 net-new sites**. Exact **five-method x64 union = 168/214**;
  combined **262/336 (78%)** proven. Residue 46 x64 (21 hybrid + 25 pure-x64), each with a
  named obstruction. D3DX confirmed proven (token+shape; anchored outlier). Docs 69/70
  superseded/retracted accordingly. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 66 additions (this pass):** new `docs/73-third-party-re-ecosystem.md` — analyzed two
  substantive third-party NVIDIA driver RE projects (Orbmu2k GsyncTweaks: 248-entry registry
  settings table + RM keys read via kernel Zw*; QuixiAI/nvdriver: "artificial restrictions" in
  the 580 Linux kernel binary). **Honest applicability**: neither yields a new *reversible*
  lever for our Linux GTX 1650 Max-Q cleanroom — nvdriver is a driver replacement (out of
  scope, wrong workload, TU117 arch 0x16 not excluded by its cutoff), Orbmu2k's fix is
  Windows-only (no Linux env-knob equivalent, census-confirmed). **Verified coverage extension**:
  our ARM64 621.47 nvlddmkm.sys imports the kernel-registry API (ZwOpenKey/ZwQueryValueKey/...)
  and contains the Orbmu2k-named RM values + VRR settings as strings — the kernel registry
  surface our user-mode census never covered. Corroborates our independent NvlEscapeHeader /
  0x08DE0008 findings (docs 37/55). Cleanroom boundary stated: no third-party spec adopted,
  no address transfer (different binaries). Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 67 additions (this pass):** new `docs/74-display-settings-census.md` — applied
  Orbmu2k's methodology to our own ARM64 621.47 nvlddmkm.sys. Key structural finding: the
  driver has ~30 sections (.text/_DDTEXT/_KTEXT/PAGE_*); settings code is spread across paged
  display sections, so single-section scans found nothing (text: 0 hits, _DDTEXT: 2 unrelated,
  all-code: 117 _DDRDATA refs). Enumerated **98 distinct kernel-registry setting names** (95 new
  beyond Orbmu2k's VRR list, 3 exact corroborations: vblCooldownTimeMs/disableOSVRR/
  enableVrrFlipMetering), spanning power-gating/HDR-color/MPO/PSR/VR-Mosaic/medical policy.
  Coverage extension: the kernel Zw* settings surface of nvlddmkm.sys (name-level), which our
  user-mode census never covered. Honest limits: not a Linux perf lever; the single 248-entry
  table builder + reader loop not isolated (refs distributed across paged sections); per-entry
  {dest,default} offsets not extracted. Doc 06 §6: 32 ✅ / 0 ⚠️.
- **Round 68 additions (this pass):** new `docs/75-artificial-blocks-and-perf-levers.md` —
  research into NVIDIA's artificial performance/capability blocks ("manual blocks") and the levers
  that remove them. Lead: nvdriver's 580.178.04 REA; verified in our own artifacts (cleanroom:
  lead≠spec). Cataloged 10 blocks (B1–B10) and rated each for the TU117 GTX 1650 Max-Q target:
  only CUDA Force-P2 (B1), brand→NVENC-cap (B3/B4), and per-lead perf-mode/GR-caps (B5/B6) apply;
  P2P/GRID/MIG (B7/B9/B10) are datacenter/Ampere+ and hardware-inapplicable. Verified: ReBAR gate
  at source level (nv-pci.c:204, 595.112.07); CUDA Force-P2 control path disassembled in our
  620.85.02 binary (deviceCtrlCmdKPerfCudaLimitSetControl_IMPL ref-counts at +0x1a0, ctrl 0x802009
  apply / 0x802004 release); brand-caps/P2P-chipset/relaxed-ordering/NVPCF symbols re-located by
  readable name. Limits: GSP-firmware clock values closed; NVENC session constant not extracted;
  B5/B6/B8/B10 lead-only. Doc 06 §6: 33 ✅ / 0 ⚠️.
- **Round 69 additions (this pass):** new `docs/76-settings-builder-isolated.md` — isolates the
  kernel-registry settings-table builder in our ARM64 621.47 nvlddmkm.sys, closing doc 74 §5's
  open limit. Found via density clustering of the 134 _DDRDATA refs: 92 refs in a 15.6 KB window
  -> builder prologue PAGE_DD @ 0x1417f6b48 (0x1830-byte frame; x19 = arg0 adapter object;
  settings dest block x19+0x980..0x9cc). Entry layout {name_ptr, dest_ptr, default} x 0x18 stride
  verified — same shape as the lead's 248-entry table. 18 entries extracted with names + dests
  (hand-verified subset: hdmiEdidOverride=0, ColorDepthPolicy=2, HdmiColorDepthPolicy=4,
  DpMstModeFiltrationPolicySelect=2; magic 0x654321 default seen). Per-entry handoff: two _DDTEXT
  helpers — 0x140dd55f0 packed-descriptor decoder (~19 ubfx/sbfiz fields, NVOMEGA-family encoding,
  doc 71) + 0x140dd6168 per-bit capability-mask merger. Reader side mapped: ZwQueryValueKey x31,
  ZwOpenKey x25 etc., concentrated in PAGE_K registry-service module (sample fn 0x141ad6f00).
  Open: full ~92-entry extraction (CFG-aware dataflow needed), final table storage, exact reader
  loop. Doc 06 §6: 34 ✅ / 0 ⚠️.
- **Round 70 additions (this pass):** harsh full-verification pass over all docs (four parallel
  auditors: per-doc groups 00–25 / 26–51 / 52–76 + cross-doc/privacy). Corrections applied, each
  verified against ground truth first:
  1. §6 matrix gained the two rows above (kernel-registry settings surface, docs 74/76; artificial
     blocks, doc 75) — Rounds 68/69 tallies (33/34) had incremented without matrix rows; the rows
     now exist and the matrix stands at **34 ✅ / 0 ⚠️**, making those tallies correct retroactively.
  2. "208/208 classified" → **207/207** (doc 06 §6, doc 10 title/§1/conclusion, README): the TSV
     has 207 data rows (166 dll + 28 exe + 6 so + 5 bin + 1 sys + 1 cat), and its file set is
     byte-identical to the actual `Display.Driver` binary-type files (diff verified). "208" was an
     off-by-one (header-row count). "206 non-asset binaries" (doc 06 §1, doc 08) is correct:
     207 entries − 1 `.cat` catalog.
  3. doc 08 §5 breakdown "(166 .dll, 28 .exe, 6 .so, 5 .bin)" summed to 205 — added the missing
     "1 .sys" (`nvlddmkm.sys`) so it sums to 206. "286 entries" re-verified: 272 files + 14 folders.
  4. doc 40 title "four compiler libraries — 14 knobs" → "five … 16 names (14 driver knobs +
     MAKEFLAGS/TERM)": its own table lists five libraries and §3 lists 16 names; README already
     said five/16.
  5. doc 69 §2 got an appended correction note: its standing table (201 proven / 134 unresolved /
     "2 standing") predates doc 72's ARM64EC resolution; final is 262 + 74 = 336. Old text kept
     verbatim per the no-silent-edits rule.
  6. README: retractions count 7 → 11 (matches its own §8 table), stale "40 reports" → 76,
     audit-matrix row 32 → 34, §13 got an explicit carve-out that vendor build-machine usernames
     inside quoted PDB-path evidence are findings, not privacy leaks.
  7. Known historical drift, noted not rewritten: round-log entries 5–8 are out of numeric order
     and Round 5's tally (29 ✅ / 1 ⚠️) is the only non-zero ⚠️ in the log, superseded by Round 8.
     Tally convention: "Doc 06 §6: N ✅" = the §6 matrix's ✅ row count at that round.
  Doc 06 §6: 34 ✅ / 0 ⚠️.
- **Round 71 additions (this pass):** the harsh full-verification pass completed — four parallel
  auditors (per-doc groups 00–25 / 26–51 / 52–76 + cross-doc/privacy). Cross-doc batch (7 ERROR /
  2 WARN / 2 STYLE) was fixed in Round 70 (`45b6091`). This round applied the per-doc findings:
  every ERROR verified against ground truth first, then fixed in place (single-line anchors) or via
  appended correction blocks (house model). Highlights:
  - Arithmetic/factual: doc 01 table-base formula (+0x740 step restored); doc 04 symbol address
    0x317420→0x307420 (nm-verified against our 620.85.02 `nv-kernel.o_binary`); gsp-rpc-table.txt
    header (NUM_EVENTS = idx 280, not 281); doc 07 "17"→19 libraries; doc 08 container sha256
    prefixes un-swapped (TSV-verified); doc 14 five-address enumeration (16+15+13+16+14=74);
    doc 21 `FUN_000013d8` RVA 0x23c078→0x23c478 (linear-map verified); doc 24 "every export calls
    both" → 767/766 split + callee-count relabels + nvml residual bucket; doc 40 "three"→"six"
    groups; doc 41 seven→eight NVCL (enumeration-verified) + seven→six hashed; doc 45 "~5 KB"→3 KB
    (0xC00); doc 49 "93 resolved"→45 (§2's own table); doc 54 thermal refs doc 44→doc 56; doc 62
    "143 MATCH"→99 (doc 51's x64 tracker); doc 65 others-cell 12→8 (reconciles its own 47/0/46
    headline + doc 66's breakout); doc 69 x64 mismatch cell 2→1 (§1 resolves D3DX) + addendum
    citation §3/≥195→§2/201; doc 73 lead version aligned to 621.12; doc 74 domain dedupes;
    doc 76 intro scoped to the builder half + ref-chain stated (134→116→98).
  - Supersession/contradiction blocks appended: docs 13/15 (gpucomp table counts — raw recount
    17/15/5/13/40/12 from our .so vs stated 16/15/13/13/16/14 vs doc 15's 17/17/15/18/15;
    addresses+first-functions cross-confirmed, counts flagged unreconciled), 18/19/20 (dispatcher
    interpretation superseded by docs 21/23/34; region accounting withdrawn; 742-bodies superseded),
    22/23 (12-call tallies reconciled to the per-site table; `0x23b3f8` provenance conflict recorded,
    dump gone), 27/28/29/30 (internal tally contradictions; doc 32 authoritative), 31/38 (the
    "terminal-region constants" claim not supported by docs 22/23/27 — downgraded to the compiler
    family; status-3 naming), 33 (byte-dump interpretation restated), 34 (cmn gloss flag), 36
    (0x596b6e0 vs asm 0x59646e0), 44/45 (96-vs-83 importers: 13 unaccounted, retained pending
    re-walk), 46 (1,555≠1,406+259; 1,010/978 unreconstructed), 59/60/63/65/66/67/70 (D3DX paper
    trail + totals-table residuals, all pointing at doc 72's authoritative 262+74=336), 73/74/76
    (corroboration-source and ref-chain clarifications).
  - Known-unreconciled, flagged not forced: gpucomp table counts (need the original counting
    script); docs 44/45's 96 importers (need a re-walk); doc 46's 1,555/1,010 figures (need
    agent-1's file set); doc 22's `0x23b3f8` provenance (dump ephemeral); doc 36's address (need
    the binary); doc 34's cmn transcription (need the binary). None affects a closed conclusion.
  - Privacy re-scan: clean (the 26–51 auditor confirmed `/home/kamal`, `kamal@kamal-HP` and email
    hits live only in gitignored `tools/pyenv/` + `tools/src-595.112.07/`, zero tracked-file hits).
  Doc 06 §6: 34 ✅ / 0 ⚠️.
- **Round 72 additions (this pass):** new `docs/77-reader-loop-and-census-correction.md` —
  closes doc 76 §6. The settings reader is isolated: the builder's true extent is
  `0x1417f6b48..0x1417f8fac`, and its **internal** 252-iteration read-or-default loop
  (`0x1417f874c`: 0x18-stride entries, PAGE_K value readers `0x141ad9fa8/f20/8a0` with a
  gated dual-backend split over the Zw* cluster) consumes the table. Caller chain verified:
  0x6dc8 settings object stored at `[[adapter]+0x49B0]` — the lead's dest offset **verbatim,
  independently confirmed** (callers `0x14168da44`, `0x141809740`; readback `[obj+0x9d0]`).
  Doc 76 §4 corrected via addendum: the helper1/helper2 tail belongs to sibling `0x1417fa020`
  (capability-mask compiler), not the builder.
  **Census correction:** docs 74/76 tracked same-register `adrp+add` only; the corrected scan
  (different-register + mov propagation) finds 623 refs / 453 distinct VAs → 291 clean new
  names after fragment filtering → census ≈ **389** (not 98). Orbmu2k corroborations
  **3 → 37** (34 of the new names are the lead's published VRR values). New families:
  EnableGR ×36, EnableRID ×18, EnableDDC ×10, EnableDDW ×3, `NV_Modes`/`NV_CustModes`/
  `NV_TargetData`, MPO/Dmss ×5, RS2 ×4, VRDirect/JIT ×5, power-gating ×6, Mosaic ×5,
  KMD/RM bug-ID names ×5. Second builder confirmed (`0x14169ee90` region, `0x14164e`-page
  names, PAGE_K callees) — the settings-array pattern is instantiated per subsystem.
  Doc 74 + doc 76 carry correction addenda; the §6 matrix row is updated in place.
  Doc 06 §6: 34 ✅ / 0 ⚠️.
- **Round 73 additions (this pass):** new `docs/78-method-audit-and-flagged-rewalks.md`.
  (1) **Blind-spot audit closed**: the doc-77 same-register tracker bug was unique to the
  kernel-settings layer — NVOMEGA 527 (whole-blob transform decode), GSP-RPC 281 (direct
  table dump), Linux env 848/809 (byte-exact `e8` + RIP-lea), Windows env 1,493
  (`wincensus-arm.py` tracks BOTH add forms + mov propagation), Windows registry 2,164
  (`agent2-regcensus.py` both forms + clobber-pop) are all method-verified unaffected.
  (2) **gpucomp tables re-walked** (sentinel-terminated runs from our .so: 17/15/5/13/40+/12;
  GLSPIRVC=13 triple-confirmed; docs 13/15 counts were region-rule artifacts). (3) **96-vs-83
  resolved**: fresh independent import scan reproduces exactly 96 importers (x86 20 / x64 37 /
  arm64 39); doc 44's arch table was a non-exhaustive breakdown (13 outside its rows).
  (4) **Doc 46's figures settled from ground-truth JSON**: sites 2,164 ✓, arg2 1,406 ✓,
  arg3 259 ✓; the "1,555" headline was a transcription error → 1,665 recovered args;
  249 distinct names per `agent2-envnames.json`. Docs 44/46/13 carry correction addenda.
  Still open (recorded): doc 22's `0x23b3f8` (dump lost, permanent), doc 34's cmn gloss +
  doc 36's address conflict (need targeted re-walks), doc 77 §6's ~234 entries' defaults.
  Doc 06 §6: 34 ✅ / 0 ⚠️.
- **Round 73 addendum:** doc 36's `0x596b6e0`-vs-`0x59646e0` conflict adjudicated against
  `nvwgf2umax.dll` (three `adrp #0x5964000`+`ldr [x8,#0x6e0]` sites; no `0x596b000` adrp in
  the window) — the asm was right, the body text was a transcription error; fixed in place +
  addenda in docs 36/78. Doc 06 §6: 34 ✅ / 0 ⚠️.
