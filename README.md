# NVIDIA driver stack — reverse-engineering audit

A public, reproducible audit record of the NVIDIA proprietary driver stack: three shipped driver
artefacts, the closed libraries inside them, the live machine they run on, and the surrounding
research literature. Everything here is **our own analysis, measurement and prose**. No NVIDIA
binary, section, string table or document is redistributed — only hashes, measurements, addresses
and findings produced by examining them.

The work exists for one mundane reason: the author owns a laptop whose GPU is fast enough to be
worth optimising and too old to be a priority for anyone else. Understanding a closed driver well
enough to tune it *safely* means auditing it, so the audit is kept as a trail anyone can check.

**Cleanroom rule used throughout:** the docs are the spec. Any reimplementation is written from the
spec, never from copied upstream code.

---

## 1. Target machine

| | |
|---|---|
| Laptop | HP Pavilion Gaming 15-ec2xxx |
| CPU | AMD Ryzen 5 5600H |
| GPU | NVIDIA GeForce GTX 1650 Max-Q (TU117, 4 GB) — **no MUX**, Optimus only |
| iGPU | AMD Radeon (Vega, integrated) |
| RAM | 8 GB |
| OS | Ubuntu 26.04.1, kernel 7.0.0-48 |
| Driver | `nvidia-open` 595.112.07 (the driver actually installed and measured) |

A MUX-less Optimus laptop is the hardest case for tuning: the dGPU renders into the iGPU's
framebuffer, so "GPU performance" is a two-device pipeline and half the usual advice (BIOS MUX,
"use the discrete card only") is unavailable. That constraint shapes the whole optimisation
section.

## 2. Artefacts audited

| # | artefact | size | what it is |
|---|---|---|---|
| A | `621.47-rtx-spark-notebook-win11-arm64-international-whql.exe` | ~1 GB | Windows 11 **ARM64** driver package (RTX Spark / GB10 generation), plus an `-nsd` variant |
| B | `621.47-…-international-nsd-whql.exe` | ~1 GB | the same release, "no standard driver" variant — used for a byte-level A/B |
| C | `NVIDIA-Linux-x86_64-620.85.02.run` | ~900 MB | Linux x86-64 driver: 17 closed user-mode libraries + open kernel modules |
| D | live system | — | the laptop above, driver 595.112.07, measured directly |
| E | literature | — | 12 research papers/fields about this stack, each graded against its primary text |

Files A–C are **not** in this repo (NVIDIA-copyrighted, 2.9 GB). Hashes, member lists, sizes and
per-file inventories are in the docs, so the analysis can be re-run against your own copies.

## 3. Repository layout

```
docs/       40 markdown documents + 3 inventories + 2 TSV tables — the audit itself; each cites the commands behind its claims
tools/      reproduction scripts and MCP copies; the venvs, Ghidra and NVIDIA's source tree are git-ignored
README.md   this file
```

The installers themselves, NVIDIA's open-gpu-kernel-modules clone, Ghidra and the Python venv are
git-ignored on purpose: all of them are either copyrighted, publicly downloadable, or machine-local.

## 4. Documentation index

Docs are numbered in the order written and are **never silently edited** — a superseded finding gets
a new document that says what it replaces and why (see §7).

### Foundations

| doc | contents |
|---|---|
| `00-overview.md` | the three artefacts, SHA-256 hashes, toolchain, the architecture model the rest of the audit uses |
| `01-windows-arm64-nvlddmkm.md` | Windows ARM64 KMD: image entry → `DriverEntry` → IRP dispatch chain → the GSP-RPC surface it exposes |
| `02-linux-rm-core.md` | Linux: the open kernel modules + the closed RM core; the perf/clock path traced to pseudocode |
| `03-optimization-opportunities.md` | ranked, reversible levers for *this* laptop, each with its mechanism and expected size of effect |
| `04-zword-deep-search.md` | GSP RPC/event surface (281 names) and the perf/clock control IDs |
| `05-related-research.md` | 12 literature fields with a confidence grade each |
| `06-audit-report.md` | **the audit matrix** — every claim, its evidence, and the coverage state of every layer. Start here for "is this verified?" |

### Package and file inventory

| doc | contents |
|---|---|
| `08-windows-side-components.md` | installer-A side components: containers, NVCPL, the plugin ABI, installer census |
| `09-literature-verification.md` | doc 05's claims checked line-by-line against the papers — 6 corrections |
| `10-display-driver-user-mode-survey.md` (+ `.tsv`) | 208/208 `Display.Driver` binaries classified and API-mapped |
| `11-remaining-families-survey.md` (+ `.tsv`) | the other 202 binaries: telemetry endpoint, build-path leakage (314 internal paths) |
| `07-user-mode-env-knobs.txt` | env-var knob inventory per library — **see the correction appended at the end**: this began as a sample, doc 40 is the census |

### Compiler stack

| doc | contents |
|---|---|
| `12-decompiled-internals.md` | `nvpcf.sys` `DriverEntry`; gpucomp's tag-dispatch compiler interface |
| `13-gpucomp-tables-and-nvapp-assets.md` | the nine compiler service tags, how they map to tables; NvApp asset inspection |
| `14-service-body-decompilation.md` | the Windows `NvCli*` bodies; gpucomp's `GLSPIRVC` pipeline |
| `15-compiler-tables-and-umd-ddi.md` | all six service tables (13–16 `.text` pointers each); UMD thunk architecture |
| `31-windows-compiler-tag-dispatch.md` | the x64 compiler's dispatch (`nvgpucomp64`), compared to Linux's |
| `38-nvgpucomp32-dispatch.md` | the x86 compiler's dispatch — tag splitting, and a **10th service** absent from the other builds |
| `39-gpucomp-env-knobs.md` | the first two compiler env knobs found, proven `getenv`, and re-verified on the installed 595 |
| `40-env-knob-census.md` | **the string-independent `getenv` census**: 96 call sites / 90 literal names across five libraries |

### CUDA / user-mode driver / exports

| doc | contents |
|---|---|
| `16-ddi-callees-and-export-census.md` | DDI callees; exhaustive census of CUDA/NVML export bodies |
| `17-cuda-arm64ec-and-miniports.md` | `nvcuda64`'s ARM64EC forwarder region; the miniport `DriverEntry` chains |
| `18-cuda-dispatch-terminal-and-nvapp-js.md` | the CUDA forwarder chain walked to its terminal dispatcher; NvApp's JS |
| `19-cuda-implementations-walked.md` | 765/767 exports → 742 implementation bodies |
| `20-static-walk-terminus.md` | where static analysis provably stops, and why |
| `21-ghidra-rereview-terminal-region.md` | Ghidra re-review of that terminal region + corrections to docs 18/19/20 |
| `22-br-provenance-and-nvapp-chunk-graph.md` | the 12 terminal calls, one by one; NvApp's module graph |
| `23-terminal-region-is-error-emitter.md` | the terminal region is the CUDA error emitter (re-derived from call sites: 4,238 sites) |
| `24-export-body-walk-arm64-nvml-glcore.md` | export-body walk: `nvcudaa64` (767), `nvml` (440), glcore (26) |
| `25-umd-family-inventory.md` | remaining UMD families — inventory and a third-architecture cross-check |
| `26-sparse-family-entry-walk.md` | sparse-family entry points walked to bounded depth |
| `27-terminal-static-resolution.md` | the terminal calls resolved statically, and the Windows compiler's entry |
| `30-all-767-export-pointers-resolved.md` | all 767 `nvcuda64` export pointers resolved — and the pointer table has two pages |
| `32-export-pointer-census-corrected.md` | the corrected census: 767 distinct `.text` bodies, one contiguous slot region, 0 nulls |
| `33-diskcache-blocks-walked.md` | `getDiskCacheFunctionTable`'s blocks: one high-entropy and dead, one structured — and the export nobody imports |
| `34-terminal-indirect-calls-resolved.md` | the 12 indirect calls resolved **from the original ARM64 PE**: 3 targets, one handle-validated dispatch |
| `36-nvapi-thunk-and-umd-entries-full-depth.md` | `NVAPI_Thunk` (294 insns, 3 inline ids, a free-list pop) and `OpenAdapter12` walked past doc 26's bound |
| `37-nvd3dum-family-walked.md` | the `nvd3dum`/`nvd3dumax` family: an `"NVDA"` interop struct magic, DDI version negotiation, `SetDependencyInfo` |

### Application layer (NvApp)

| doc | contents |
|---|---|
| `28-nvapp-module-semantics.md` | 1,099 modules mapped, native bridges identified |
| `29-webpack-chunk-structure-corrected.md` | the app's webpack chunk structure, corrected; where app logic actually lives |
| `35-chunk-531-enumerated.md` | chunk 531 enumerated: 215 modules of the **Red5 Pro WebRTC/RTMP SDK**, zero NVIDIA code |

### Raw data

| file | contents |
|---|---|
| `docs/gsp-rpc-table.txt` | all 281 GSP RPC/event names with indices |
| `docs/pdb-build-paths.txt` | 314 internal build paths leaked by shipped PDB references |
| `docs/10-…tsv`, `docs/11-…tsv` | the machine-readable binary inventories |

## 5. Method, and the evidence rule

Every claim in the docs is backed by command output that the doc shows or names. The rule applied
throughout: **if the evidence does not distinguish between two explanations, the doc records the
ambiguity instead of picking the nicer one.**

Tools used:

- **REA MCP** (Ghidra 12.1.4 based) for decompilation and cross-references, with a local headless
  Ghidra fallback where REA's providers refuse AArch64.
- **zword MCP** for symbol/string/pseudocode queries and call-graph walks.
- **objdump, capstone, pefile, pyelftools** for instruction-level work that decompilers smooth over:
  pointer tables, relocation resolution, PLT/GOT resolution, `lea`-argument recovery.
- **Direct measurement** of the live machine: `nvidia-smi`, `/proc/driver/nvidia/params`, load tests.
- **Byte-level diffing** for the installer A/B (`-nsd` vs standard): CRC comparison over the shipped
  payload, not file-by-file guessing.

Two techniques recur often enough to be worth naming:

1. **Resolve through the original image.** An early attempt wrapped ARM64 PEs in a synthetic ELF to
   get them into tooling; that produced false readings (docs 27 vs 34 disagree because of it). The
   resolution was redone against the original PE, and doc 34 is the corrected result.
2. **Prefer calls over strings.** A string tells you it exists; a `call` tells you it is used. Seeding
   analysis from strings answers "what names are present"; seeding it from call sites answers "what
   code runs". Doc 40 exists because the first method had been mistaken for the second.

## 6. Headline findings

Grouped by artefact. Each is a pointer to the doc that proves it, not a summary of the general truth.

**Windows ARM64 package (621.47)**

- The KMD `DriverEntry` → IRP dispatch chain and the ioctl surface are enumerated, with the GSP-RPC
  table it feeds (doc 01).
- All five miniport `DriverEntry` chains walked; `nvpcf.sys`'s entry decompiled (docs 12, 17).
- `nvcuda64.dll`'s **767 exports resolve to 767 distinct `.text` bodies** in one contiguous slot
  region with zero nulls — after a first census that missed an `add x8, x8, #0x220` and was
  retracted (docs 30, 32).
- The forwarder chain terminates in a region that is **the CUDA error emitter** — established from
  4,238 call sites and the strings `CUDA` / `Requested stack size exceeds limit` (doc 23), and its
  12 indirect calls resolve to **three targets**, two of which are one handle-validated dispatch
  against a service table of `0x58`-byte records (doc 34).
- The Windows compiler's tag dispatch: **nine services on x64**, and **ten on x86** — the extra one
  is `PROFAGGR`, absent from Linux and x64 (docs 31, 38).
- Four build-id constants (`0xa176356e79adb75`, `0xabb785a8dec55990`, `0xebebd8da95f2c2c8`,
  `0x700e176c97b7652a`) recur across the x64 compiler, the CUDA error emitter, the ARM64 gates and
  the x86 compiler — evidence of how tightly the stack is version-locked (docs 31, 38).
- `nvd3dum`/`nvd3dumax`: a D3D↔GL interop struct validated by an **`"NVDA"` magic**
  (`0x4e564441`, word@+6 = 1, dword@+8 = 36), identical in both builds; `OpenAdapter` negotiates DDI
  version and substitutes **`0x902`**; `SetDependencyInfo` is a 32/36-byte copy into globals (doc 37).
- `NVAPI_Thunk` walked to its `ret`: 294 instructions, three inline method ids (`0x84`, `0xfe`,
  `0x186`), and id `0x84` is a resource free-list pop against a global list (doc 36).

**Linux package (620.85.02)**

- The open modules + the closed RM core, with the perf/clock path traced from
  `kperfPerfSetPowerstate_KERNEL` to control `0x2080205b` (doc 02).
- The compiler interface `nvGetCompilerInterface` is a tag dispatcher over nine service tags
  (`GLSPIRVC`, `NVVMCOMP`, `HOSTTILE`, `RTCORECP`, `NGPUCNTL`, `LIBNVVMC`, `LLVMAPIS`, `OCGASMCL`,
  `IFINALIZ`), returning tables of 13–16 `.text` pointers each (docs 12–15).
- **Two compiler env knobs** the audit had recorded as absent, proven `getenv` through the PLT
  (`0x3c2c20` → GOT `0x79fa610` → `.rela.plt` symbol `getenv`): `NVOMEGA_KNOBS` (the "NVVM option
  knobs" channel, with a knobs-file fallback) and `LIBNVVM_DISABLE_CONCURRENT_API`. Both re-verified
  on the **installed** 595.112.07 (doc 39 §7).
- A string-independent `getenv` census of five libraries: **96 call sites, 90 literal names**, 16 of
  them new to the audit — including `__RM_NO_VERSION_CHECK`, the `NV_PROFILE_*` trio,
  `NVVM_IR_VER_CHK`, `FINALIZER_CUBIE`, `FINALIZER_USE_LEGACY_ELF_BUILDER`. This retracted doc 07's
  "complete env-knobs surface" claim (doc 40).
- The compiler's own architecture enums run from Kepler 3.0 to **Blackwell 12.1 and `RUBIN_10_7`** —
  the latter absent from 595, dating its introduction between the two releases (doc 39 §4, §7).
- `getDiskCacheFunctionTable`'s block on GL is high-entropy packed data behind a **dead** accessor
  (0 pointers, 0 `adrp` refs, 0 call sites) and is exported by six DLLs that nobody imports; the D3D12
  copy is a structured `0x32`-prefixed token table (doc 33).

**Application layer**

- NvApp is a webpack bundle; the 215-module chunk that looked opaque turned out to be the
  **Red5 Pro WebRTC/RTMP SDK**, statically enumerable, with no NVIDIA code (doc 35). An earlier
  "1,369 modules / runtime map" reading was retracted (doc 29).

## 7. Corrections and retractions

The audit's credibility rests on these being visible rather than quietly fixed:

| # | originally claimed | now | why |
|---|---|---|---|
| 1 | doc 19: 765/767 exports → 742 bodies | doc 30/32: **767/767** distinct bodies, 0 nulls | the resolver missed `add x8,x8,#0x220` before loading the slot |
| 2 | doc 27: terminal calls resolved via a synthetic ELF wrapper | doc 34: resolved **from the original ARM64 PE** — 12 sites, 3 targets | the wrapper's section mapping produced false "runtime object" readings |
| 3 | doc 29: chunk 531 not statically enumerable ("1,369 modules") | doc 35: 215 modules, enumerable, Red5 Pro SDK | the factory is invoked inline with a literal array |
| 4 | doc 26: `OpenAdapter12` has 9 calls; "interiors beyond bounded depth" | doc 36: 21 instructions total | the earlier walk ran past the `ret` |
| 5 | doc 06/07: compiler libraries have **zero** env knobs | docs 39/40: 90 literal `getenv` names across five libraries | prefix-grep can only find names you already expect |
| 6 | doc 07: "Tier 0 is the complete env-knobs surface" | retracted | same method flaw; doc 40 is the census |
| 7 | doc 09 (re doc 05): 6 literature claims wrong | corrected in place with the primary-text quotes | papers vs. blog summaries disagree |

## 8. What this audit does **not** cover

Recorded as limits, with reasons, rather than omitted:

- **Real-game A/B measurement.** Needs the laptop, its games and the owner's time. The optimisation
  doc gives mechanisms and expected direction, not benchmark numbers.
- **Applying the changes to the live system.** Deliberately left to the owner; nothing here has been
  applied to the machine it was written on.
- **Symbolic GSP-RM.** The firmware is shipped stripped; naming its internals needs firmware symbols
  that are not public. The RPC/event surface is enumerated (doc 04) instead.
- **Interiors of the largest closed components** (25–116 MB each). Entry points and families are
  walked (doc 25 §3); the bulk is unbounded interior code where more work produces rows, not
  findings.
- **Six table-driven `getenv` sites** (doc 40 §5): the name comes from a struct slot, so a name used
  *only* through that path would be missed.
- **`libcuda.so`, `libnvoptix.so`, 32-bit members** not scanned for the knob family (doc 40 §5).
- **Values/syntax of every knob found** — only that each name is looked up.

## 9. Reproducing

You need your own copies of the installers (they are not here) and, per doc, one or more of: Ghidra
12.1.4 (or the REA MCP server), the zword MCP server, and Python with `capstone`, `pefile`,
`pyelftools`, `numpy`.

- Windows binaries: unzip the `whql.exe` package's `Display.Driver` payload.
- Linux libraries: `tail -c +160501 NVIDIA-Linux-x86_64-620.85.02.run | zstd -dc | tar -x -C dir <exact member>`.
  **Use exact member names.** A wildcard matches both the x86-64 and the `32/` member and `tar -xO`
  silently concatenates them; the docs record this trap because it invalidated a first attempt.
- Each doc states the query or command behind its numbers, so a spot-check is a copy-paste away.

## 10. Safety notes for anyone reusing the tuning material

- Nothing in `docs/03` requires a reboot, a BIOS change or a file outside the user's home directory;
  every lever is an environment variable, a runtime mode, or a runtime-settable limit, and each is
  reversible by unsetting it.
- **Do not set** the compiler knobs (`NVOMEGA_KNOBS`, `LIBNVVM_DISABLE_CONCURRENT_API`,
  `FINALIZER_*`, `LLVM_OVERRIDE_PRODUCER`): their value syntax is unverified and malformed values
  break shader compilation ("Error while parsing NVVM options").
- **Do not set** `__RM_NO_VERSION_CHECK` casually: it disables a compatibility handshake. It is not a
  performance knob.
- The only new knobs that are read-only diagnostics are `__RM_ENABLE_VERBOSE_OUTPUT` and the
  `NV_PROFILE_*` bounds.

## 11. Status

- **40 markdown documents** (plus 5 raw data files), 32 verified coverage rows in `docs/06-audit-report.md` §6, 0 unverified rows.
- Every named layer in the audit's own list is either closed or recorded as a limit with a reason.
- Pushed incrementally: each document is its own commit with the evidence in the message, so the
  history doubles as a work log.

## 12. Licensing and legal

- **No NVIDIA code, binaries, headers or documentation are redistributed here.** The docs contain
  addresses, sizes, hashes and our own prose. The installer archives are `.gitignore`d.
- Analysis for interoperability, performance tuning and security review is the intended use. If you
  are NVIDIA and want something here changed or removed, open an issue.
- The prose and tables in `docs/` are offered under CC BY 4.0; reproduction scripts under MIT.
- Findings are provided **as is**, with no warranty. Applying hardware- or driver-level changes is
  your own risk, and the docs are explicit about which ones are reversible.
