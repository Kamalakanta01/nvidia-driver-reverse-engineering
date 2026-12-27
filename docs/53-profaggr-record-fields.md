# `PROFAGGR` record fields determined — and doc 43's vtable claim corrected

Date: 2026-12-13. Closes doc 43 §6 (*"Record fields (what the 32/40 bytes contain) were not
determined — only strides"*). Agent-C sweep + main-agent verification (vtable dump and reader
ratio site re-disassembled independently — both confirmed). Binary: `nvgpucomp32.dll`, base
`0x10000000`.

## 1. Correction to doc 43 §3 (verified by main-agent dump)

Doc 43 said vtable1 "has 10 entries, none of them the descriptor's [2]–[5]". Dumping
`0x38f1fc0` shows **22 entries**, and `[16]–[21]` are **byte-identical to descriptor [0]–[5]**
(`0x1013e050, 0x1013e160, 0x1013e9c0, 0x10140400, 0x1013ea30, 0x10140800` — main-agent verified).
So the descriptor at RVA `0x38f2000` is not a separate table: it is the **shared tail** of both
vtables (`vt1+0x40` = `vt2+0x20`). Doc 43 §3's "10 entries" and "none of them" are both wrong;
its factory-difference findings (sentinel `0x30`/`0x38`, vtables `0x38f1fc0`/`0x38f1fe0`) stand.

## 2. The 32-byte record (stride `0x20`) — field map

| off | width | role (evidence) |
|---|---|---|
| `+0x00` | u64 A (lo@+0, hi@+4) | written by builder, `+=` by accumulator, read by reader → converted via `0x29cad0` (`vcvtuqq2pd`) |
| `+0x08` | u64 B (lo@+8, hi@+0xc) | same pattern; reader computes **B/A** (`divsd @0x1404b5`, `movss` out @`0x1404cc`) |
| `+0x10` | u64 hit-count (lo@+0x10, hi@+0x14) | `=1` at build, `+=1` (with `adc` carry into +0x14) at accumulate; reader max-scans **low dword only** (unsigned `cmovb @0x140545`) |
| `+0x18` | u64 id (lo@+0x18 written from src+0, hi@+0x1c written never-read) | copied out by reader (`→out+4`); hi dword written once, never read |

Zero-fill writes all 8 dwords first (`@0x1402e0–0x140310`, loop stride `add eax,0x20 @0x140317`).
Builder scatter-overwrites by index `i % count` via `0x29cb80` (64-bit modulo) — collisions
overwrite, not accumulate; accumulator re-hashes the same way then `+=` (including hit-count++).
Builder32 (`0x140240`) ← insert32 `0x13f220` (`@0x13f70f`); accumulator32 (`0x140570`) ← same
insert (`@0x13f6ef`); insert ← buffer-scan `0x13ef80` (`@0x13f026`, per nonzero 8-byte chunk).
Reader32 ← lookup32 `0x13e3d0` (`@0x13e449`, node+0x20) and iter32 `0x13e560` (`@0x13e58e`) —
both vtable slots (vt1[2]/[3]).

## 3. The 40-byte record (stride `0x28`) — same prefix + one more u64

Fields `+0x00..+0x1f` identical in shape (builder40 `0x140620`, accumulator40 `0x140a10`,
reader40 `0x140820`), plus:

| off | width | role |
|---|---|---|
| `+0x20` | u64 C (lo@+0x20, hi@+0x24) | written from src+8, `+=` accumulated, read by reader40 → **B/C** ratio (`divsd @0x140926`) |

Reader40 emits 16-byte output records `{B/A, B/C}` floats; reader32 emits 4-byte `{B/A}`.
**Asymmetry**: reader40 skips records with B==0 (`cmp [.+0xc],0; ja @0x1408b8` /
`cmp [.+8],0; jbe @0x1408bf`); reader32 emits every record. Zero-fill is 10 dwords
(`@0x1406c0–0x1406fe`). Insert40 `0x13f7c0` mirrors insert32 (node+0x28).

So the two strides are two instantiations of one aggregator template over
`{u64 A, u64 B, u64 hits, u64 id[, u64 C]}` — hardware-counter-style accumulators (A/B/C are
counter pairs; ratios are derived rates). Semantic names for A/B/C are **not** proven
(numerator/denominator positions only).

## 4. Reachability (why these bodies never showed in xrefs)

No direct `E8` call targets any descriptor slot body from outside the cluster; the descriptor
VA `0x138f2000` occurs once in `.text` (wrapper operand `@0x13e616`, doc 42). Readers/builders/
accumulators have **zero** `.rdata` pointers and zero outside-region callers — they are reached
only through vtable slots (vt1[11]=lookup32-area, vt2[10..13]=descriptor [2]–[5] equivalents)
and the insert path. Teardown/shrink/count touch **no record fields** (container pointers
only, doc 43 §4 stands); `0x108cb0` reserve writes only dword-vector slots — no record-fill
role (doc 43 §5's correction stands).

## 5. What this changes

- Doc 43 §6 closed: record layouts above (32 B: A/B/hits/id; 40 B: +C). Semantic names for
  A/B/C remain inference-grade.
- Doc 43 §3 vtable claims corrected (§1).
- No optimisation candidate: fields are dense counters; `+0x14` (hits hi) is reader-unread but
  accumulator-carry-required; `+0x1c` is written-once scratch. Nothing to reclaim.

## 6. Limits

- A/B/C semantic identities unproven (roles from ratio positions).
- `+0x18` hi dword: written, never read — u64-id vs dword+pad undecidable statically.
- Builder index-collision overwrite intent undecidable statically.
- Big neighbour functions (`0x13ea60` blob, `0x140cb0`, `0x140e60`) cleared by indexed-write
  grep over dumps, not line-by-line proof (agent C).
- Host-side descriptor consumers are outside the DLL (handed-out table) — not observable here.

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Verification-round note (2026-12-27)
- §2 and §4 give different vtable slot indices for lookup32 ("vt1[2]/[3]" vs "vt1[11]=lookup32-
  area"). One is a typo; not re-adjudicated against the binary in this pass. Flagged.
