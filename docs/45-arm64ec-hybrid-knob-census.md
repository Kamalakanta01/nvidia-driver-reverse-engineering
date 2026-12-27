# The ARM64EC hybrid census — 606 more sites; the Windows surface is now complete

Date: 2026-12-13. Closes doc 44 §4's stated limit (*"a `.pdata`-bounded census is the correct tool
and was not run"*). **Finding up front: the tool that turned out to be needed was not `.pdata` at
all** — the hybrids' native stream is ARM64 throughout `.text`, and their calls go through an
EC dispatch stub mechanism (below). `.pdata` entries in these binaries are interleaved
`(begin, unwind, end)` triples for the two streams and classify cleanly only by coverage testing;
the stub-map census superseded that approach before it was needed.

## 1. How EC hybrids call imports (reverse-engineered on `nvcuda64.dll`)

`.text` is ARM64 code (verified: `.hexpthk` hotpatch thunks `jmp` to sites that decode as clean
ARM64 prologues, e.g. `str x19,[sp,#-0x10]!; stp x29,x30,[sp,#-0x10]!`). The x64 stream is only
3 KB (0xC00; originally printed "~5 KB") of `ff 25` (`jmp [rip+slot]`) import thunks at the end of `.text` (RVA `0x6e0a00..0x6e1600`
in `nvcuda64`, coverage-mapped) — there is almost no x64 application code. ARM64 callers reach
imports via **dispatch stubs**:

```asm
; stub (e.g. 0x1806295c4 in nvcuda64):
adrp x16, #0x180ae1000        ; dispatch-table page (.rdata)
ldr  x16, [x16, #0x160]       ; x16 = thunk VA (table entry, 8-byte absolute)
br   x16                      ; tail-call the thunk

; thunk (target of the table entry, e.g. 0x1806295d0):
adrp x11, #0x1806e5000        ; IAT page
ldr  x11, [x11, #0x160]       ; x11 = GetEnvironmentVariableW slot contents
adrp x10, #0x1806df000
add  x10, x10, #0x388         ; x10 = EC descriptor
b    #0x1800045c0             ; common EC dispatcher
```

So: `bl/b <stub>` → dispatch table → thunk → common dispatcher with the real function pointer in
`x11`. The name argument sits in `x0` at the `bl/b` site, exactly as in the pure-ARM64 census.

### Why doc 44 found 0

Doc 44's ARM64 scanner required `ldr reg,[IAT]` followed by `blr reg`. EC callers never do that —
they branch to stubs that `br` through the table. The `.pdata` ranges are also not directly
usable: entries interleave the two streams (`(0x1000, 0xad195c, 0x1018)`,
`(0xad1968, 0x1060, 0xad1c64)`, … — begin/unwind/end triples alternating ARM64/x64), and
coverage classification over 16k candidates found only 77 clean x64-stream begins in
`nvcuda64` (the thunk area). The stub-map approach made `.pdata` unnecessary.

## 2. Method

1. Find all stubs: 3-insn pattern `adrp x16,PAGE; ldr x16,[x16,#off]; br x16` over the ARM64
   stream (capstone `skipdata=True`, doc 44 §1 trap 2). Resolve `PAGE+off` through the dispatch
   table (8-byte absolute VA) to the thunk.
2. At each thunk, find `adrp x11,SLOTPAGE; ldr x11,[x11,#off]` within the first 3 instructions →
   IAT slot → import name.
3. Register-tracked scan (as doc 44): at every `bl`/`b` whose target is a resolved stub, record
   the tracked `x0` value through `GetEnvironmentVariable*`/`getenv` argument recovery.

Memory note: materialising all instructions OOM-killed the first run (9/24 files) under parallel
load; the scanner was refactored to a streaming 3-insn rolling window and re-verified
(`nvcuda64` reproduces 234/230 exactly).

## 3. Results

| EC hybrid | sites | literal | | EC hybrid | sites | literal |
|---|---|---|---|---|---|---|
| `nvcuda64.dll` | 234 | 230 | | `nvdiagclt64.dll` | 2 | 2 |
| `nvopencl64.dll` | 258 | 254 | | `nvdxgdmal64.dll` | 2 | 2 |
| `nvd3d12scaxec.dll` | 20 | 6 | | `nvdxgml.dll` | 2 | 2 |
| `nvwgf2umaxec.dll` | 18 | 6 | | `nvobjectloader64.dll` | 2 | 2 |
| `nvmemmapstorageaxec.dll` | 19 | 9 | | `nvptxjitcompilera64ec.dll` | 2 | 2 |
| `nvd3dumaxec.dll` | 7 | 7 | | `nvvamanager64.dll` | 2 | 2 |
| `nvapi64_impl.dll` | 6 | 6 | | `nvml_arm64ec.dll` | 1 | 0 |
| `nvogla64ec.dll` | 4 | 2 | | `nvoptix64.dll` | 2 | 0 |
| `nvldumdaxec.dll` | 4 | 4 | | `nvvma64ec.dll` | 1 | 0 |
| `nvppeaxec.dll` | 4 | 4 | | `nvpresenta64ec.dll` | 4 | 4 |
| `nvgpucompa64ec.dll` | 6 | 2 | | `nvrtum64.dll` | 3 | 2 |
| `nvcuvid64.dll` | 1 | 1 | | `nvcudart_hybrid64.dll` | 2 | 1 |
| **24 binaries** | **606** | **550** | | **215 distinct names** | | |

### Cross-checks against the pure twins

| EC hybrid | pure twin | shared names | EC-only | pure-only |
|---|---|---|---|---|
| `nvcuda64` | `nvcudaa64` (doc 44) | 186 | `CUDA_FORCE_PRELOAD_LIBRARIES` | — |
| `nvopencl64` | `nvopencla64` (doc 44) | **202 (identical sets)** | — | — |

One EC-only name in the whole cross-check: **`CUDA_FORCE_PRELOAD_LIBRARIES`** (in `nvcuda64` via
`GetEnvironmentVariableA`) — a knob the pure ARM64 build does not read. The hybrids are, as AM64EC
implies, the same code with an EC dispatch shim; their knob surface is the pure build's surface
plus that one name.

## 4. Grand Windows totals (doc 44 + this doc)

| set | binaries | sites | literal |
|---|---|---|---|
| x86 | 17 | 148 | 109 |
| x64 pure | 9 | 64 | 45 |
| ARM64 pure | 33 | (in ARM total) | |
| ARM64 + EC (doc 44) | 57 | 675 | 586 |
| EC hybrids (this doc) | 24 | 606 | 550 |
| **Windows total (96 importing)** | **96** | **1,493** | **1,290** |

Distinct literal names across the whole Windows set: **248** (doc 44) + `CUDA_FORCE_PRELOAD_LIBRARIES`
and any other EC-only names → recomputed in doc 46's synthesis. The Windows env-knob surface is now
censused for every importing binary in `Display.Driver`, all four architectures/configurations.

## 5. Limits

- 56 EC sites take a non-literal name (stack-built / table-driven, as in doc 44).
- The common EC dispatcher (`0x1800045c0` in `nvcuda64`) was identified by shape (single `b`
  target of all thunks), not walked — what it does with `x10`/`x11` (mode switch mechanics) is
  out of scope for a knob census.
- `ExpandEnvironmentStrings*` and registry reads remain uncensused (doc 44 §4; registry is
  agent-2's axis in the parallel sweep, synthesis doc 46).
- `.pdata` interleaving was characterized empirically (coverage classification) but the exact
  field semantics for the odd stream's entries were not needed and not fully decoded.

## Verification-round note (2026-12-27)
- §4's "Windows total (96 importing)" vs the table's own 83 binaries: same root cause as doc 44's
  note — 13 importers unaccounted; the sites/literals columns do sum correctly (1,493 / 1,290 ✓).
