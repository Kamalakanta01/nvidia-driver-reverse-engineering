# Complete `getenv` census of the five compiler libraries — 16 names the audit never recorded (14 driver knobs + `MAKEFLAGS`/`TERM`)

Date: 2026-12-13. Closes the limit doc 39 §6 declared: *"Only this library was re-scanned; the other
members of the package were not re-extracted."*

## 1. Method (string-independent)

Doc 39 found two knobs by grepping for env-var-shaped names, which can only find what you already
guess. This pass inverts it: it finds **every call to `getenv`**, then recovers the argument.

1. Resolve `getenv` to a GOT slot via the `.rela.plt` relocations (`.dynsym` symbol `getenv`).
2. Find the PLT stub that `jmp`s through that slot.
3. Scan `.text` for `e8 rel32` whose target is that stub → every `getenv` call site, no names needed.
4. For each site, find the `lea rdi,[rip+d32]` (`48 8d 3d` / `8d 3d`) that ends exactly at the call
   and resolve its target; accept only if the bytes there are a printable ASCII C string.

Byte-pattern matching at the exact instruction boundary (rather than back-disassembling) matters:
decoding backwards from a call desyncs on x86 and produced false "<non-literal>" results in a first
attempt. The five libraries are x86-64 members of the same 620.85.02 `.run`
(`tail -c +160501 … | zstd -dc | tar -x -C pkg <exact member names>` — exact names, because a
wildcard matched two members and concatenated them, the trap doc 39 §1 documented).

## 2. Results

| library | size | `getenv` slot | call sites | literal names |
|---|---|---|---|---|
| `libnvidia-gpucomp.so.620.85.02` | 129,849,008 B (member 1) | `0x79fa610` | 25 | 23 |
| `libnvidia-nvvm.so.620.85.02` | 78,367,304 B | `0x2a06180` | 26 | 26 |
| `libnvidia-glcore.so.620.85.02` | 35,774,760 B | `0x21bc3d8` | 24 | 22 |
| `libnvidia-eglcore.so.620.85.02` | 33,248,816 B | `0x1f6e3a8` | 16 | 16 |
| `libnvidia-ptxjitcompiler.so.620.85.02` | 41,767,608 B | `0x27cc238` | 5 | 3 |
| **total** | | | **96** | **90** |

### `libnvidia-nvvm.so` (26/26)

```
LIBNVVM_DISABLE_CONCURRENT_API  NVVM_IR_VER_CHK (x2)  NVCL_ENABLE_PCH
NVCL_DISABLE_OPENCL_20_PREVIEW_DSE  LIBCLANG_OBJTRACKING (x2)  LIBCLANG_TIMING
LIBCLANG_DISABLE_PCH_VALIDATION  LLVM_OVERRIDE_PRODUCER  AS_SECURE_LOG_FILE
HOME  TMPDIR (x2)  PATH  PWD  TERM  COLUMNS  MAKEFLAGS  SCE_ORBIS_SDK_DIR  bar (x6)
```

`bar` (six sites) and the libraries' `PWD`/`TERM`/`COLUMNS`/`MAKEFLAGS` reads are inherited
LLVM/libclang code — LLVM's own debug/diagnostic plumbing, not NVIDIA knobs. `SCE_ORBIS_SDK_DIR` is
LLVM's PlayStation-Orbis toolchain probe, likewise inherited. That doesn't make the NVIDIA-specific
ones less real: `NVVM_IR_VER_CHK`, `NVCL_ENABLE_PCH`, `NVCL_DISABLE_OPENCL_20_PREVIEW_DSE`,
`LIBNVVM_DISABLE_CONCURRENT_API` all gate this build's behaviour.

### `libnvidia-glcore.so` (22/24)

```
__RM_ENABLE_VERBOSE_OUTPUT (x6)  __RM_NO_VERSION_CHECK  NV_PROFILE_TIMEOUT
NV_PROFILE_FILE_LIMIT  NV_PROFILE_SIZE_LIMIT  __GL_HEAP_ALLOC_LIMIT
NVENC_H264_VBV_HIGH_TARGET  MIG_DEVICE_UUID (x2)  HOME (x4)  TMPDIR  XDG_CACHE_HOME
"Platform settings" (x2)
```

### `libnvidia-eglcore.so` (16/16)

Same set, minus `TMPDIR`/`XDG_CACHE_HOME`/`__GL_HEAP_ALLOC_LIMIT`/`"Platform settings"`.

`"Platform settings"` is a real `getenv` argument — a GL config lookup by that literal name, not an
environment variable anyone would set. Recorded as observed, not recommended.

### `libnvidia-ptxjitcompiler.so` (3/5)

```
FINALIZER_CUBIE (x2)  MAKEFLAGS
```

### `libnvidia-gpucomp.so` (23/25)

```
MAKEFLAGS (x3)  LLVM_IGNORED_ENV_VAR (x7)  NVVM_IR_VER_CHK (x2)  FINALIZER_CUBIE (x2)
NVOMEGA_KNOBS  LIBNVVM_DISABLE_CONCURRENT_API  FINALIZER_USE_LEGACY_ELF_BUILDER
LLVM_OVERRIDE_PRODUCER  HOME  PATH  PWD  TMPDIR (x2)
```

`LLVM_IGNORED_ENV_VAR` (7 sites) is LLVM's deliberate no-op slot used by its `getenv`-stubbing tests
— reads it and ignores the value; it is not a behaviour switch.

### The 6 non-literal sites

Sites where the name is not a literal at the call (`glcore` `0xa0ae89`, `0xa0db79`; `ptxjit`
`0x1d22c50`, `0x1d4b7cb`; `gpucomp` `0x1ac2a70`, `0x27420ec`) all follow the same shape:

```asm
mov rdi, qword ptr [rbp + 0x300]   ; name loaded from a struct/array slot
test rdi, rdi
je   …                             ; NULL = skip
call <getenv>
mov  rsi, rax                      ; then handed to a string helper
```

i.e. a generic `getenv_slot(name_from_table)` wrapper, not a distinct knob. The literal sites above
are where the names enter, so the census is complete for *names*; only the *count* of table-driven
lookups is approximate.

## 3. What is new versus the audit

Checked each name against every doc: `__RM_NO_VERSION_CHECK`, `NV_PROFILE_FILE_LIMIT`,
`NV_PROFILE_SIZE_LIMIT`, `NV_PROFILE_TIMEOUT`, `XDG_CACHE_HOME`, `NVENC_H264_VBV_HIGH_TARGET`,
`MIG_DEVICE_UUID`, `LIBCLANG_TIMING`, `LIBCLANG_DISABLE_PCH_VALIDATION`, `NVVM_IR_VER_CHK`,
`NVCL_ENABLE_PCH`, `NVCL_DISABLE_OPENCL_20_PREVIEW_DSE`, `AS_SECURE_LOG_FILE`, `FINALIZER_CUBIE`,
`MAKEFLAGS`, `TERM` — **all absent from docs 00–39** before this doc. (`MAKEFLAGS`/`TERM` are
build-environment variables rather than driver knobs; the title's "14 knobs" counts the
driver-specific ones — count convention fixed in the verification round.) Only `__GL_HEAP_ALLOC_LIMIT`
(3 docs) and `__GL_SHADER_DISK_CACHE_*` (doc 07) were already recorded.

So doc 07's "verified in 17 closed libraries" inventory was a **sample that read as a census**: it
found the `__GL_*` family because that is the family one expects in a GL driver. The new names split
into six groups:

| group | knobs | what the name says it does |
|---|---|---|
| RM diagnostics | `__RM_ENABLE_VERBOSE_OUTPUT`, `__RM_NO_VERSION_CHECK` | RM logging verbosity; **skip the RM/client version handshake** |
| profiling | `NV_PROFILE_TIMEOUT`, `NV_PROFILE_FILE_LIMIT`, `NV_PROFILE_SIZE_LIMIT` | bounds for an NV-driver profile dump (file count/size/timeout) |
| compiler | `NVVM_IR_VER_CHK`, `NVCL_ENABLE_PCH`, `LIBCLANG_*`, `FINALIZER_CUBIE`, `FINALIZER_USE_LEGACY_ELF_BUILDER`, `LLVM_OVERRIDE_PRODUCER`, `NVOMEGA_KNOBS`, `LIBNVVM_DISABLE_CONCURRENT_API` | IR version checking, precompiled headers, finalizer path selection, knobs channel, concurrent-API off switch |
| emulation/VM | `MIG_DEVICE_UUID` | pin MIG device identity for a process |
| encoder | `NVENC_H264_VBV_HIGH_TARGET` | H.264 VBV high-target override |
| path | `XDG_CACHE_HOME` | cache root (GL/EGL cache placement) |

## 4. Safety read for the live machine

The audit's rule is reversible changes only. Of the new names:

- **Safe to try (read-only diagnostics, no state):** `__RM_ENABLE_VERBOSE_OUTPUT=1` (extra kernel
  log lines), `NV_PROFILE_TIMEOUT` / `NV_PROFILE_FILE_LIMIT` / `NV_PROFILE_SIZE_LIMIT` (bound a
  profile dump). Worst case is log noise or an absent file.
- **Do not set without a reason:** `__RM_NO_VERSION_CHECK` disables a compatibility handshake —
  the one knob here that can turn a mismatch into undefined behaviour. Not a performance knob.
- **Rejected for performance:** `FINALIZER_CUBIE`, `FINALIZER_USE_LEGACY_ELF_BUILDER`,
  `LLVM_OVERRIDE_PRODUCER`, `NVOMEGA_KNOBS`, `LIBNVVM_DISABLE_CONCURRENT_API` change *code
  generation* or *library concurrency*, not clocks. Malformed values break shader compilation
  (doc 39's recorded limit).
- `MIG_DEVICE_UUID` / `NVENC_H264_VBV_HIGH_TARGET` / `XDG_CACHE_HOME` are workload-specific; no
  effect on a GTX 1650 Max-Q gaming workload.

None of this changes doc 03's ranked levers: persistence mode, power/clocks, and the GL shader cache
are still the levers with a mechanism that pays.

## 5. Limits

- 6 of 96 call sites take their name from a table (structure above); the table contents were not
  dumped, so a name used *only* through that path would be missed. The literal sites' coverage of
  the same wrappers makes this unlikely, not impossible.
- `getenv` is the only lookup API scanned. A library reading `/proc/self/environ` or taking an env
  pointer from a caller (e.g. the CUDA runtime handing names down) is outside this census.
- Values and syntax for all of these were not recovered; only that each name is looked up.
- `libcuda.so`, `libnvoptix.so`, the 32-bit members and the `libnvidia-nvvm70` shim were **not**
  scanned in this pass. **Closed in doc 41**, which extends the census to every user-mode member of
  the package (both architectures; 848 lookups / 809 literal total) and retracts doc 07's "libcuda
  has no env knobs".

## Verification-round notes (2026-12-27)
- The group table's "compiler" row lists `NVOMEGA_KNOBS` and `LIBNVVM_DISABLE_CONCURRENT_API` under
  new names although doc 39 recorded them; they belong to the census counts, not to the new-to-audit
  list (§3's 16 names are the new ones).
- §2's eglcore row: the printed subtraction (22 − TMPDIR − XDG_CACHE_HOME − __GL_HEAP_ALLOC_LIMIT
  − 2 × "Platform settings") gives 17 literal sites, but the table says 16 — one exclusion is
  unstated. Flagged.
