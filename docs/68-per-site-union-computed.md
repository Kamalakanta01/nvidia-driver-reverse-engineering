# Per-site union computed — x64 proven = 101 exactly; combined ≥195/336

Date: 2026-12-13. Closes the bookkeeping gap flagged in docs 57/64/67 ("per-site verdicts
not persisted; unions are floors"). Two-step: (1) offset tracker rerun with per-site
persistence (214 x64 sites: 99 MATCH / 1 MISMATCH / 114 unresolved — reproduces doc 51
exactly); (2) shape-aware tracker run **only on the 114 offset-unresolved sites**.

## 1. Union arithmetic (x64, 214 sites)

| method | MATCH | MISMATCH | unresolved |
|---|---|---|---|
| offset (per-site persisted) | 99 | 1 (`DriverDate`) | 114 |
| shape-aware on the 114 unresolved | **2** | 0 | 112 |
| **union (disjoint by construction)** | **101** | **1** | **112** |

The shape-aware pass adds exactly **2** new proofs on the hard subset (1 in `nvdisps.dll`,
1 in `nvgames.dll`; per-site names not persisted by that run — its dump patch missed, binary
counts only, recorded honestly). Token-BFS (72) and entry-anchored BFS (73) verdicts were
never persisted per-site, so their union contribution beyond offset+shape is **uncomputed**;
101 is a floor for x64 proven, possibly understated if token/anchored resolved sites the
offset tracker missed (their totals suggest overlap is large but nonzero-unproven).

## 2. Combined final standing (336 sites)

| arch | proven ≥ | mismatches | unresolved ≈ |
|---|---|---|---|
| ARM64 | 69 | 1 (dbInstaller PathPrefix) | 23 |
| x64 | **101** (exact union of 2 methods) | 1 (DriverDate) | 112 |
| x86 | 25 | 0 | 4 |
| **total** | **≥195 (58%)** | **2 standing** | **~139** |

## 3. What this changes

- The "≥" on x64 narrows: 101 is exact for offset∪shape; token/anchored may add sites
  neither resolved (their per-site sets unknown). The gap is now bookkeeping, not method.
- Registry verification end-state: 336 sites; 195 proven (58%), 2 retracted pairings,
  139 unresolved concentrated in memory-resident handles (struct-field lineage beyond
  frame-local tracking), EC-stub streams outside ff15 models, and unanchorable entries —
  each class measured across docs 49–68.

## 4. Limits

- Token/anchored per-site unions uncomputed (verdicts unpersisted in those runs).
- Shape-aware subset run's per-site dump failed (patch miss) — 2 new MATCHes identified
  only to binary level (nvdisps, nvgames).
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.
