# The Windows PE knob census — 887 env-lookup sites, 248 distinct names

Date: 2026-12-13. Closes the limit doc 41 §7 declared (*"The Windows PE side was not re-censused
with this method"*). Method: IAT-xref census over the `Display.Driver` payload (205 files),
the Windows analogue of docs 40/41's Linux `getenv` census.

## 1. Method (per architecture, each verified on a known case first)

Survey: 96 of the 205 binaries import an environment-lookup API
(`GetEnvironmentVariableA/W`, CRT `getenv`). Per-architecture call resolution:

| arch | count | how calls resolve | argument recovery | validated on |
|---|---|---|---|---|
| x86 (17) | `call [abs]` (`ff 15`) to IAT slot | windowed disassembly before the call; `push imm` / `mov reg,imm` | `nvcuda32`: 37 sites |
| x64 pure (9, no `.a64xrm`) | `call [rip+disp]` (`ff 15`) direct, plus `jmp [rip]` thunks (`ff 25`) called via `e8` | **byte-exact** `lea rcx/rdx,[rip+d32]` (`48 8d 0d/15`) ending at the call — windowed back-disassembly failed here; byte-exact recovered 45/64 | `nvcudadebugger`: `lea rcx,[rip+…]` → `CUDA_COREDUMP_SHOW_PROGRESS` |
| ARM64 (33 pure) | `adrp/add/ldr reg,[IAT]; blr reg` | register-value tracking over the fixed-width stream (`adrp`→page, `add`→address, `ldr`→slot/function, `mov` copies); arg1 = `x0` | `nvcudaa64`: 237 sites |
| ARM64EC hybrids (24) | — | **0 sites found in the ARM64 stream** (see §4) | — |

Two traps found and documented in the process:

1. **`nvcuda64.dll`'s `.text` is mixed ARM64EC code** — linear x64 disassembly desyncs (its
   "top e8 target" disassembled as garbage), and there are no `e8`/`jmp` references to its import
   thunks at all; its `.hexpthk` section holds hotpatchable entry thunks (`mov rax,rsp; …; jmp …`).
   x64-side census of EC hybrids needs `.pdata`-bounded disassembly, not linear scans.
2. **Capstone ARM64 stops at the first undecodable word** (`udf` padding between functions) unless
   `skipdata=True` — without it, `nvcudaa64` yielded 3 `blr` in 6.5 MB; with it, 29,188.

## 2. Results

| set | binaries | sites | literal | anchor examples |
|---|---|---|---|---|
| x86 | 17 | 148 | 109 | `nvcuda32` 37/29, `nvopencl32` 42/34 |
| x64 pure | 9 | 64 | 45 | `nvcudadebugger` 23/20, `nvmemmapstoragex` 13/5 |
| ARM64 | 33 pure + 24 EC | 675 | 586 | `nvcudaa64` 237/227, `nvopencla64` 257/252, `nvwgf2umax` 26/6 |
| **total** | **96 importing** | **887** | **740** | **248 distinct literal names** |

**207 of the 248 names appear nowhere in docs 00–43.** The Windows binaries read a substantially
larger knob surface than the Linux libraries: compare 248 distinct here against the Linux census's
~90 names in the five compiler libs (doc 40) / ~120 across the whole set (doc 41).

### Notable new names

- **Hashed channels, dozens**: `CUDA_03b69110`, `CUDA_1826b2cf`, … (29 in `nvcudaa64` alone),
  plus `NVDRS_57cfcd47` (present in both `nvcuda32` via W and the x64 set) — the same
  build-tagged-channel pattern as Linux's `CUDA_<hex>` family (doc 41), but far larger.
- **`CUDA_AMODEL_*`** (13+): `CUDA_AMODEL_GPC_NUM_OVERRIDE`, `CUDA_AMODEL_TPC_NUM_OVERRIDE`,
  `CUDA_AMODEL_SINGLETON_MASK`, `CUDA_AMODEL_SKYLINE`, `CUDA_AMODEL_VA_ALIGNMENT`,
  `CUDA_AMODEL_VIDMEM_SIZE`, `CUDA_AMODEL_TOPOLOGY_FILE`, `CUDA_AMODEL_P2P_SOCKET_CONFIG`,
  `CUDA_AMODEL_SPA_VERSION`, `CUDA_AMODEL_USE_DLMOPEN`, `CUDA_AMODEL_DLL`, `CUDA_AMODEL_GPU`,
  `CUDA_AMODEL_ASYNC_MODE` — an abstract-machine-model configuration surface.
- **`NV_CUDA_*`** (x64): `NV_CUDA_DISABLE_BREAK_ON_LAUNCH`, `…_PARALLEL_LAUNCH`,
  `…_PARALLEL_MEMCPY`, `…_PARALLEL_MEMSET`, `…_WORKER_THREAD_POOL`, `NV_CUDA_EXECUTABLE_NAME`,
  `NV_CUDA_LAUNCH_STACKS_LEVEL`, `NV_CUDA_START_SUSPENDED`, `NV_CUDA_THREAD_POOL_WORKERS_COUNT`.
- **`CUDBG_*`**: `CUDBG_GRAPHS_DATA_SIZE_KIB`, `CUDBG_PATCH_RAM_SIZE_KIB`,
  `CUDA_COREDUMP_SHOW_PROGRESS`.
- **Nsight injection**: `NV_NSIGHT_INJECTION_PORT_BASE`, `…_PORT_RANGE_BEGIN/END`,
  `NV_TPS_LAUNCH_ENV_HASH`, `NV_TPS_LAUNCH_UUID`, `NV_USE_NAMED_PIPES`.
- **OpenCL**: `NVCL_DISABLE_PIC`, `NVCL_LOCAL_WORK_SIZE_CAP`,
  `NVCL_LOCAL_WORK_SIZE_LOWER_THRESHOLD` (also Linux-side unknown), `OCL_ICD_ENABLE_TRACE`.
- **Driver/profile**: `NV_FMODEL_CHIP`, `NVIDIAWHITELISTED`, `NV_CONTAINER_TYPE`,
  `DX10MCCOMPATOVERRIDEVALUE`, `SHIM_MCCOMPAT`, `DISABLE_CE`, `NV_DIRECTAMODEL_SIMCLASS`,
  `NDERP_DEVID`, `NDERP_GPU_NAME`, `D3DXOptMagicNumber`, `D3DXVertexCacheSize`.
- **Standard Windows paths**: `APPDATA`, `PROGRAMDATA`, `USERPROFILE`, `TEMP`, `ProgramFiles`,
  `ProgramFiles(x86)`, `SystemDrive`, `allusersprofile` — cache/path resolution, not knobs.

## 3. Cross-checks against the Linux census (docs 40/41)

- Shared core: `CUDA_CACHE_DISABLE/MAXSIZE/PATH`, `CUDA_VISIBLE_DEVICES`, `CUDA_DEVICE_ORDER`,
  `CUDA_LOG_FILE`, `CUDA_INJECTION*_PATH`, `CUDA_MANAGED_FORCE_*` — the CUDA knob family is
  cross-platform; Linux reads more of the coredump/MPS set, Windows more of AMODEL.
- Windows-only families with no Linux counterpart found: `CUDA_AMODEL_*`, `NV_CUDA_*`, `CUDBG_*`,
  `NV_NSIGHT_INJECTION_*`, the 29-name hashed set in `nvcudaa64` (vs 7 on Linux).
- `NVOMEGA_KNOBS` / `LIBNVVM_DISABLE_CONCURRENT_API` do **not** appear on the Windows side via
  these APIs (the compiler DLLs' lookups recovered here are of different shape; `nvgpucompa64`
  yielded 6 sites/2 literal, `nvgpucomp64` 6/2, `nvgpucomp32` 2/0) — consistent with doc 39's
  finding being a Linux-library-local channel.

## 4. Limits

- **ARM64EC hybrids (24 binaries) contributed 0 sites.** Their environment lookups, if any, live in
  the x64-compatible code stream inside the mixed `.text`; a `.pdata`-bounded census is the correct
  tool and was not run. Every hybrid with a pure counterpart (`nvcuda64`↔`nvcudaa64`,
  `nvopencl64`↔`nvopencla64`, …) is covered indirectly; hybrids without one are a gap.
  **Closed in doc 45** — not via `.pdata` (entries interleave the two streams; coverage
  classification found only the ~5 KB thunk area as x64-stream) but via the EC dispatch-stub
  mechanism: stub → dispatch table → thunk → common dispatcher. 606 sites / 550 literal;
  one EC-only name (`CUDA_FORCE_PRELOAD_LIBRARIES`).
- 147 sites take a non-literal name (stack-built buffers, table loops — e.g. `nvgpucomp64`'s
  byte-copy loop into `[rbp-0x59]` before the call). Their names enter at runtime by construction.
- `ExpandEnvironmentStrings*` (template expansion, not name lookup) was surveyed in the import
  inventory but not censused — it expands `%VAR%` patterns in a different shape.
- Registry reads (`RegQueryValue*`) are the Windows analogue of half the knob surface and were not
  censused; a registry-knob census would need the same IAT-xref treatment.
- The census covers `Display.Driver`'s 205 files; `NVCPL`, `NvApp` and container-side binaries
  were not included.

## 5. Safety read

No new performance lever for the target laptop appears here either — these are Windows driver
knobs. The two families worth a maintainer's caution: the `NV_CUDA_DISABLE_*` switches (change
launch semantics; unknown side effects) and the hashed `CUDA_<hex>`/`NVDRS_…` channels (meaning
unknown, do not set). Everything else is diagnostics, paths, or workload-specific configuration.

## CORRECTIONS (2026-12-13, docs 45/46)

1. §3's "Windows-only" families (`CUDA_AMODEL_*`, `NV_CUDA_*`, `CUDBG_*`,
   `NV_NSIGHT_INJECTION_*`) exist on Linux too — `libcudadebugger` and 595 libcuda/opencl read
   them. The Windows-only claim survives only for scale (29 hashed channels in `nvcudaa64`).
2. §4's EC limit is closed by doc 45 (stub-map census, 606/550); distinct-name total is **249**,
   not 248 (`CUDA_FORCE_PRELOAD_LIBRARIES` is EC-only).
3. Registry channel censused in doc 46 §2.1: 2,164 sites, overlap with env = exactly 2 names.

## Verification-round notes (2026-12-27)
- §1/§2's "**96** of the 205 binaries import an environment-lookup API" does not reconcile with §1's
  arch table (17+9+33+24 = **83** binaries); 13 importers are unaccounted for — likely an x64-EC
  class implied by the "x64 pure (9, no `.a64xrm`)" exclusion but never censused. The 205 population
  = 166 dll + 28 exe + 6 so + 5 bin (doc 08's breakdown, excluding the `.sys` and `.cat`). The 96
  figure is retained pending a re-walk; doc 45 §4 repeats it.
- §2's ARM64 row ("33 pure + 24 EC | 675 | 586"): the 24 EC hybrids contributed 0 to the 675/586
  columns (§1/§4 say so); the row reads as if they contributed.
- §2's "~120 across the whole set (doc 41)": doc 41 states no set-wide distinct-name count (it
  reports 848 lookups / 809 literal); the complete-set distinct figure of 203 is doc 46 §2.4.

## Correction addendum (doc 78, 2026-12-27)

- The "**96** of the 205 binaries import an environment-lookup API" headline is **correct** —
  re-confirmed by a fresh independent import scan (195 MZ-PE files under `Display.Driver`:
  96 importers; by machine x86 20 / x64 37 / arm64 39).
- §1's arch table (17 + 9 + 33 + 24 = 83) is a **non-exhaustive breakdown**: 13 importers
  fall outside its rows (+3 x86, +4 x64-machine beyond the 9-pure+24-EC rows, +6 arm64
  beyond the 33-pure row). The rows were arch-class exemplars, not a partition.
- The "~205 files" population includes ~10 non-PE `.bin`/firmware members; the fresh PE-only
  count is 195. Importer totals unaffected.
