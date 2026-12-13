# Token-based interprocedural tracking (x64) — 72 proven, 0 mismatches; helper-return class still unobserved

Date: 2026-12-13. Third x64 method: **handle-token BFS** — instead of slot addresses, track
handle *identity tokens* (`('open', callsite)`) through registers and stack slots, inlining
internal helper calls at depth 1 so a handle opened inside a helper and returned in `rax`
threads to the caller's query. Entry-anchored (int3 padding), path-sensitive.

## 1. Results (214 x64 sites)

| verdict | count |
|---|---|
| MATCH (token from paired open reaches query rcx) | **72** |
| MISMATCH | **0** |
| unresolved | 142 |

Zero mismatches under token semantics — every site where the handle's provenance is
mechanically traceable traces to the paired open. (First-event aggregation bug initially
manufactured 17 false mismatches, including the hand-proven `nvdisps` site; fixed by
aggregating all BFS path events at the query — recorded because it is the same failure
class as docs 51/57's tracker bugs.)

## 2. Relation to previous x64 methods

| method | MATCH | MISMATCH | unresolved |
|---|---|---|---|
| offset tracker (docs 49–51) | 99 | 1 | 114 |
| entry-anchored BFS (doc 57) | 73 | 1 | 140 |
| **token interprocedural (this doc)** | **72** | **0** | **142** |

Per-site verdicts of the first two methods were not persisted, so exact unions are not
computable from saved artifacts; the proven floor remains 99 for x64. The token method's
72 are an independent corroboration set (different failure modes: it loses sites whose
handles move through memory constructs it doesn't model, wins sites whose handles cross
call boundaries). **No resolved pair in any method required actual helper-return
threading to prove** — inlined helpers' tokens appear in the lineage sets but every MATCH
is also consistent with intra-function slot flow. The helper-return class that docs 51/57
hypothesized remains **unobserved in any proven pair**.

## 3. Combined standing (336 sites)

| arch | proven ≥ | mismatches | unresolved ≈ |
|---|---|---|---|
| ARM64 | 44 | 1 | 48 |
| x64 | ≥99 | 1 | ≤114 |
| x86 | 25 | 0 | 4 |
| **total** | **≥168** | **2** | **~166** |

## 4. Limits

- Depth-1 inlining only; helpers calling helpers (depth ≥2) taint to unresolved.
- Token identity is per-open-callsite; a helper opening the same key twice produces two
  tokens and the pairing check is exact-address — correct but brittle to scheduling variants.
- Memory-resident handles (stored to heap/struct, reloaded later) lose token tracking.
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.
