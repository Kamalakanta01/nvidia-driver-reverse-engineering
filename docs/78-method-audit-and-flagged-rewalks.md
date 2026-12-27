# Method audit across all census layers + the three flagged re-walks — all closed

Date: 2026-12-27. Two jobs: (1) rule out the doc-77 tracker blind spot (same-register
`adrp+add` only) for every other census layer, by reading each layer's actual extraction
method; (2) re-walk the three cheapest counts Round 71 flagged "unreconciled, not re-walked"
(gpucomp table sizes, docs 44/45's 96-vs-83 importers, doc 46's 1,555/1,010 figures).

## 1. Blind-spot audit — every census layer, by its actual method

The 98→389 correction happened because the kernel-settings scanner tracked only
`add xA, xA, #off` (same-register). Each other layer was checked at the scanner level:

| layer | count | extraction method (source-verified) | vulnerable? |
|---|---|---|---|
| NVOMEGA knob names (doc 61) | 527 | transform-inversion decode of the **whole descriptor blobs** (A=names, B=descriptions) using the registry's own routine `0x2d6ced0`; "527 entries, 527 distinct names, 0 non-ASCII after decode" | **No** — no pointer tracking |
| GSP-RPC names (doc 04) | 281 | **direct table dump** of the contiguous 281×8 B pointer table @ `0x14126fa30`; span arithmetic + 16 landmark indices + header verified (Round 71 fixed the NUM_EVENTS header) | **No** — the table defines the census |
| Linux env knobs (docs 40/41) | 848/809 | byte-exact `e8 rel32` call-site scan → `getenv` PLT stub; argument = `lea rdi,[rip+d32]` ending exactly at the call (`48 8d 3d`), printable-C-string verified | **No** — RIP-relative lea is one instruction; no chains |
| Windows env knobs (docs 44/45) | 1,493/1,290 | `wincensus-arm.py` (re-read this round): the `add` handler has **both** branches — same-register *and* `elif group(2) in REGS and REGS[group(2)][0]=='addr'` (different-register), plus `mov` reg→reg propagation; x86 rows use `push imm`/`mov reg,imm`, x64 rows byte-exact `lea [rip+d32]` | **No** — already tracked both forms |
| Windows registry knobs (doc 46) | 2,164 | `agent2-regcensus.py` (re-read this round): single `add` branch covering **both** forms (`group(2) in REGS → REGS[group(1)] = addr(rn)+imm`) plus explicit clobber-pop (`elif m: REGS.pop(...)`) | **No** — cleanest tracker of the set |
| Kernel `_DDRDATA` settings (docs 74/76) | 98 → **~389** | the vulnerable scanner — same-register only | **Yes — fixed in doc 77** (corrected tracker: 623 refs / 453 VAs / 291 clean new names) |

**Closure:** the blind spot was unique to the kernel-settings layer. No other census number
in the audit is affected by this bug class; no further corrections are owed from it.

## 2. gpucomp table sizes — sentinel-terminated re-walk (closes the Round 71 flag)

Definitive slot-by-slot classification from our 620.85.02 `libnvidia-gpucomp.so`
(sections parsed cleanly this time; `.text` @ `0x3c2ff0`, size `0x4ded4c1`):

| table VA | sentinel-terminated run | what follows | doc 13 said | doc 15 said |
|---|---|---|---|---|
| `0x79fa7d0` | **17** | NULL, then more text | 16 ✗ | 17 ✓ |
| `0x79fa7e0` | **15** | NULL | 15 ✓ | 17 ✗ |
| `0x79fa860` | **5** | 3×NULL, then 13 more text (a second sub-table or padding) | 13 ✗ (as one run) | 15 ✗ |
| `0x79fa8a0` | **13** | 3×NULL | 13 ✓ | — |
| `0x79fa920` | **40+** (no sentinel within 40 slots) | — | 16 ✗ | 18 ✗ |
| `0x79fab00` | **12** | other, NULL, 3 text | 14 ✗ | 15 ✗ |

**Resolution:** the tables are NULL-terminated runs; docs 13/15 used undocumented
region-based rules and neither is reproducible from the artifact. The GLSPIRVC table
(`0x79fa8a0` = 13) is now **triple-confirmed** (doc 13, doc 06's "GLSPIRVC → 13 entries",
this re-walk). Table addresses and first functions remain rock-solid (exact match across
docs 13 and the .so). The `0x79fa920` 40-slot-vs-claimed-16-dispatched question needs the
dispatcher re-walk; no downstream conclusion depends on the counts. Doc 13 carries an
addendum pointing here.

## 3. Docs 44/45 "96 vs 83" importers — fresh independent scan: 96 confirmed

Fresh scan of the whole `Display.Driver` tree: 272 files → **195 PE** (MZ-checked,
pefile-parsed) → **96 import an environment-lookup API** (`GetEnvironmentVariableA/W`,
`getenv`, `_getenv`). By machine: **x86 20 / x64 37 / arm64 39**.

- Doc 44's headline "96 of the 205 binaries" is **correct** — now triple-confirmed
  (doc 44 §1, doc 45 §4's table, this scan).
- Doc 44 §1's arch table (17 x86 + 9 x64-pure + 33 ARM64-pure + 24 EC = 83) is a
  **non-exhaustive breakdown**: 13 importers fall outside its rows, bounded per machine —
  x86 20 vs 17 (+3), x64-machine 37 vs 33 (9 pure + 24 EC) (+4), arm64 39 vs 33 (+6).
  The rows were written as arch-class exemplars, not a partition; the addendum to doc 44
  records the per-machine truth.
- Population note: 195 MZ-PE files vs doc 44's "205 files" — the delta is ~10 non-PE
  `.bin`/firmware members the earlier count included as "binaries"; importers are unaffected.

## 4. Doc 46's registry figures — ground-truth JSON (`agent2-perbin.json`, 91 entries)

| figure | doc 46 | ground truth (summed) | verdict |
|---|---|---|---|
| total sites | 2,164 | **2,164** | ✓ exact |
| arg2 recovered | 1,406 | **1,406** (strict2 1,109 + lenient2 297) | ✓ exact |
| arg3 recovered | 259 | **259** (strict3 146 + lenient3 113) | ✓ exact |
| "recovered args" headline | **1,555** | no reachable combination (closest: a2+strict3 = 1,552; a2+a3 = 1,665) | ✗ transcription error → **1,665** (strict 1,255) |
| distinct names | "205 strict + 93 inferred" | `agent2-envnames.json`: **249 distinct names** (name→arch map) | JSON authoritative; 205/73/93 not recomposable from persisted data |

The 1,010-sites/978-literal figure (doc 46 §2.4's "full `.run` adds cudadebugger" claim)
stays flagged: it is agent-1's reported output whose file-set basis was never restated;
nothing persisted allows reconstruction.

## 5. Still open (recorded, deliberately not re-walked)

- **Doc 22's `0x23b3f8` provenance**: the Ghidra dump was session-local and is gone —
  permanently unadjudicable; the conflict is recorded (Round 71).
- **Doc 34's `cmn` gloss and doc 36's `0x596b6e0` vs `0x59646e0`**: need targeted binary
  re-walks of the CUDA terminal region / the NVAPI thunk respectively; both flagged,
  neither affects a conclusion.
- **Doc 77 §6**: ~234 builder entries' per-entry {dest,default} (names fully censused;
  linear-dataflow limit; no payoff).

Doc 06 §6: 34 ✅ / 0 ⚠️.
## Addendum (same round): doc 36's address conflict RESOLVED

Doc 36 §2's `0x596b6e0` vs `0x59646e0` adjudicated against `nvwgf2umax.dll` directly:
all three dispatch sites show `adrp #0x5964000` + `ldr [x8,#0x6e0]` → the shared slot is
**`0x59646e0`**; the body text was the wrong transcription (fixed in place + addendum in
doc 36). Remaining open from §5: doc 22's `0x23b3f8` (dump lost — permanent), doc 34's
`cmn` gloss (needs the terminal-region re-walk), doc 77 §6's ~234 entries' defaults.
