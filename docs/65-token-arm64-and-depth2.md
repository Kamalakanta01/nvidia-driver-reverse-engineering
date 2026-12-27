# ARM64 token-BFS (47/0/46) and x64 depth-2 = depth-1 — the helper-return class stays unobserved

Date: 2026-12-13. Final registry-tracking pass: token-based interprocedural BFS on ARM64
(doc 64's method ported: x0 threading, EC stub-map resolution, depth-1 helper inlining),
plus x64 depth-2 inlining rerun. All runs sequential (8 GB RAM ceiling — three earlier
attempts OOM-killed under concurrency; recorded at the time; the surviving OOM notes are in docs 66/67 — verification-round citation fix).

## 1. ARM64 token results (93 sites, 12 binaries)

**47 MATCH / 0 MISMATCH / 46 unresolved.** Distribution is lopsided and informative:

| binary | MATCH | unresolved |
|---|---|---|
| `nvd3dumax.dll` | 20 | 4 |
| `nvwgf2umax.dll` | 9 | 7 |
| `nvdirectsrax.dll` | 5 | 2 |
| `_arm64_nvngx.dll` | 2 | 6 |
| `nvogla64.dll` | 2 | 0 |
| `nvcudaa64.dll` | 1 | 0 |
| `nvopencla64.dll` | 1 | 0 |
| `nvapia64_impl.dll` | **0** | **19** |
| others (dbInstaller, nvcuvida64, nvfbca64, nvngx_update) | 7 | 8 (verification round: printed 12; corrected to reconcile with this doc's own 47/0/46 headline and doc 66's breakout of the same four binaries: 3+1+2+2=8) |

The encoder UMDs (`nvd3dumax`/`nvwgf2umax`) resolve under token semantics exactly as their
x86/x64 twins did — same single-open pattern (doc 48/49). `nvapia64_impl` resists entirely
(0/19): its queries go through a wrapper table the token tracker can't thread (handle
materializes from a struct field, not a register/slot lineage). Doc 49's `EnableCE`
mismatch does not reproduce as MISMATCH here (lands unresolved) — third tracker variant,
third verdict shape; the pairing remains retracted as unproven.

## 2. x64 depth-2 = depth-1 (identical totals)

Depth-2 inlining rerun over all 214 x64 sites: **72 MATCH / 0 MISMATCH / 142 unresolved —
byte-identical verdicts to depth-1** (doc 64). No site needed a second inline level, and
none flipped. Combined with doc 64's finding, the helper-return threading hypothesis is now
tested at depths 1 and 2 with zero attributable resolutions: **every proven pair in 336
sites is intra-function slot flow** (esp / ebp / r11 / token-from-local-open). The
interprocedural class, if it exists in the unresolved residue, is not reachable by
inlining these helpers — the handles move through memory (struct fields, heap) instead.

## 3. Combined final accounting (336 sites)

| arch | proven ≥ | mismatches | unresolved ≈ | best method |
|---|---|---|---|---|
| ARM64 | 47 | 0* | 46 | token BFS (this doc) |
| x64 | ≥99 | 1 | ≤114 | offset tracker floor; token corroborates 72 |
| x86 | 25 | 0 | 4 | ebp-aware + unified BFS |
| **total** | **≥171 (51%)** | **2 standing** | **~165** | |

*ARM64's standing mismatch (`EnableCE`) is method-unstable (doc 49/50/65 three shapes);
counted once in the 2. Per-site unions across methods remain uncomputed (verdicts not
persisted per-site in early runs) — floors only, stated everywhere.

## 4. What this closes

- Doc 51 §5 / doc 57 §3 / doc 64 §4's "true interprocedural tracking" item: **run at token
  level, depths 1–2, both 64-bit arches**. Result: the class is empirically empty in the
  resolvable set; residue is memory-resident handles + unanchorable entries. That is a
  proven limit with measurements, not an omission.
- Registry surface final state: env channel fully censused (1,493/1,290), registry channel
  censused (2,164 sites) with ≥171 handle-proven pairings, 2 retracted pairings, ~165
  unresolved concentrated in memory-handle patterns.

## 5. Limits

- Depth ≥3 helper chains and heap-resident handles not tracked (would need shape analysis).
- ARM64 `nvapia64_impl` pattern (0/19) uncharacterized beyond "not register/slot lineage".
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## ADDENDUM (2026-12-13, doc 66) — §4's memory-resident class resolved for ARM64

Shape-aware slot keys (base-register + displacement) prove 69/93 ARM64 sites (was 47):
the "memory-resident" handles were struct-field slots off callee-saved base registers
(hand-walked in nvapia64_impl: phk=[x26+0xd0], query ldr x0,[x26+0xd0]). §3's ARM64 row
superseded: 69 MATCH / 1 mismatch (dbInstaller PathPrefix, new) / 23 unresolved.
Combined proven ≥193/336. x64 shape-aware pass not run (doc 57 anchored sim covers exemplar).

## Verification-round note (2026-12-27)
- §3's "~165" unresolved does not sum exactly with the printed columns (46+114+4 = 164; and
  171+2+165 = 338 ≠ 336). The totals tables of docs 63/65 predate doc 72's final reconciliation
  (262 proven + 74 unresolved = 336) — doc 72 is authoritative.
