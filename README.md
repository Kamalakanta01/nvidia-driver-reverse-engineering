# NVIDIA driver stack — reverse-engineering audit

An evidence-first, reproducible audit of the NVIDIA proprietary driver stack: three shipped driver
artefacts (Windows ARM64 + Linux), the closed libraries inside them, one specific laptop they run on,
and the research literature around them.

Everything here is **our own analysis, measurement and prose**. No NVIDIA binary, header, string table
or document is redistributed, and no personal data (names, home paths, hostnames, serials, GPU UUIDs,
tokens) is committed.

| | |
|---|---|
| Documents | 78 markdown reports, 3 data tables, 2 TSV inventories |
| Audit matrix | 34 verified coverage rows, 0 unverified (`docs/06-audit-report.md` §6) |
| Corrections | 11 retractions recorded, each with its reason (§8) |
| Artefacts | Windows ARM64 621.47 (2 installers), Linux 620.85.02 `.run`, live 595.112.07 system |
| Licence | prose CC BY 4.0, scripts MIT |
| Status | actively maintained; contributions welcome (§12) |

---

## 1. What this is, and what it is not

**It is** a trail of verified claims about a closed driver stack: what the code does, where the
evidence is, and what remains unknown and why. Each claim names the command or query behind it, so a
sceptical reader can re-run it against their own copy of the installers.

**It is not** a collection of drivers, a crack, a redistributable package, or a "tweak" list. The
tuning document (`docs/03`) contains only reversible settings, each with its mechanism, and states
plainly which levers are *not* worth touching.

The audit began because its author owns a laptop whose GPU is worth optimising and too old to be
anyone's priority: a MUX-less Optimus machine where half the usual advice does not apply. Tuning a
closed driver safely requires understanding it, and understanding is only worth anything if it can be
checked.

## 2. At a glance

| # | artefact | size | scope |
|---|---|---|---|
| A | `621.47-…-win11-arm64-international-whql.exe` | ~1 GB | Windows 11 **ARM64** package (RTX Spark / GB10 generation) |
| B | `621.47-…-international-nsd-whql.exe` | ~1 GB | same release, "no standard driver" variant — used for a byte-level A/B |
| C | `NVIDIA-Linux-x86_64-620.85.02.run` | ~900 MB | Linux x86-64: closed user-mode libraries + open kernel modules |
| D | live system | — | Ubuntu 26.04, kernel 7.0.0-48, `nvidia-open` 595.112.07, GTX 1650 Max-Q (TU117, 4 GB) |
| E | literature | — | 12 research fields, each graded against its primary text |

The installers are **not** in this repository (NVIDIA-copyrighted, 2.9 GB). Hashes, member lists,
sizes and per-file inventories are in the docs, so the analysis can be reproduced against your own
copies — see §10.

## 3. Start here

| you want | read |
|---|---|
| to know what is actually verified | `docs/06-audit-report.md` — the matrix, row by row |
| to tune this class of laptop safely | `docs/03-optimization-opportunities.md` — ranked, reversible levers |
| the compiler/dispatch architecture | `docs/12`–`15`, `31`, `38`–`40` |
| the CUDA export and dispatch surface | `docs/19`, `24`, `30`, `32`, `34` |
| how the audit itself was done | `docs/00` (toolchain), §6 here, and each doc's Method section |

## 4. Repository map

```
docs/       76 reports + 3 raw tables + 2 TSV inventories — the audit itself
tools/      reproduction scripts; venvs, Ghidra and NVIDIA's source tree are git-ignored
README.md   this file
```

Nothing else is tracked: the installers, local toolchains, generated extraction trees and NVIDIA's
open-gpu-kernel-modules clone are all excluded by `.gitignore`.

## 5. Documentation index

Docs are numbered in the order written and are **never silently edited**. When a finding is
superseded, a new document says what it replaces and why (§8).

### Foundations and inventory

| doc | contents |
|---|---|
| `00-overview.md` | artefacts, SHA-256 hashes, toolchain, the architecture model used throughout |
| `01-windows-arm64-nvlddmkm.md` | Windows ARM64 KMD: entry → `DriverEntry` → IRP dispatch → GSP-RPC surface |
| `02-linux-rm-core.md` | Linux open modules + the closed RM core; perf/clock path traced to pseudocode |
| `03-optimization-opportunities.md` | ranked, reversible levers for this laptop, with mechanisms |
| `04-zword-deep-search.md` | GSP RPC/event surface (281 names) and perf/clock control IDs |
| `05-related-research.md` | 12 literature fields with a confidence grade each |
| `06-audit-report.md` | **the audit matrix** — every claim, its evidence, coverage state |
| `07-user-mode-env-knobs.txt` | env-var inventory per library, with a correction appended at the end |
| `08-windows-side-components.md` | containers, NVCPL, plugin ABI, installer census |
| `09-literature-verification.md` | doc 05's claims checked against the papers — 6 corrections |
| `10-display-driver-user-mode-survey.md` (+ `.tsv`) | 207/207 `Display.Driver` files classified (206 binaries + 1 catalog) |
| `11-remaining-families-survey.md` (+ `.tsv`) | the other 202 binaries; telemetry endpoint; 314 leaked build paths |

### Compiler stack

| doc | contents |
|---|---|
| `12-decompiled-internals.md` | `nvpcf.sys` `DriverEntry`; gpucomp's tag-dispatch compiler interface |
| `13-gpucomp-tables-and-nvapp-assets.md` | nine service tags and their tables; NvApp asset inspection |
| `14-service-body-decompilation.md` | Windows `NvCli*` bodies; gpucomp's `GLSPIRVC` pipeline |
| `15-compiler-tables-and-umd-ddi.md` | all six service tables; UMD thunk architecture |
| `31-windows-compiler-tag-dispatch.md` | the x64 compiler's dispatch, compared to Linux's |
| `38-nvgpucomp32-dispatch.md` | the x86 compiler's dispatch — tag splitting and a 10th service |
| `39-gpucomp-env-knobs.md` | first two compiler env knobs, proven `getenv`, re-verified on 595 |
| `40-env-knob-census.md` | string-independent `getenv` census: 96 call sites, 90 literal names |
| `41-getenv-census-complete.md` | the census completed: every user-mode member, both architectures — 848 lookups, 809 literal names; doc 07's "libcuda has no knobs" retracted |
| `42-profaggr-body-walked.md` | the x86-only `PROFAGGR` service walked: 12-insn allocator wrapper + 6-entry descriptor, a vector-like aggregator (corrects doc 38 §2) |
| `43-profaggr-callees-and-layouts.md` | `PROFAGGR` callees walked: MSVC vector reserve + shrink-to-fit, full 0x44-byte object layout, and the 32-vs-40-byte stride split (corrects doc 42)|
| `44-windows-pe-knob-census.md` | the Windows PE knob census: 887 env-lookup sites, 740 literal / 248 distinct names across 96 `Display.Driver` binaries (`CUDA_AMODEL_*`, `NV_CUDA_*`, hashed channels) |
| `45-arm64ec-hybrid-knob-census.md` | the ARM64EC hybrid census via EC dispatch stubs: +606 sites / 550 literal; Windows grand total 1,493 sites / 1,290 literal |
| `46-agent-sweep-synthesis.md` | six-agent sweep synthesis: registry census (2,164 sites), perf-ctrl census, live cache measurement, cross-version delta — and corrections to docs 02/03/04/31/38/39/41/44 |
| `47-nvomega-knob-grammar-and-registry.md` | `NVOMEGA_KNOBS` grammar/types recovered from gpucomp's help blob; 527-entry descriptor format decoded; valid names proven hash-bound (MD5 rejected) |
| `48-encoder-registry-key-traced.md` | encoder registry key traced in `nvwgf2umax`: `RegOpenKeyExW(HKLM, <adapter path>, 0x20019)` — one open serves all ~15 encoder values (closes doc 46 §2.1) |
| `49-handle-exact-registry-verification.md` | `nvd3dumax` twin open proven identical; handle-exact slot verification of the 336 inferred registry pairs (44 MATCH, 1 retracted false pair) |
| `50-handle-exact-complete.md` | handle-exact checker completed for all architectures: 143 slot-proven / 1 mismatch / 192 unresolved; x86 pairs proven cross-function (wrapper/caller split) |
| `51-interprocedural-handle-tracking.md` | BFS esp-simulation closes the x86 question: pairs are single functions (doc 50 §2 retracted); final 147 slot-proven / 5 mismatches / 184 unresolved |
| `52-r11-frame-handle-proof.md` | the r11-frame x64 pattern proven by hand (`mov r11,rsp` frame switch, slot match arithmetic); rsp-delta automation needs entry anchoring — recorded honestly |
| `53-profaggr-record-fields.md` | `PROFAGGR` record layouts determined (32 B: A/B/hits/id; 40 B: +C; float-ratio readers), and doc 43's vtable claim corrected (descriptor is the vtables' shared tail) |
| `54-external-performance-reports.md` | what others achieved: the 1 GB shader-cache pruning bug independently reproduced (NVIDIA bug 4932793, still open 2026) and TU117 undervolt reports (+4–5 fps class) — graded external evidence |
| `55-miniport-nvpcf-interiors.md` | miniport/NDIS + nvpcf interiors: no NDIS exists (NETIO only); nvpcf is KMDF with exactly 3 IOCTLs; doc 12 corrected |
| `56-thermal-audit.md` | thermal audit of the target laptop: CPU-bound dissipation, dynamic fan policy (implemented + proven), sustained-power caps |
| `57-entry-anchored-x64-tracking.md` | entry-anchored BFS rsp-delta tracking resolves the r11-frame x64 class (73 MATCH standalone); methods complementary, doc 51's 147 stands as floor |
| `58-slot77-store-isolated.md` | the exact slot-77 store in gpucomp's knob setter (`call 0x2d6d170` @0x2d762e1, type-8 dispatch) — doc 47 §6 closed |
| `59-hash-and-interprocedural-limits.md` | hash identification attempted and rejected (FNV/djb2/sdbm/MD5/xxh64) + remaining registry sites classified (ebp-frame/wrapper/tainted classes) |
| `60-ebp-aware-x86-tracking.md` | ebp-aware x86 tracking: 13/13 resolvable MATCH; doc 59's wrapper exemplar retracted (stack-check stub); combined proven core ≥156 sites |
| `61-nvomega-knob-names-enumerated.md` | all 527 NVOMEGA knob names enumerated — descriptor blobs are transform-obfuscated plaintext decoded by the registry's own routine (docs 47/59 hash model retracted) |
| `62-ebp-interprocedural-closure.md` | ebp-aware x86 closure: a capstone decimal-immediate regex bug was hiding 5 matches; x86 now 18/0/11, combined proven ≥161/336 |
| `63-unified-bfs-x86-closure.md` | unified esp+ebp BFS over the hard x86 subset: 9 more proven, 0 mismatches; combined proven core ≥168/336, x86 effectively closed |
| `64-token-interprocedural-x64.md` | token-based interprocedural BFS (handle identity through helper calls): 72 MATCH / 0 mismatch corroboration; helper-return class still unobserved in any proven pair |
| `65-token-arm64-and-depth2.md` | ARM64 token-BFS (47 MATCH) + x64 depth-2 = depth-1 (identical): registry tracking closes at method-limit level; combined proven ≥171/336 |
| `66-shape-aware-arm64-closure.md` | shape-aware slot keys (struct-field handles): ARM64 69 MATCH (nvapia64_impl 0→14); combined proven ≥193/336 |
| `67-shape-aware-x64-closure.md` | shape-aware tracking ported to x64: 68 MATCH corroboration, r11 class script-resolved; registry verification closes at method-limit level |
| `68-per-site-union-computed.md` | per-site union computed: x64 proven = 101 exactly (offset 99 + shape-aware 2 new); combined ≥195/336 |
| `69-four-method-union-final.md` | four-method x64 union from persisted verdicts: 107 MATCH, 64-site three-method agreement core; combined ≥201/336 |
| `70-shape-aware-x64-residue-negative.md` | shape-aware over the 107 x64 residue: 1 MATCH — proves the x64 residue is EC-stub/unanchorable, not struct-field slots (ARM64's +22 class) |
| `71-nvomega-type-mapping-and-store.md` | NVOMEGA type mapping closed: contiguous 12-syntax + 20-descriptor enums, 10 types identified over 527 knobs; `0x2d6d170` = std::string move |
| `72-arm64ec-stream-resolved.md` | **retracts doc 70 §5**: the ARM64EC stream holds 60 more provable registry sites; exact five-method x64 union 168/214; combined **262/336 (78%)** |
| `73-third-party-re-ecosystem.md` | third-party NVIDIA driver RE analyzed (Orbmu2k registry table, nvdriver restrictions) — honest applicability (no new reversible Linux lever) + verified kernel-registry coverage extension |
| `74-display-settings-census.md` | 98 kernel-registry setting names enumerated in our ARM64 `nvlddmkm.sys` (95 new beyond Orbmu2k's VRR list) via all-code-section `adrp+add` xrefs; multi-section structural finding |
| `75-artificial-blocks-and-perf-levers.md` | NVIDIA's artificial performance/capability blocks cataloged (10) + levers that remove them; TU117 1650 Max-Q applicability rated; ReBAR gate (source) + CUDA Force-P2 control path (disasm, our 620.85.02) verified |
| `76-settings-builder-isolated.md` | kernel-registry settings-table builder isolated (PAGE_DD @ 0x1417f6b48): {name,dest,default} x 0x18 layout verified, 18 entries extracted, handoff helpers characterized; reader-side Zw* call sites mapped |
| `77-reader-loop-and-census-correction.md` | settings reader loop decoded (252 entries, read-or-default, internal to builder 0x1417f6b48..0x1417f8fac); [[adapter]+0x49B0] lead offset verified verbatim; census corrected 98 → ~389 (Orbmu2k corroborations 3 → 37); doc 76 §4 attribution fixed |
| `78-method-audit-and-flagged-rewalks.md` | blind-spot audit across all census layers (unique to kernel settings; NVOMEGA/GSP-RPC/Linux-env/Win-env/Win-registry method-verified unaffected) + the three flagged re-walks closed: gpucomp sentinel runs 17/15/5/13/40+/12, 96 importers independently reproduced (arch table was non-exhaustive), doc 46's 1,555→1,665 + 249 names from ground-truth JSON |

### CUDA, UMD and exports

| doc | contents |
|---|---|
| `16-ddi-callees-and-export-census.md` | DDI callees; exhaustive export-body census |
| `17-cuda-arm64ec-and-miniports.md` | ARM64EC forwarder region; miniport `DriverEntry` chains |
| `18-cuda-dispatch-terminal-and-nvapp-js.md` | CUDA forwarder chain to its terminal dispatcher |
| `19-cuda-implementations-walked.md` | 765/767 exports → 742 bodies (superseded by 30/32) |
| `20-static-walk-terminus.md` | where static analysis provably stops |
| `21-ghidra-rereview-terminal-region.md` | Ghidra re-review + corrections to 18/19/20 |
| `22-br-provenance-and-nvapp-chunk-graph.md` | the 12 terminal calls, one by one; NvApp module graph |
| `23-terminal-region-is-error-emitter.md` | the terminal region is the CUDA error emitter |
| `24-export-body-walk-arm64-nvml-glcore.md` | export-body walk: `nvcudaa64`, `nvml`, glcore |
| `25-umd-family-inventory.md` | remaining UMD families; third-architecture cross-check |
| `26-sparse-family-entry-walk.md` | sparse-family entry points to bounded depth |
| `27-terminal-static-resolution.md` | terminal calls resolved statically; Windows compiler entry |
| `30-all-767-export-pointers-resolved.md` | all 767 `nvcuda64` export pointers resolved |
| `32-export-pointer-census-corrected.md` | corrected census: 767 distinct bodies, 0 nulls |
| `33-diskcache-blocks-walked.md` | `getDiskCacheFunctionTable` blocks: one dead, one structured |
| `34-terminal-indirect-calls-resolved.md` | 12 indirect calls from the original PE: 3 targets, one dispatch |
| `36-nvapi-thunk-and-umd-entries-full-depth.md` | `NVAPI_Thunk` and `OpenAdapter12` at full depth |
| `37-nvd3dum-family-walked.md` | `nvd3dum`/`nvd3dumax`: `"NVDA"` interop magic, DDI `0x902` |

### Application layer and raw data

| doc | contents |
|---|---|
| `28-nvapp-module-semantics.md` | 1,099 modules mapped, native bridges identified |
| `29-webpack-chunk-structure-corrected.md` | webpack chunk structure, corrected |
| `35-chunk-531-enumerated.md` | chunk 531: 215 modules of the Red5 Pro WebRTC SDK, no NVIDIA code |
| `gsp-rpc-table.txt` | all 281 GSP RPC/event names with indices |
| `pdb-build-paths.txt` | 314 internal build paths leaked by shipped PDB references |

## 6. Method and evidence standard

Every claim is backed by output the doc shows or names. The rule applied throughout:

> **If the evidence does not distinguish between two explanations, the doc records the ambiguity
> instead of picking the nicer one.**

Tools: REA MCP (Ghidra 12.1.4) with a local headless fallback where REA's providers refuse AArch64;
zword MCP for symbol/string/pseudocode work; `objdump`, capstone, pefile, pyelftools for
instruction-level work decompilers smooth over (pointer tables, relocations, PLT/GOT resolution,
`lea`-argument recovery); direct measurement on the live machine; byte-level diffing for the
installer A/B.

Three techniques recur and are worth naming, because each fixed an error:

1. **Resolve through the original image.** Wrapping ARM64 PEs in a synthetic ELF produced false
   readings (doc 27 vs doc 34). Redone against the original PE.
2. **Prefer call sites over strings.** A string proves a name exists; a call proves it runs. Doc 40
   exists because the first method had been mistaken for the second.
3. **Check the extraction.** A `tar` wildcard matched both the x86-64 and `32/` members and
   concatenated them; the docs record the trap and the size check that catches it.

## 7. Headline findings

**Windows ARM64 621.47** — KMD entry→IRP→GSP-RPC chain and ioctl surface (01); five miniport entry
chains (17); all 767 `nvcuda64` exports → 767 distinct bodies in one contiguous slot region, after a
first census missed an `add x8,x8,#0x220` (30, 32); the forwarder terminal region is the CUDA error
emitter (4,238 call sites) whose 12 indirect calls resolve to 3 targets, two being one
handle-validated dispatch over `0x58`-byte table records (23, 34); x64 compiler dispatch has nine
services, x86 has a tenth, `PROFAGGR` (31, 38); four build-id constants recur across four components,
evidence of stack version locking (31, 38); `nvd3dum` validates an `"NVDA"` interop struct and
substitutes DDI `0x902` (37).

**Linux 620.85.02** — perf/clock path from `kperfPerfSetPowerstate_KERNEL` to control `0x2080205b`
(02); `nvGetCompilerInterface` dispatches nine service tags to tables of 13–16 bodies (12–15); two
compiler knobs proven `getenv` and re-verified on the installed driver (39); a string-independent
`getenv` census of five libraries giving 96 call sites and 90 literal names, 16 of them new (40);
the architecture enum ladder runs to Blackwell 12.1 and `RUBIN_10_7` (39); the GL disk-cache accessor
is dead code exported by six DLLs that nobody imports (33).

**Application layer** — NvApp is a webpack bundle; the 215-module chunk that looked opaque is the
Red5 Pro WebRTC SDK with zero NVIDIA code (35).

## 8. Corrections and retractions

Credibility rests on these being visible rather than quietly fixed:

| # | originally claimed | now | why |
|---|---|---|---|
| 1 | 765/767 exports → 742 bodies (19) | 767/767, 0 nulls (30, 32) | resolver missed `add x8,x8,#0x220` |
| 2 | terminal calls resolved via synthetic ELF (27) | resolved from the original ARM64 PE (34) | wrapper's mapping produced false readings |
| 3 | chunk 531 not statically enumerable (29) | 215 modules, Red5 Pro SDK (35) | factory invoked inline with a literal array |
| 4 | `OpenAdapter12` has 9 calls (26) | 21 instructions total (36) | earlier walk ran past the `ret` |
| 5 | compiler libs have zero env knobs (06, 07) | 90 literal `getenv` names (39, 40) | prefix-grep finds only expected names |
| 6 | "complete env-knobs surface" (07) | retracted; doc 40 is the census | same method flaw |
| 7 | 6 literature claims (09, re 05) | corrected with primary-text quotes | papers vs blog summaries |
| 8 | "libcuda has no env knobs — CUDA tuning goes through API attributes" (07) | 104 literal names (x86-64) + 95 (32-bit) (41) | prefix-grep only saw `__GL_*`-style prefixes, never `CUDA_*` |
| 9 | x64 compiler has 9 tags, DXILCOMP swapped for RTCORECP (31); x86 has PROFAGGR uniquely (38) | **11 tags** — DXILCOMP, PROFAGGR and RTCORECP all present; x64 is the superset (46) | walk stopped at the first new tag |
| 10 | libcuda reads "104 distinct env names" (41) | 104 literal call sites, **45 distinct names** (46) | sites counted as names |
| 11 | shader cache "gets pruned → recompiles every launch" (03) | live cache is 154 MiB (15% of default), 6-month-old entries intact; bucket churn, not size (46) | mechanism asserted, never measured |

## 9. Known limits

Recorded with reasons, not omitted:

- **Real-game A/B measurement** and **applying any live change** need the laptop and its owner. The
  docs give mechanisms and expected direction, not benchmark numbers.
- **Symbolic GSP-RM** — the firmware ships stripped; naming internals needs non-public symbols. The
  RPC/event surface is enumerated instead (04).
- **Interiors of the largest closed components** (25–116 MB each) — entry points and families are
  walked (25); the bulk is unbounded interior code where more work yields rows, not findings.
- **Table-driven `getenv` sites** (6 of 96) take their name from a runtime-populated structure; the
  structure was traced to a `.bss` registry filled by the platform-settings parser, not a static
  table (`docs/41` §4) — statically undrainable by construction.
- **Knob value syntax** is unrecovered for every new name; only the lookup is proven.
- The Windows PE side has no equivalent IAT-xref census yet (`docs/41` §7).

## 10. Reproducing

You need your own copies of the installers (never committed) plus, per doc, some of: Ghidra 12.1.4
(or the REA MCP server), zword MCP, and Python with `capstone`, `pefile`, `pyelftools`, `numpy`.

```bash
# Windows binaries: unzip the whql.exe package's Display.Driver payload.
# Linux libraries: stream a single member out of the .run (zstd+tar).
tail -c +160501 NVIDIA-Linux-x86_64-620.85.02.run | zstd -dc \
  | tar -x -C out libnvidia-gpucomp.so.620.85.02
```

**Use exact member names.** A wildcard matches both the x86-64 and the `32/` member and `tar -xO`
silently concatenates them — the docs record this trap because it invalidated a first attempt.

## 11. Safety

- Every lever in `docs/03` is an environment variable, a runtime mode or a runtime limit, reversible
  by unsetting it. No reboot, BIOS change or file outside the home directory is required.
- **Do not set** compiler knobs (`NVOMEGA_KNOBS`, `LIBNVVM_DISABLE_CONCURRENT_API`, `FINALIZER_*`,
  `LLVM_OVERRIDE_PRODUCER`): value syntax unverified, malformed values break shader compilation.
- **Do not set** `__RM_NO_VERSION_CHECK` casually: it disables a compatibility handshake. Not a
  performance knob.
- Nothing here has been applied to the machine it was written on; that is left to the owner.

## 12. Contributing

This repository is a **record of evidence**, so contributions are judged like evidence, not like
opinion. Everything below is designed so a stranger can add a finding without breaking the record.

### 12.1 What is welcome

| contribution | example |
|---|---|
| **Verification** | re-run a doc's command on your driver version and report agreement or drift |
| **Corrections** | a claim that is wrong, with the command output that shows it |
| **New evidence on an open item** | the list in §12.8 — these are real gaps, not placeholders |
| **Ports** | the same analysis on another driver branch, GPU, or architecture |
| **Tooling** | small scripts that make a claim re-runnable (`tools/scripts/`) |
| **Clarity** | a doc paragraph that misleads a careful reader |

Not welcome: redistributed NVIDIA binaries/headers, decompiled dumps of vendor code in bulk, "it
feels faster" performance claims, or tuning advice without a mechanism.

### 12.2 Ground rules

1. **Evidence or it does not go in.** Every numeric claim must name the command, query or file region
   that produces it. "I looked at it in Ghidra" is not evidence; the address, the call graph and the
   string/call-site that anchors it is.
2. **Ambiguity is a result.** If two explanations survive the evidence, write both down. Do not pick
   the more interesting one.
3. **Never edit a claim silently.** If a doc is wrong, add a new numbered doc that says what it
   supersedes and why, append a correction to the old doc, and add a row to §8 here. Deleting a wrong
   claim loses the information that it was ever believed.
4. **One finding per document**, one commit per document, message = the finding + its evidence.
5. **No personal data.** Use `$HOME` instead of absolute home paths, `<redacted>` for serials, GPU
   UUIDs, hostnames, MACs, tokens. See §13.
6. **No vendor code.** Addresses, sizes, hashes and your own prose only.
7. **Cleanroom.** Any reimplementation is written from these docs, never from copied code.

### 12.3 Setup

```bash
git clone https://github.com/Kamalakanta01/nvidia-driver-reverse-engineering
cd nvidia-driver-reverse-engineering

# Python tooling used by the docs
python3 -m venv .venv && . .venv/bin/activate
pip install capstone pyelftools pefile numpy

# Optional: Ghidra 12.1.4 for decompilation, and the REA / zword MCP servers
# if you use them (their config stays out of the repo).
```

You must obtain the driver packages yourself; verify them against the hashes in `docs/00` before
drawing conclusions. Put extracts outside the repo (or in a git-ignored path) — never commit them.

### 12.4 Document template

New docs are `docs/NN-kebab-slug.md`, `NN` being the next free number:

```markdown
# <finding, stated as a sentence>

Date: YYYY-MM-DD. [What this supersedes, if anything.]

## 1. Method
The exact commands/queries, in order, with the flags that matter. Note the traps.

## 2. Results
Tables and output. Addresses in hex. Sizes in bytes.

## 3. What this changes
Which earlier doc/row is affected, and how.

## 4. Limits
What was not checked and why. A limit is not a failure; an unstated limit is.
```

### 12.5 Claim lifecycle

1. Find something, write it with evidence.
2. Add or update the relevant row in `docs/06-audit-report.md` §6 (✅ verified / ⚠️ open).
3. If it corrects an earlier doc: append a `CORRECTION` block to that doc, and add a §8 row here.
4. If it closes a limit: say so where the limit was declared (doc 40 §5, doc 06 open items, etc.).

### 12.6 Commit and PR conventions

- Subject: `what changed (docs NN)` — e.g. `nvgpucomp32 dispatch: 10 tags including PROFAGGR (docs 38)`.
- Body: the evidence. Commands, key addresses, what it retracts. The history is a work log; treat it
  as part of the record.
- One logical finding per commit/PR. Refactors and typo sweeps go separately and are labelled as such.
- PR description: (1) the claim, (2) the command output proving it, (3) affected docs, (4) what you
  could not check.

### 12.7 Review checklist

A PR is ready when all of these are answerable "yes":

- [ ] every number traces to a shown command, address or file region;
- [ ] the doc states its limits;
- [ ] no binary, dump, vendor source or licence text is included;
- [ ] no personal data (§13);
- [ ] `docs/06` matrix updated if a claim is added/changed;
- [ ] superseded claims corrected by a new doc, not edited away;
- [ ] the commit message contains the evidence, not a restatement of the title.

### 12.8 Open items that need only a laptop and patience

These are genuine gaps, good first contributions:

- **Entry-anchored interprocedural tracking** for the ~165 unresolved x64/ARM64 registry
  sites (helper-set phk, handle-through-return — docs 57/63) — needs call-graph dataflow.
- **`NVOMEGA_KNOBS` value syntax and knobs-file path** (doc 39 §6) — needs controlled experiments on
  a throwaway install.
- **Windows miniport/NDIS internals** and **`nvpcf.sys` body** (doc 06 §6 rows ④/⑤).
- **The platform-settings key grammar** (`docs/41` §4): enumerate the parser's key set cleanly
  (without overcounting shader tokens) and map it to the `.bss` registry entries.
- **Ports**: the same census on 570/580 branches, ARM64 Linux, or the Windows equivalents would show
  which findings are version-specific.

If you want to take one, open an issue saying which, so two people do not walk the same function.

## 13. Privacy and data policy

This repository is public and intended to stay free of anything that identifies a person or a
specific machine:

- **Never commit**: home-directory paths with a username (use `$HOME` or `<work>`), hostnames,
  `machine-id`, product/board serials, GPU UUIDs (`GPU-…`), MAC addresses, IP addresses, account
  names, access tokens (including vendor-shipped ones — describe them, do not paste them), or
  anything from `/proc/sys/kernel/random/uuid`-style identity files.
- **Hashes of public artefacts are fine** and are how the audit pins versions.
- Vendor-shipped tokens found during analysis are reported as *findings* ("an 86-char token exists in
  file X"), never reproduced.
- **Carve-out — vendor identifiers inside quoted evidence**: third-party build-machine usernames in
  PDB paths (`pdb-build-paths.txt`, doc 11 §4) are reproduced verbatim *because the leakage is
  itself the documented finding*. The rule above governs the author's and contributors' own
  identifiers, never third-party evidence.
- If personal data lands in a commit, tell the maintainer; the response is a history rewrite, not a
  follow-up commit, because the old version stays fetchable otherwise. This repository's history was
  scrubbed once for exactly this reason, so commit hashes before that rewrite differ from any copy
  you may have cloned earlier.
- Automated checks are welcome: a pre-commit hook or CI grep for the patterns above is a useful
  contribution in its own right.

## 14. Licence, citation and legal

- **No NVIDIA code, binaries, headers or documentation are redistributed here.**
- Analysis for interoperability, performance tuning and security review is the intended use. If you
  are NVIDIA and want something changed or removed, open an issue.
- Prose and tables in `docs/` are offered under **CC BY 4.0**; reproduction scripts under **MIT**.
  Contributions are accepted under the same terms.
- Findings are provided **as is**, with no warranty. Applying driver- or hardware-level changes is
  your own risk; the docs are explicit about which ones are reversible.

## 15. Contact

Open an issue for corrections, questions or claims. For a security-relevant finding in this
repository (e.g. a leaked secret), say so in the issue title and do not paste the secret itself.
