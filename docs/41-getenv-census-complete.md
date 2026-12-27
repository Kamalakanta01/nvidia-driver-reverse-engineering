# The knob census completed — every user-mode member of 620.85.02, both architectures

Date: 2026-12-13. Closes the limits doc 40 §5 declared ("`libcuda.so`, `libnvoptix.so`, the 32-bit
members and the `libnvidia-nvvm70` shim were not scanned in this pass") — **and retracts doc 07's
central claim about libcuda**.

## 1. Method additions over doc 40

Doc 40's scanner assumed x86-64 PLT layout. The remaining members needed three more mechanisms,
each verified against the binary it applies to:

1. **i386 non-PIC direct calls.** `libcuda`, 32-bit `glcore` and `eglcore` do not import `getenv`
   through `.rel.plt` at all — every call site carries its own `R_386_PC32` relocation in `.rel.dyn`
   (libcuda: 100 of them). Site address = `r_offset − 1`.
2. **i386 PIC.** `32/libnvidia-nvvm` (25 sites), `32/libnvidia-gpucomp` (24) and
   `32/libnvidia-ptxjitcompiler` (1) call through `.plt`, whose entry *i* sits at
   `plt_start + 0x10 + 0x10·i` (verified: `.plt` = 16-byte PLT0 + 16-byte entries; `32/libcuda`'s
   2-entry `.plt` is 0x30 B). The argument is then a GOT-relative reference: `lea reg,[ebx − disp]`
   with `ebx` = `_GLOBAL_OFFSET_TABLE_` — `.got.plt` when present, `.got` otherwise
   (nvvm32: `0x39b3b9c`; gpucomp32: `0x9f3a000`). String address = `GOT − disp`; validated 7/7
   printable on sampled disps from both libraries before trusting it.
3. **Boundary-windowed argument recovery.** The naive "look for `push imm32` just before the call"
   byte pattern produced false literals (`-c=%d`, `85.02`, `CUDA`) from misaligned parses
   (14/100 correct on 32-bit libcuda). The fix: try every parse of the last 96 bytes that ends
   exactly at the call, take the longest contiguous one, then scan its last 14 instructions for
   `push imm`, `mov/lea reg,imm`, or the GOT-relative `lea` (95/100).

## 2. Results

| library | arch | size | `getenv` lookups | literal | anchor |
|---|---|---|---|---|---|
| `libcuda.so.620.85.02` | x86-64 | 101,136,808 | 107 | 104 | GOT `0x606f420` |
| `libnvidia-opencl.so.620.85.02` | x86-64 | 96,742,384 | 117 | 113 | GOT `0x5c3e418` |
| `libnvidia-tileiras.so.620.85.02` | x86-64 | 107,412,480 | 18 | 15 | GOT `0x64e72e8` |
| `libnvoptix.so.620.85.02` | x86-64 | 81,217,120 | 77 | 73 | GOT `0x4c81598` |
| `libnvidia-nvvm70.so.4` | x86-64 | 24,829,456 | 16 | 16 | GOT `0x193bba8` |
| `libnvidia-vksc-core.so.620.85.02` | x86-64 | 11,527,768 | 14 | 14 | GOT `0xac5330` |
| `libnvidia-glvkspirv.so.620.85.02` | x86-64 | 10,646,096 | 7 | 7 | GOT `0x989380` |
| `libnvidia-ngx.so.620.85.02` | x86-64 | 5,435,680 | 19 | 19 | GOT `0x52c430` |
| `libnvidia-ml.so.620.85.02` | x86-64 | 3,003,600 | 58 | 56 | GOT `0x25b8f8` |
| `libGLX_nvidia.so.620.85.02` | x86-64 | 1,216,064 | 2 | 2 | GOT `0x125018` |
| `libEGL_nvidia.so.620.85.02` | x86-64 | 1,189,840 | 7 | 5 | GOT `0x10e018` |
| `libnvidia-api.so.1` | x86-64 | 828,712 | 8 | 8 | GOT `0xc8170` |
| `libnvidia-glsi.so.620.85.02` | x86-64 | 603,080 | 15 | 15 | GOT `0x93020` |
| `libnvidia-cfg.so.620.85.02` | x86-64 | 426,944 | 8 | 7 | GOT `0x65948` |
| `libnvidia-fbc.so.620.85.02` | x86-64 | 360,240 | 74 | 74 | GOT `0x58018` |
| `libnvidia-encode.so.620.85.02` | x86-64 | 305,944 | 2 | 2 | GOT `0x4b018` |
| `libnvidia-gtk2.so` / `gtk3.so` | x86-64 | ~1.4 MB each | 6 + 6 | 12 | `XF86CONFIG` ×3 each |
| `libnvidia-tls.so`, `libnvidia-opticalflow.so` | x86-64 | 86,352 | 0 | — | no `getenv` relocation |
| `32/libcuda.so.620.85.02` | i386 | 27,450,532 | 100 | 95 | 100× `R_386_PC32` in `.rel.dyn` |
| `32/libnvidia-glcore.so` | i386 | 31,697,412 | 21 | 19 | 21× `R_386_PC32` |
| `32/libnvidia-eglcore.so` | i386 | 28,992,256 | 20 | 18 | 20× `R_386_PC32` |
| `32/libnvidia-nvvm.so` | i386 PIC | 94,764,768 | 25 | 25 | `.plt` idx 130, GOT `0x39b3b9c` |
| `32/libnvidia-gpucomp.so` | i386 PIC | 168,756,920 | 24 | 20 | `.plt` idx 74, GOT `0x9f3a000` |
| `32/libnvidia-ptxjitcompiler.so` | i386 PIC | 57,012,300 | 1 | 0 | `.plt` idx 60, stack-sourced arg |
| **this doc** | | | **752** | **719** | |
| doc 40 (five compiler/GL libs) | x86-64 | | 96 | 90 | |
| **user-mode set total** | | | **848** | **809** | |

## 3. What the new members read

**`libcuda.so` (x86-64, 104 literal names)** — the flagship correction. Doc 07 recorded
`libcuda.so (101 MB, 608 cu* exports) has none — CUDA tuning goes through API attributes`. It reads
104 distinct env names:

```
CUDA_VISIBLE_DEVICES  CUDA_DEVICE_ORDER  CUDA_CACHE_DISABLE  CUDA_CACHE_MAXSIZE  CUDA_CACHE_PATH
CUDA_COREDUMP_FILE  CUDA_COREDUMP_GENERATION_FLAGS  CUDA_COREDUMP_PIPE
CUDA_ENABLE_COREDUMP_ON_EXCEPTION  CUDA_ENABLE_CPU_COREDUMP_ON_EXCEPTION
CUDA_ENABLE_USER_TRIGGERED_COREDUMP  CUDA_DEVCODE_CACHE  CUDA_DEVCODE_PATH
CUDA_MANAGED_FORCE_DEVICE_ALLOC  CUDA_MANAGED_FORCE_STREAM_ATTACH
CUDA_MPS_PIPE_DIRECTORY  CUDA_MPS_PROTOCOL_VERSION  CUDA_MPS_SERVER_INIT_DELAY_9c7ba3f4
CUDA_INJECTION64_PATH  CUDA_INJECTION_SHM_ALLOWED  CUDA_LOG_FILE
CUDA_NSIGHT_PERF_FORCE_DISABLE_CUDA_TRACING  CUDA_NSIGHT_PERF_FORCE_DISABLE_NVTX_TRACING
CUDA_PREFER_SPINLOCKS_ON_HOST  CUDA_AMODEL_ASYNC_MODE  CUDBG_INJECTION_PATH
CAN_FINALIZE_DEBUG  LD_LIBRARY_PATH  XDG_RUNTIME_DIR  __CUDA_DISABLE_FORWARD_COMPATIBILITY
__RM_ENABLE_VERBOSE_OUTPUT (×44)  __RM_NO_VERSION_CHECK (×9)
NV_PROFILE_{TIMEOUT,FILE_LIMIT,SIZE_LIMIT}  FINALIZER_CUBIE (×4)  FINALIZER_USE_LEGACY_ELF_BUILDER
```

plus **six hashed knob names** (five in the 64-bit build + one in the 32-bit build; originally printed "seven" — verification-round correction) — `CUDA_04137616`, `CUDA_36001518ea`, `CUDA_44288b76a0`,
`CUDA_7a3f9c2d`, `CUDA_df718344` (and `CUDA_7e4a9c2b` in the 32-bit build): per-build randomized
names, the same hash set recurring in `libnvidia-opencl`, so they are build-tagged channels rather
than user-facing knobs.

`libnvidia-opencl` reads the same CUDA set **plus **eight** `NVCL_*` knobs of its own (verification-round correction: eight are enumerated)**:
`NVCL_DISABLE_LOCAL_WORK_SIZE_OPTIMIZATION`, `NVCL_DISABLE_MAX_MEM_ALLOC_SIZE_CHECK`,
`NVCL_DISABLE_OPENCL_20_PREVIEW_DSE`, `NVCL_GEHC_OPTIMIZATION`, `NVCL_NVVM70_REVERT_UNROLL`,
`NVCL_OPTIMIZE_CALLBACK_LOGIC`, `NVCL_SUBMIT_ON_CALLING_THREAD`, `NVCL_SUBMIT_ON_WORKER_THREAD`.

**`libnvidia-ml.so`** — doc 07 said "(NVML — no env knobs)". It bundles **hwloc**: 41 `HWLOC_*`
names (`HWLOC_FSROOT`, `HWLOC_XMLFILE`, `HWLOC_SYNTHETIC`, `HWLOC_COMPONENTS`, …), plus
`NVSMI_PSTATE_LOCK`, `__RM_ENABLE_VERBOSE_OUTPUT` ×6 and `__RM_NO_VERSION_CHECK`.

**`libnvidia-fbc.so`** — 74 lookups: `NVTX_INJECTION64_PATH` ×64 and eight `NVFBC_*` knobs
(`NVFBC_FORCE_ALLOW_DIRECT_CAPTURE`, `NVFBC_FORCE_POST_PROCESSING`, `NVFBC_GL_SYNC_POINTS`,
`NVFBC_LOG_FILE`, `NVFBC_LOG_LEVEL`, `NVFBC_NO_CE`, `NVFBC_NO_WARNING`, `NVFBC_PERF_FILE`).
Doc 07 recorded fbc as carrying "only the tools-injection check".

**`libnvidia-ngx.so`** — 19: `__NGX_CONF_FILE`, `__NGX_DISABLE_DRIVER_FALLBACK` ×2,
`__NGX_DISABLE_UPDATER`, `__NGX_ENABLE_OVERRIDE_LOG_PATH`, `__NGX_LOG_LEVEL`,
`__NGX_LOG_PATH_OVERRIDE`, `__NVIDIA_CERT_STORE`, `__SYSTEM_CERT_STORE`,
`__OVERRIDE_FEATURE_DENY{,_CMSID,_DENY,_FEATURE}`, `NV_DIRECTAMODEL_SIMCLASS`,
`OPENSSL_ia32cap`, `__NV_SIGNED_LOAD_CHECK`.

**`libnvidia-tileiras.so`** (the TileIR compiler service, 107 MB) — 15: `CUDA_HOME`, `CUDA_PATH`,
`CUDA_ROOT`, `TILEIRAS_NVJITLINK_TRACE`, `SYM64_THRESHOLD`, `LLVM_DISABLE_SYMBOLIZATION`,
`LLVM_ENABLE_SYMBOLIZER_MARKUP`, `LLVM_SYMBOLIZER_PATH`, `LLVM_OVERRIDE_PRODUCER`.

**`libnvoptix.so`** — 73: `NVTX_INJECTION64_PATH` ×64, `SQLITE_TMPDIR`, `AS_SECURE_LOG_FILE`,
`LLVM_OVERRIDE_PRODUCER` (+ inherited LLVM plumbing).

**`libnvidia-nvvm70.so.4`** (the LLVM-7-era shim, dated 2026-02-07 in the package) — 16/16,
including `LIBNVVM_DISABLE_CONCURRENT_API` and `NVVM_IR_VER_CHK` ×2: the knob family doc 39 found in
620 already existed in a shim kept for old OpenCL runtimes.

**`libnvidia-vksc-core.so`** — 14: `MIG_DEVICE_UUID` ×2, the `NV_PROFILE_*` trio, `__RM_*`.
**`libnvidia-api.so.1`** — `NV_USE_CARVEOUT_MEM` + `__RM_*`. **`libnvidia-glsi.so`** — 15 incl.
`__NV_PRIME_RENDER_OFFLOAD{,_PROVIDER}`. **`libnvidia-encode.so`** — `NVENC_VBV_INIT_DELAY_NOCLAMP`.
**`libEGL_nvidia.so`** — 5 incl. `DESKTOP_EGL_SYNC_ON_CPU`, `EGL_PLATFORM`, `DISPLAY`.
**`libGLX_nvidia.so`** — exactly the two `__NV_PRIME_*` knobs doc 07 recorded. **`gtk2`/`gtk3`** —
`XF86CONFIG` ×3 each.

The `__RM_ENABLE_VERBOSE_OUTPUT` / `__RM_NO_VERSION_CHECK` pair appears in **nine** user-mode
libraries (44+6+6+6+6+1+1+1+1 = 72 call sites) — the RM handshake diagnostic channel is a
cross-cutting mechanism of the whole stack, not a glcore quirk.

## 4. The six table-driven sites (doc 40 §5) — traced

`glcore 0xa0ae89` and `0xa0db79`:

```asm
0xa0ae1e: lea rbp, [rip + 0x182313b]        ; rbp = 0x222df60  (.bss)
...
0xa0ae7d: mov rdi, qword ptr [rbp + 0x300]  ; name pointer from the registry
0xa0ae84: test rdi, rdi
0xa0ae87: je   0xa0aea9                     ; NULL entry = skip
0xa0ae89: call 0x2514b0                     ; getenv
0xa0ae8e: mov rsi, rax                      ; value -> string helper
```

and the second site iterates the same registry with a 0x20-byte stride
(`shl rbx,5; add rbx,rbp; … call getenv … mov byte [rbx+0x10],1`), bounded by a count global at
`0x222dd18` (both in `.bss`, no file bytes). The registry is **populated at runtime** by the
platform-settings parser: the code that fills it compares candidate keys with
`mov ecx,<len>; lea rdi,[rip→key]; repe cmpsb`, and the keys observed there include
`ThreadControl`, `f8cdd5`, `14507179`. So the non-literal sites are *runtime-supplied names*
(parsing `getenv("Platform settings")` and per-process settings), not a static knob table —
statically draining them is impossible by construction; the names enter through the grammar.

`ptxjit 0x1d22c50 / 0x1d4b7cb`: both are a **local `getenv` wrapper** (prologue at `0x1d4b7c0`,
`call getenv` with `rdi` = first parameter, tail-jump) — the name is the caller's, and the literal
call sites already enumerated are where names enter.

`gpucomp 0x1ac2a70 / 0x27420ec` and the 32-bit stack-sourced leftovers (`gpucomp32` ×4,
`eglcore32` ×2, `glcore32` ×2, `present` ×1): same shape (name from a stack slot or caller), left
unresolved — recorded, not hand-waved.

## 5. What this changes

| doc | said | corrected |
|---|---|---|
| doc 07 | `libcuda.so … has none — CUDA tuning goes through API attributes` | **104 literal names** (x86-64) + 95 (32-bit); the `CUDA_*` family is exactly env-tuned |
| doc 07 | `libnvidia-ml.so … (NVML — no env knobs)` | bundles **hwloc**: 41 `HWLOC_*` + `NVSMI_PSTATE_LOCK` |
| doc 07 | `libnvidia-rtcore.so … none` | 10 literal (`CUDA_DEVCODE_*`, `AS_SECURE_LOG_FILE`, …) |
| doc 07 | fbc/present carry "only the tools-injection checks" | `libnvidia-fbc`: **74** (`NVTX_INJECTION64_PATH` ×64 + 8 `NVFBC_*`) |
| doc 40 §5 | four member classes "not scanned in this pass" | scanned here; the user-mode census is now **848 lookups / 809 literal** across 24 x86-64 + 6 i386 members |

New names the audit had never recorded (beyond doc 40's 16): the whole `CUDA_*` documented family,
`CUDA_AMODEL_*`, seven hashed `CUDA_<hex>` channels, `NVCL_*` (8), `NVFBC_*` (8), `HWLOC_*` (41),
`NVSMI_PSTATE_LOCK`, `__NGX_*` (8), `__OVERRIDE_FEATURE_DENY*`, `__NVIDIA_CERT_STORE`,
`__SYSTEM_CERT_STORE`, `OPENSSL_ia32cap`, `XF86CONFIG`, `DESKTOP_EGL_SYNC_ON_CPU`, `EGL_PLATFORM`,
`DISPLAY`, `NV_USE_CARVEOUT_MEM`, `NVENC_VBV_INIT_DELAY_NOCLAMP`, `CUDA_HOME/PATH/ROOT`,
`TILEIRAS_NVJITLINK_TRACE`, `LLVM_SYMBOLIZER_PATH`, `LLVM_DISABLE_SYMBOLIZATION`,
`LLVM_ENABLE_SYMBOLIZER_MARKUP`, `SYM64_THRESHOLD`, `NV_DIRECTAMODEL_SIMCLASS`, `XDG_RUNTIME_DIR`,
`CUDBG_INJECTION_PATH`, `SQLITE_TMPDIR`, `NVTX_INJECTION64_PATH`.

## 6. Safety read

- Still **no new performance lever** for the target laptop. The `NVCL_SUBMIT_ON_*` and
  `NVCL_DISABLE_*` knobs are OpenCL-workload-specific; `NVFBC_*` is capture-only;
  `HWLOC_*`/`OPENSSL_ia32cap` are bundled third-party code.
- `__RM_NO_VERSION_CHECK` now counts **14 call sites across nine libraries**. It disables the
  RM↔client version handshake everywhere it is set; doc 40 §4's warning stands and widens.
- The hashed `CUDA_<hex>` names are build-tagged channels with unknown semantics — do not set.
- `NVSMI_PSTATE_LOCK` sits in the NVML/nvidia-smi path; it is a finding to investigate, not to set.

## 7. Limits

- 13 sites across the set remain non-literal (stack/caller-sourced), enumerated in §4; their names
  enter at runtime by construction or from already-enumerated literal call sites.
- The platform-settings registry (`0x222df60`) was characterized structurally; its full key grammar
  was not enumerated (the `repe cmpsb` sweep also matches shader-language tokens, so a naive dump
  would overcount — only the parser region around `0x9ff4e1` is the settings grammar).
- `getenv` remains the only lookup API; `secure_getenv` does not appear in any `.dynsym` of the set
  (verified in doc 40 §1 for the five compiler libs, and no `.rela.plt`/`R_386_PC32` entry named it
  in this pass).
- The Windows PE side was not re-censused with this method (its import tables use
  `GetProcAddress`-free direct IAT imports; an IAT-xref census would be the analogue).
  **Done in doc 44**: 887 sites / 740 literal / 248 distinct names across the 96 importing
  `Display.Driver` binaries (x86 148/109, x64-pure 64/45, ARM64 675/586; ARM64EC hybrids
  contribute 0 via the ARM64 stream — their lookups, if any, are in the x64 stream).

## CORRECTION — all four are wrong on Windows too, in the other direction

Doc 41 retracted doc 07's Linux negatives (libcuda/ml/rtcore/fbc). The Windows census (doc 44)
shows the pattern was worse there: the Windows `nvcuda*`/`nvopencl*` binaries are the *tooling*
side's biggest knob readers (`nvcudaa64` 237 sites, `nvopencla64` 257), with 207 names absent from
docs 00–43 — including the `CUDA_AMODEL_*` family and 29 hashed channels in one DLL.

## CORRECTIONS (2026-12-13, doc 46)

1. §3 "reads 104 distinct env names" (libcuda) is wrong: 104 literal **call sites**, **45
   distinct names** (recount). §5's table row "104 literal names" should read likewise.
2. Totals are pkg-extraction-scoped: the full `.run` adds `libcudadebugger` (319/316) etc. →
   **1,010 sites / 978 literal / 203 distinct** (agent-1 census). `FINALIZER_*`, two `NVENC_*`
   knobs and four hashed `CUDA_<hex>` names are **620-only** — no-ops on the installed 595.
3. `FINALIZER_CUBIE` in gpucomp is a dump-to-file knob (`fopen(value,"wb")`), not "finalizer
   path selection" as §3 phrased it.

## Verification-round notes (2026-12-27)
- §3's lists vs §2's table counts: ngx 16 listed vs 19, tileiras 9 vs 15, fbc 72 vs 74, ml 49 vs
  58/56 — the lists are illustrative, not exhaustive; §2's table counts are the census.
- §2's table lacks rtcore/present rows that §5 reports (10 literal / ×1); "24 x86-64 + 6 i386
  members" reconciles only if those two are added as rows. The 848/809 totals sum without them —
  flagged, not re-walked.
- §7's "13 sites remain non-literal": matches neither §4's 15 discussed (11 unresolved) nor the
  table-implied 39 (848−809). The bucket definition was lost; flagged.
- Doc 44's "vs 7 on Linux" repeats the hashed-name miscount corrected here (six enumerated).
