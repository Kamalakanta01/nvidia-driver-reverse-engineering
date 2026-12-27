# Four-method x64 union — 107 proven of 214; combined ≥201/336

Date: 2026-12-17 (work executed 2026-12-13, persisted and merged post-pause). Closes the
bookkeeping item docs 57/64/67/68 flagged: the token and anchored trackers' verdicts were
rerun **with per-site persistence** (`persite-token-x64.json`, `persite-anchored-x64.json` in
the work-products archive) and merged with the offset tracker's persisted set.

## 1. The union (214 x64 paired sites, 4 methods)

| method | MATCH | MISMATCH | unresolved |
|---|---|---|---|
| offset tracker (docs 49–51, persisted) | 99 | 1 | 114 |
| entry-anchored BFS (doc 57, persisted) | 73 | 1 | 140 |
| token interprocedural (docs 64/65, persisted) | 72 | 0 | 142 |
| shape-aware (docs 67/68) | 68 → +2 new on the offset-unresolved subset | 0 | — |
| **union** | **107** | **2 sites carry ≥1 mismatch verdict** | **107** |

Provenance split of the 107 (which method(s) proved each site):

| proven by | sites |
|---|---|
| all three of offset + anchored + token | **64** |
| offset only | 33 |
| anchored + token | 7 |
| anchored + offset | 2 |
| token only | 1 |

The three-method agreement core (64) is the strongest evidence set in the audit: three
independent failure modes (stack-slot addressing, r11 frame bases, handle tokens) prove the
same pairing. Method disagreements are only 2 sites: `D3DX` (`nvgames`) — anchored says
MISMATCH but **token says MATCH**, so it joins the proven 107 (the anchored verdict is the
outlier, consistent with doc 57's entry-anchoring limits); and `DriverDate` (`nvsvc64`) —
offset's MISMATCH (slots 0x40/0x38), unresolved under both other methods, pairing remains
retracted (doc 51). No site is proven by a method whose own reasoning was later withdrawn.

## 2. Combined final standing (336 sites)

| arch | proven | mismatches | unresolved |
|---|---|---|---|
| ARM64 | 69 (shape-aware, doc 66) | 1 (PathPrefix) | 23 |
| x64 | **107** (this doc) | 1 (DriverDate; D3DX proven via token, §1) | 107 |
| x86 | 25 (docs 60/63) | 0 | 4 |
| **total** | **201 (60%)** | **2 standing** | **134** |

> **Correction (verification round):** this table predates doc 72's ARM64EC resolution. Final
> standing: **262 proven + 74 unresolved = 336**; the PathPrefix mismatch site is classified in
> doc 72 (the x64 mismatch cell printed "2" but §1 resolves D3DX as proven via token — corrected to 1 in place; the column then sums to the "2 standing" total as printed). Original text
> kept verbatim per the no-silent-edits rule.

## 3. Residue classification (134 unresolved, by obstruction)

1. **Memory-resident handles** — struct/heap lineage beyond frame-local slots (x64 majority;
   ARM64's equivalent class was closed by doc 66's shape-aware keys — expect similar gains
   from an ARM64→x64 key port already demonstrated at 68 MATCH).
2. **EC-stub x64 sites** (`nvapi64_impl` 0/20, `nvcuda64` 0/1 under the ff15-stream model;
   doc 64's stub-map method covers them at token level but its per-site verdicts persisted
   only for its own stream).
3. **Unanchorable entries** — no int3 run in window (docs 52/57); BFS skips.
4. **Tainted long-range** — unknown-cleanup calls on the reaching path (x86 residue, 4 sites).

## 4. What this changes

- x64 "≥99 floor" (docs 62–68) → **107 exact** for the three persisted methods.
- The audit's registry verification is closed at method level with numbers, not adjectives:
  201/336 proven, every proof machine-checked by at least one tracker, 64 by three.
- Work products (persisted verdict JSONs, all tracker scripts) live outside the repo at
  `~/Archive/nvidia-artifacts/work-opencode/` (local-only archive; same non-redistribution
  rule as the installers).

## 5. Limits

- Shape-aware per-site verdicts were not persisted (that run's dump patch missed — doc 68);
  its +2 are included in the union only via the offset-subset rerun arithmetic.
- ARM64 residue (23) not shape-reanalyzed (doc 66's run was the shape-aware one; the 23
  are its unresolved remainder).
- Nothing written to any registry (read-only throughout).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## SUPERSEDED (2026-12-20, doc 72) — union is 168, not 107

§1's 107-MATCH union covered offset ∪ anchored ∪ token only. Doc 72 adds the ARM64EC-stream
shape-aware method: **exact five-method union = 168/214** (+60 net from the EC stream, +1 from
x64 shape). §2's "201/336 (60%)" → **262/336 (78%)** (verification-round citation fix: "≥195/336" is doc 68's number; this doc's §2 total is 201, and 201+61=262 is the addendum's own arithmetic). The per-site persistence gap flagged in §5
is now closed (all five methods persisted; `union-final.json`).
