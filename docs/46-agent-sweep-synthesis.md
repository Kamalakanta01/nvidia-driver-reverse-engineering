# Six-agent sweep synthesis — corrections, deltas, and the registry surface

Date: 2026-12-13. Synthesis of six parallel read-only subagent reports (cross-version delta,
registry census, power/clock path, shader-compile path, literature sweep, portability). Every
load-bearing claim below was **re-run by the main agent before inclusion**; claims that could not
be re-verified are graded and flagged. Corrections to earlier docs are appended to those docs
(never silently edited) and summarised in §1.

## 1. Corrections to earlier docs (verified)

| doc | was | now | evidence |
|---|---|---|---|
| 31 §2 | x64 `nvgpucomp64`: **9 tags**, DXILCOMP swapped for RTCORECP, order …HOSTTILE, LIBNVVMC, NGPUCNTL, DXILCOMP | **11 tags**: OCGASMCL, LLVMAPIS, NVVMCOMP, IFINALIZ, GLSPIRVC, HOSTTILE, **DXILCOMP**, LIBNVVMC, NGPUCNTL, **PROFAGGR**, **RTCORECP** | main-agent movabs recount of the dispatch at RVA `0x165b50`: `PMOCMVVN`… `PMOCLIXD@0x165d00` (DXILCOMP), `RGGAFORP@0x165dd5` (PROFAGGR), `PCEROCTR@0x165e1a` (RTCORECP) |
| 38 §2 | "x86 has every service x64 has, plus PROFAGGR"; DXILCOMP ordering differs from x64 | x64 also has PROFAGGR and the same DXIL-before-LIBNVVMC order; **x64 is the superset (11 vs 10)**. Doc 38's x86-internal enumeration (10 tags, no RTCORECP) stands | same recount + agent-6's x86 re-enumeration |
| 41 §3 | libcuda "reads **104 distinct** env names" | 104 literal **call sites**, **45 distinct names** | main-agent recount of the knobs4 output (45 name lines, 45 distinct) |
| 39 §4 | arch ladder list (26 entries) | **27**: `NVVM_ARCH_ADA_8_9` (between AMPERE_8_8 `0x51c3ea4` and HOPPER_9_0 `0x51c3ecb`) was omitted | agent-6 string census of both gpucomp builds |
| 39 §7 | "the `RUBIN` architecture string is absent from 595" | the **whole** `NVVM_ARCH_*` plain-string ladder is absent from installed 595 gpucomp (raw count 0), not just RUBIN | agent-1/agent-6 independent greps on the installed library |
| 39 §2/§7 | NVOMEGA lea site `0x4162fc4`; snippets show lea→call adjacency | lea starts at `0x4162fc3` (REX prefix); ~0x31 B of `[rsp+…]` stores sit between lea and call in both versions (620: lea `0x5150694` → call `0x51506cb`) | agent-1 capstone disassembly |
| 44 §3 | `CUDA_AMODEL_*`, `NV_CUDA_*`, `CUDBG_*`, `NV_NSIGHT_INJECTION_*` are Windows-only | they exist on Linux too — `libcudadebugger` (both 595 and 620) reads `NV_CUDA_DISABLE_*`, `NV_NSIGHT_INJECTION_PORT_*`, `CUDBG_*`; 595 libcuda/opencl read `CUDA_AMODEL_*` literally. Doc 41's extraction lacked cudadebugger | agent-1 census of `libcudadebugger.so` (595: 110 calls/107 lit; 620: **319/316**) |
| 44 §4 | EC hybrids: 0 sites, `.pdata`-bounded census needed | superseded by doc 45 (stub-map census, 606/550). Agent 2 independently confirms via the same mechanism for registry (454 EC sites) | doc 45; agent-2 census |
| 03 Tier 0 #1 | "default ~1 GB gets pruned → recompiles every launch"; 10 GiB raise recommended | **Not binding on this machine**: live cache is 154 MiB (15% of default), oldest entries 2026-06-13, no prune wipe observed. Bucket churn (orphaned per-app buckets), not size, is the observed pressure | agent-4 live measurement (`du`, mtimes, header census) |
| 03 | omits `/.nv/` path cap | **128 MiB forced cap** when the cache path contains `/.nv/` (595 glcore `0xfce7d8`, 620 `0xfdd225`) — below current live usage; default path already optimal | agent-4 disassembly of both glcore builds |
| 03 | CPU governor "already tuned" | **Stale**: live governor is `powersave` + EPP `power` on all 12 policies (`amd-pstate-epp`) — the agent-5 sysfs finding (doc 56 for thermal context; the "doc-44" citation was wrong — verification round), not doc 03's assumption. GameMode (installed, daemon **disabled**) would set `performance` on entry and undo it during compile storms | agent-5 live sysfs reads |
| 03 Tier 1 | `NVreg_EnablePCIeGen3`, `NVreg_MemoryPoolSize` as testable levers | Both are no-ops on TU117: EnablePCIeGen3 is Kepler-scoped ("completely unsupported", `nv-reg.h:314-321`); MemoryPoolSize is ESXi-only (`nv-reg.h:337-340`) | agent-6 + agent-3 source reads |
| 02 | "all `NVreg_*` in `nv-reg.h:1060-1114`"; 8 params named | Live `/proc/driver/nvidia/params` has **44 entries** (verified: `wc -l` = 44); `modinfo` declares 52 parms, 8 not exported. Doc 02 named only 8 | agent-5 live cat; main-agent line count agrees |
| 04 §2 | `0x20800a9a` "inferred (bare CTRL_PERF_BOOST string)" | `0x20800a9a` is `INTERNAL_PERF_BOOST_SET_2X` (`ctrl2080internal.h`, `kern_perf_boost.c:118` in 595 source); RPC 92 is the separate public-ctrl forwarding. Two layers, conflated in doc 04 | agent-3 source evidence |

## 2. New verified surface

### 2.1 Registry-knob census (agent 2; the last uncensused Windows channel)

91 of 153 PE binaries import registry-read APIs (`SHGetValue`: **0** importers — negative result).
**2,164 call sites**; recovered 205 distinct strict value names, 73 distinct key paths, 93 inferred
(subkey, value) pairs (proximity heuristic, not handle-proven — labelled as such).

- **`TdrLevel`** under `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`: the CUDA/OpenCL
  runtime's TDR check — 18 strict sites in 6 binaries (identical triplets in
  `nvcuda32/nvcudaa64/nvcuda64/nvopencl32/64/a64`). Main-agent spot-check of `nvcuda32 @0x10265cab`
  shows the name passed via a stack slot (`push [esp+0x20]`), so "strict literal" is one
  assignment-step removed; graded Medium-High. `TdrDelay`/`TdrDdiDelay`/`HwSchMode`: **0 sites**
  anywhere in user mode — those live in dxgkrnl/DWM.
- **Encoder/TDR knobs in the UMD** (key path unrecovered — preceding open has no literal):
  `NvEncDisableTDR`, `NvencPreemptionYieldTimeInUS`, `NvEncLLEnable`,
  `NvEncLLPriorityThreshold`, `VideoGPFifoControl`, `VideoPpeControl/Model/Thresh/LoadThresh`,
  `VideoOFAHW*`, `DecodeCtl`, `EncodeCtl`, `VideoLoggerControl`, `TraceLevel` — in `nvwgf2umax`,
  `nvd3dumax` and both EC twins. Names High confidence; hive location unknown.
- **NGX channel** under `SOFTWARE\NVIDIA Corporation\Global\NGXCore` (inferred pairs):
  `ShowDlssIndicator`, `ShowDlssWeights`, `NgxCubinDisableResourceCache`, `LogLevel`,
  `EnableConsoleLogging`, `EnableLogPathOverride`, `LogPath`, `CDNServerType`, `EnableOTA`,
  `OverrideFeatureDeny*`, `DisableDriverFallback`.
- **Cross-channel overlap with the env census is exactly 2 names**:
  `D3DXOptMagicNumber`, `D3DXVertexCacheSize` (both in `nvgames.dll`, read via env *and* registry
  under `SOFTWARE\Microsoft\Direct3D`). The other 203 strict registry names are registry-only.
- No registry analogue of a per-app frame-rate or power-policy lever was recovered.
  `PowerMizer` strings exist (nvcpl/nvml) with no linked registry site.
- `FlipMetering` (doc 44 §2-adjacent folklore): string present in `nvwgf2umax{,ec}`,
  `nvwgf2um`, `_nvngx{,_arm64}` but **zero recovered call sites** — do not list as a confirmed knob.

Dominant reads are plumbing (`InstallLocation`, `ImagePath`, `ProductName`, ICD keys), not tuning.

### 2.2 Power/clock ctrl census (agent 3; source-verified, counts re-grepped)

`ctrl2080perf.h` (595 source): **16** `NV2080_CTRL_CMD_PERF_*` defined, **13** dispatched on
Subdevice. Undispatched/dead: `GET_LEVEL_INFO` v1 (`0x20802002`, survives only as RPC 42),
`GPU_IS_IDLE` (`0x20802089`), `AGGRESSIVE_PSTATE_NOTIFY` (`0x2080208f`) — header-only in 595.

- **Boost chain** (doc 02 traced only the last link): public `PERF_BOOST 0x2080200a` → host handler
  → internal `BOOST_SET_2X 0x20800a9a`. Quirk: the 2X params struct declares `NvBool flags`, so
  `BOOST_1LEVEL(1)` and `BOOST_TO_MAX(2)` both collapse to boolean true on the host path.
- **`RATED_TDP` `0x2080206e/6f`** — the only plausibly-effective undocumented lever: clients
  RM/WAR/**GLOBAL(2)**/OS/PROFILE, actions incl. `FORCE_EXCEED(1)` (allow boost above rated TDP).
  Admin-gated (`kern_perf_pwr.c:111-140`). If the rated point equals the measured 50 W board cap
  (doc 03: Current=Requested=Default=Max=50.00 W), FORCE_EXCEED is a no-op here. Readback exists
  (`0x2080206e`); effect requires a live round-trip (user's machine, outside read-only remit).
- **`SET_AUX_POWER_STATE 0x20802092`** (envelope P0..P4): defined + handled; likely
  `NV_ERR_NOT_SUPPORTED` on this single-GPU notebook. Upgraded from doc 04's "inferred".
- **`NVSMI_PSTATE_LOCK` narrowed** (agent 3, high-confidence mechanics): sole `getenv` at
  `libnvidia-ml` `0x44fb8`, `strtol` + `cmp $1` gate returning `0x3e7` otherwise — but it gates
  exactly **one internal export-table setter** (single `NvU32` arg, entry `.data.rel.ro 0x255778`),
  **not** `nvmlDeviceSetGpuLockedClocks` (`0x52ec0`) or `SetPersistenceMode` (`0x44830`).
  Doc 41 §6's "do not set" stands; there is no reason to set it chasing locked clocks.
- NVPCF/CTGP actuation path (`0x20800ad2/ad3`, `NV0000_CTRL_CMD_SYSTEM_NVPCF_GET_POWER_MODE_INFO
  0x13b`) exists in Linux sources but is `nvidia-powerd`/SBIOS-gated; whether the 15-ec2xxx SBIOS
  exposes it is unproven statically. RPC 172 (`CTRL_PERF_LIMITS_SET_STATUS_V2`) has **no defined
  NV2080 ctrl ID** in any 595 header — do not invent one.

### 2.3 Live shader-cache measurement (agent 4)

`$HOME/.cache/nvidia`: **156 MiB du / 154.0 MiB apparent, 272 files** (136 `.bin`+`.toc` pairs,
24 dirs), mtimes 2026-06-13 → 2026-12-13. 94/136 pairs are 32 B header-only; 42 payload pairs hold
99.8% of bytes; top-4 bins = 75%. Headers: magic `CDVN`, u32 `@4 = 0x40000` uniform, `@8` has only
2 distinct values (partitioning the 11 app buckets 7-vs-4), `@16` = bucket id. **No plaintext driver
version in any file** (0/272) — version specificity, if any, is hashed into `@8`/`@16`.
**5,179 distinct program keys** across 7,684 records (≈33% cross-bucket duplication).

Knobs-file question **closed**: there is **no fixed path**. The chain in gpucomp 620
(function `0x5150640`) tries, in order: `NVOMEGA_KNOBS` env (lea `0x5150694`), the caller options
string (`[obj+0x158]`, label `NVVM option knobs`), then registry slot **77** via getter `0x2d6f320`
(`table[obj+0x10] + id*40`; sole entry-77 getter in `.text`); empty → no file read at all.
Filename-shaped regex over four libraries: **0 hits**. The `Failed to read knobs file '%s': %s`
string sits at RVA `0x6e6e430` (main-agent verified). `NVOMEGA_KNOBS` grammar partially recovered
from gpucomp's own help text: case-insensitive, `~`/whitespace separators, `{}` grouping, `Knob=value`
or bare=true, unknown names → `"Unrecognized knob name"`. Also: `FINALIZER_CUBIE` in gpucomp is a
**dump-to-file** knob (`fopen(value,"wb")` @`0x2751d50`, prints byte counts) — not "path selection"
as doc 40 phrased it; and `LIBNVVM_DISABLE_CONCURRENT_API` **serializes** compile work
(anti-performance for storms).

### 2.4 Cross-version delta (agent 1; 32 paired stems, 595↔620)

- **620-only**: `FINALIZER_*` family (gpucomp/libcuda/opencl/ptxjit), `NVENC_H264_VBV_HIGH_TARGET`,
  `NVENC_VBV_INIT_DELAY_NOCLAMP`, four hashed `CUDA_<hex>` channels, the whole `NVVM_ARCH_*` ladder,
  `TILEIRAS_NVJITLINK_TRACE`/`SYM64_THRESHOLD`. Setting these on the **installed 595 is a no-op**.
- **595-only**: `NVVMCCWIZ` (nvvm), tileiras' `PTX_KNOBS_PATH`/`MLIR_ENABLE_EVO`/
  `TILEIR_PREFER_TMA_FOR_LOAD_STORE`/`TILE_AS_DEBUG_UNLIMITED_SMEM`, `NV_SHADER_DEBUGGER_START_SUSPENDED`.
- **Big growers**: libcuda (91.5→101.1 MB, 83→104 literal sites), opencl (91→113),
  `libcudadebugger` (11.7→13.2 MB, 107→316 literal sites, `NVTX_INJECTION64_PATH` ×64→×267).
- **Unchanged**: nvvm70 shim (2 differing bytes), `libnvidia-ml` (58/56 both), fbc (74/74),
  opticalflow/tls (0 getenv both). GLES stubs **drop** `getenv` entirely in 620.
- Doc 41's "848/809" totals are **pkg-extraction-scoped**; the full `.run` adds cudadebugger
  (319/316) et al. → **1,010 sites / 978 literal / 203 distinct** for the complete 620 set.
  Doc 41's doc-07 corrections (libcuda/ml/rtcore/fbc "none") hold in 595 too.

### 2.5 Literature sweep additions (agent 5; primary-source graded)

- `VK_EXT_pipeline_creation_cache_control` (core since 1.3) and `VK_KHR_pipeline_binary` are
  **exposed by the proprietary ICD**; live properties: `pipelineBinaryInternalCache=true,
  …PrefersInternalCache=false` — app-managed caches (DXVK/VKD3D/Fossilize) are the lever, and no
  env var sets the fail-on-compile flags. `VK_NV_lookahead`: **does not exist** (dropped).
  `VK_NV_disk_cache_utils` is enumerated but its spec was unfetchable — semantics unverified.
- `DXVK_SHADER_CACHE_PATH` / `VKD3D_SHADER_CACHE_PATH` are the current names (the older
  `DXVK_STATE_CACHE*` were removed in DXVK 2.7; `DXVK_ASYNC` was never official). Wine/Proton-only;
  neither is installed here.
- **No sysfs GPU-boost lever exists on this SKU** (no NVIDIA hwmon; NVML/GSP-RPC only;
  "Notebook Dynamic Boost: Not Supported" live). `__NV_FORCE_*` family: **does not exist** — real
  Optimus knobs are `__NV_PRIME_RENDER_OFFLOAD{,_PROVIDER}` + `__VK_LAYER_NV_optimus`
  (already in the audit). Mesa switch (NVK+Zink) needs nouveau ⇒ reboot ⇒ rejected; llvmpipe
  fall-through risk is live (`lvp_icd.json` present) ⇒ pin `VK_ICD_FILENAMES` per launch.

### 2.6 Portability (agent 6)

- The `NVVM_ARCH_*` ladder is **gpucomp-only** (27 names in both gpucomp builds; 0 in tileiras/
  libcuda/nvvm/ptxjit/glcore). Other members encode arch numerically (`sm_20..sm_121` tables);
  libcuda ships SASS for sm_75+ only — no evidence of a Maxwell-era execution fallback on TU117.
- Tag counts by build: Linux x86-64 gpucomp **9**, Linux i386 **8** (no RTCORECP), Windows x86
  **10**, Windows x64 **11**, Windows ARM64 **11** (raw table; entry not walked — Medium).
- Doc 03 levers that transfer verbatim to Turing/Ampere: shader-cache envs, `-pm 1`, GL
  frontend knobs, sync/VRR knobs, Vulkan cache. TU117-specific (do not carry over):
  `EnablePCIeGen3`, `MemoryPoolSize`, sm_75 cache artifacts, "50 W no-headroom" conclusion.

## 3. Updated candidate table (main-agent synthesis)

| # | lever | mechanism | expected effect (this box) | reversibility | risk |
|---|---|---|---|---|---|
| 1 | Keep `__GL_SHADER_DISK_CACHE_*` at defaults (already optimal path/size); **never** point the path at `/.nv/` | 128 MiB cap below current 154 MiB use | Avoids a self-inflicted prune | n/a (do nothing) | Low |
| 2 | Optional uniform `__GL_SHADER_DISK_CACHE_SIZE` raise (e.g. 4 GiB), system-wide only | Insurance vs a future >1 GiB bucket | Unset | Low — but ~zero today (doc 03 corrected) |
| 3 | `__GL_SHADER_DISK_CACHE_FORMAT_COMPATIBILITY=1` (per-app experiment only) | Hypothesis: fewer orphaned buckets across format bumps | Unset | Low-Med — hash link unverified (agent 4) |
| 4 | `RATED_TDP` FORCE_EXCEED via `0x2080206f` (GLOBAL client) | Prevents GSP capping boost at rated point | Set DEFAULT back; readback `0x2080206e` | Low-Med — likely zero if rated = 50 W cap; admin-gated |
| 5 | Lock clocks `-lgc/-lmc` (unchanged) | Frametime consistency | Reset API | Med — heat soak on CPU-thermal-bound chassis; **not** gated by `NVSMI_PSTATE_LOCK` |
| 6 | Pin `VK_ICD_FILENAMES=nvidia_icd.json` per launch | Excludes llvmpipe/RADV fall-through | Remove env | Low |
| 7 | Leave GameMode daemon disabled | Avoids `performance` governor undoing the thermal fix (doc 56) during compile storms | `gamemoderun` per game | Low |
| 8 | Do **not** set: `LIBNVVM_DISABLE_CONCURRENT_API` (serializes), `FINALIZER_CUBIE` (dump IO), blind `NVOMEGA_KNOBS`, `__RM_NO_VERSION_CHECK`, `NVSMI_PSTATE_LOCK` (wrong target), registry RID/GR flags (unknown semantics) | — | — | Compile breakage / hangs |

No BIOS/reboot-gated lever is recommended (NVreg params, NVK switch, ReBAR — all reload-gated).

## 4. Windows grand totals (final)

| channel | sites | literal | distinct names |
|---|---|---|---|
| env (x86+x64+ARM+EC) | 1,493 | 1,290 | 249 (248 + `CUDA_FORCE_PRELOAD_LIBRARIES`) |
| registry | 2,164 | 1,555 recovered args (1,406 strict+lenient arg2, 259 arg3) | 205 strict value names |
| cross-channel overlap | **exactly 2 names** (`D3DXOptMagicNumber`, `D3DXVertexCacheSize`) | | |

## 5. Limits

- Agent 2's inferred (subkey, value) pairs are proximity-based; encoder-key hive paths unrecovered.
- Agent 3's TU117 support judgements are static inference (GSP tables decide at runtime); no ctrl
  was issued (read-only remit).
- Agent 4 did not measure compile timing; FORMAT_COMPATIBILITY→hash link and slot-77 setter open.
- Agent 1's "disappeared" tier-B names may still be read via table paths in 620 (string present).
- Agent 5's DXVK/vkd3d items are conditional on a Wine/Proton workload (none installed).
- Agent 6's ARM64 tag count is a raw-table observation (entry not walked).
- Real-game A/B measurement and applying any change remain the user's (unchanged open items ①②).

Doc 06 §6: 32 ✅ / 0 ⚠️ (corrections appended to docs 02/03/04/31/38/39/41/44 as noted).

## ADDENDUM (2026-12-13, doc 48) — §2.1 encoder key path recovered

The "UNRECOVERED (wrapper/dynamic)" hive path for the UMD encoder values is traced in doc 48:
`RegOpenKeyExW(HKLM=0xffffffff80000002 literal, <caller-supplied adapter path>, 0, 0x20019,
&hKey@[sp+0x38])` at `0x181022a4c` in `nvwgf2umax.dll`; `\REGISTRY\MACHINE\` prefix stripped if
present; single caller passes the path at struct `+0xb760`. All ~15 encoder values (incl.
`NvEncDisableTDR`) read from that one opened adapter key. §2.1's "key path UNRECOVERED" is
superseded accordingly; semantics remain unknown and the values should not be set blind.

## Verification-round notes (2026-12-27)
- §4's registry row "**1,555** recovered args (**1,406** strict+lenient arg2, **259** arg3)":
  1,406 + 259 = **1,665** ≠ 1,555. One of the three is miscounted; components retained verbatim,
  flagged for re-walk.
- §2.4's "full `.run` adds cudadebugger (319/316) et al. → **1,010 sites / 978 literal** / 203
  distinct": additions-only cannot reach 1,010 from the stated 848/809 base (848+319 = 1,167 >
  1,010). Agent-1's actual file set/bases were never restated; the 1,010/978/203 figures are
  retained as reported output, flagged as unreconstructed.

## Correction addendum (doc 78, 2026-12-27)

- §4's "**1,555** recovered args" is a transcription error. Ground truth (`agent2-perbin.json`,
  91 entries, summed): sites **2,164** ✓; arg2 **1,406** ✓ (strict 1,109 + lenient 297);
  arg3 **259** ✓ (strict 146 + lenient 113). Recovered args = **1,665** (strict 1,255); no
  combination of the persisted fields yields 1,555 (closest 1,552 = arg2 + strict3).
- Distinct recovered names: `agent2-envnames.json` holds **249** distinct names (name→arch
  map) — authoritative over the "205 strict + 93 inferred / 73 key paths" breakdown, which is
  not recomposable from the persisted data.
- §2.4's "1,010 sites / 978 literal" stays flagged unreconstructed (agent-1's reported output;
  file-set basis never restated; nothing persisted to re-derive from).
