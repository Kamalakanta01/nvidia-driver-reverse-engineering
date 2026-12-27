# Shape-aware over the x64 residue: 1 of 107 — the residue is not struct-field slots

Date: 2026-12-17. Tests doc 69 §3 class (1) directly: run the shape-aware tracker (doc 66's
method — base-register+displacement slot keys, the one that won **+22** on ARM64 because that
residue was struct-field handles) over the **107 x64 sites still unproven after the
four-method union** (doc 69). Result: **1 MATCH, 106 unresolved, 0 mismatch.**

## 1. The negative result

The single new proof is in `nvdisps.dll` (a site the offset/anchored/token trackers missed
but the base-register keys reach). The other **106 do not resolve** — despite the method
that resolved 22 ARM64 struct-field sites.

This is the point: **the x64 residue is a different obstruction class from the ARM64 one.**
Doc 66's +22 came from handles living in `[x26+0xd0]`-style struct fields off callee-saved
bases. The x64 residue does not have that shape — its 106 unresolved are the other three
classes doc 69 §3 named, now confirmed by exhausting the fourth method against them:

1. **EC-stub x64 stream** (`nvapi64_impl` 0/20, `nvcuda64` 0/1, `nvwgf2umaxec` 0/10,
   `nvogla64ec` 0/2 …): these binaries call registry APIs through EC dispatch stubs, not the
   `ff 15`/`e8` IAT pattern this tracker models. Doc 64's token-BFS stub-map covers a subset
   at token level; shape-aware (this run) is `ff 15`-only and correctly abstains.
2. **Unanchorable entries** — no int3 run within 0x800 B (docs 52/57); BFS skips by design.
3. **Deep interprocedural / memory-resident beyond frame** — handles that move through heap
   or non-frame-resident memory (the doc 69 class that shape-aware was *hoped* to close).

## 2. Method-yield (final, x64)

The doc-69 union of **107** is offset(99) ∪ anchored(73) ∪ token(72) — shape-aware's
per-site verdicts were never persisted (empty dump in every run), so it is *not* in that 107.
Shape-aware's independent additions, from the logs: **+2** on the offset-unresolved 114 (doc
68) and **+1** here on the union-unresolved 107 (`nvdisps`). Whether those 3 overlap the 107
cannot be computed without per-site shape verdicts — so the honest statement is: shape-aware
adds **at most 3** x64 sites beyond the three-method union, against **+22 on ARM64**. That
asymmetry *is* the finding. Every demonstrated technique has now been pointed at the x64
residue and its yield measured; the 106 are not "untried" — they are "tried, and the method's
addressing model doesn't fit them."

## 3. Combined final standing (unchanged)

**201/336 (60%) proven**, 2 standing mismatches, 134 unresolved — now with the shape-aware
class (1) of doc 69 §3 **empirically closed for x64** (yield 1/107, not the ARM64 22/46).

## 4. What this changes

- Doc 69 §3 class (1) "memory-resident handles" is **disproven as the dominant x64
  obstruction** — if it were, shape-aware would have won ~20 here as it did on ARM64. It won
  1. The x64 residue is dominated by EC-stub stream + unanchorable entries, not frame-foreign
  struct fields.
- Registry verification is closed at method level with a *measured* negative on the last
  untried technique. No further tracker variant is justified without a new evidence class
  (e.g. heap-shape analysis, which needs dynamic execution — user-dependent).

## 5. Limits

- Per-site shape-aware verdicts not persisted again (dump patch still empty — the `-u` flush
  writes counts, not per-site); the +1 is identified to binary (`nvdisps`) from the log.
- EC-stub x64 sites could in principle be covered by extending shape-aware with doc 64's
  stub-map; not attempted (would re-resolve token-method sites, not new ones).
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## RETRACTION (2026-12-20, doc 72) — §5's EC-stub claim was wrong

§5 asserted the EC-stub extension "would re-resolve token-method sites, not new ones." That
was an assertion, not a measurement. Doc 72 measured it: running the **ARM64** shape-aware
tracker on the hybrids' ARM64EC stream (the stream their registry calls are actually in —
doc 45) resolves **60 net-new sites** that no x64 method could reach. The x64 residue was a
*tooling* limit (wrong disassembly stream), not a method limit. This doc's x64 "1/107" stands
as a measurement of the **x64-stream** methods only; the ARM64-stream result supersedes the
closure framing in §4.

## Verification-round note (2026-12-27)
- §3's "Combined final standing (unchanged) 201/336" understates this doc's own result: the run
  proved 1 site in a set disjoint from doc 69's 107 proven, so the floor is **≥202**. The
  conservative hold was later counted in doc 69's SUPERSEDED addendum ("+1 from x64 shape" → part
  of the path to 262, doc 72).
