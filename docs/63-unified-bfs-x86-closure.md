# Unified BFS (esp+ebp) over the hard x86 subset — 9 more proven, 0 mismatches

Date: 2026-12-13. Final x86 pass: path-sensitive BFS tracking **both** esp- and ebp-relative
slots simultaneously (states carry espΔ, ebpΔ, register slot values, phk, taint), anchored at
the int3-padded function entry, over the 19 sites in the five binaries that still had
unresolved pairs after docs 51/60/62.

## 1. Results on the hard subset

| verdict | count | sites |
|---|---|---|
| MATCH | **9** | `nvcuda32` TdrLevel ×2, `nvopencl32` TdrLevel ×2, `nvd3dum` GOOP + InstallLocation ×3 (0x1021cc/0x1021cd/0x102207… subset) |
| MISMATCH | 0 | — |
| unresolved | 10 | tainted paths (unknown-cleanup calls on the reaching path), long-range (`opencl32` OpenCLDriverName ×2, open→query 0x83d) |

New proofs beyond doc 62's ebp tracker: the esp-frame `TdrLevel` sites in `nvcuda32` (1 of 3
here — the third remains tainted) and `nvopencl32` (2 of 3), plus `nvd3dum` GOOP/InstallLocation
sites whose opens are conditional (`cmp eax,2; jne` dual-open shape — BFS follows the success
path past the error-path `ret`, which linear trackers cannot). **Zero mismatches** in this run —
the doc 51 BFS mismatches on these same binaries do not reproduce under unified esp+ebp
tracking (they were normalization artifacts, consistent with doc 60's finding).

## 2. Combined proven core (floor, per-arch minima — overlaps uncomputed)

| arch | proven ≥ | mismatches | unresolved ≈ |
|---|---|---|---|
| ARM64 | 44 | 1 (EnableCE) | 48 |
| x64 | 99 | 1 (DriverDate) | ≤114 |
| x86 | 25 (18 ebp + 7 BFS-new) | 0 | 4–11 |
| **total** | **≥168 / 336 (50%)** | **2** | **~165** |

x86 is now effectively closed: 25 of 29 proven, 0 mismatches under the unified tracker, 4
remaining (tainted/long-range). The registry surface's unresolved mass is concentrated in
x64 (≤114) and ARM64 (48) — both needing entry-anchored interprocedural analysis of the
doc 57 class, extended to helper-return threading.

## 3. What this changes

- Doc 51's x86 BFS mismatches: withdrawn twice over (doc 60 ebp, this doc unified) — 0 x86
  mismatches under either frame-aware tracker.
- Doc 59's "interprocedural needed" for x86: **no** — every resolved x86 pair is
  intra-function (esp, ebp, or mixed frames with mid-function error returns). The wrapper-
  return pattern has still never been observed in a resolved pair.
- Remaining method class for x64/ARM64: entry-anchored simulation with handle-through-return
  threading (doc 57 §3) — the last named gap, now scoped to two architectures.

## 4. Limits

- BFS taints on unknown-cleanup calls; stdcall table covers `Reg*` + common CRT only.
- Union across methods (esp-BFS was doc 51's, ebp doc 60/62's, unified here) computed only
  as floor arithmetic, not per-site union.
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Verification-round notes (2026-12-27)
- §1's MATCH row says **9** but enumerates 7 sites (TdrLevel ×2 + ×2 + GOOP/InstallLocation ×3,
  with "… subset"); the run's verdict file was not persisted for this subset, so the enumeration
  cannot be completed here. The "1 of 3" in the body counts nvcuda32's full TdrLevel population
  (1 proven here, third remains tainted); the table's "×2" counts this run's esp-frame sites —
  different populations, both correct as written.
- Title/scope reconciliation: "9 more proven" vs §2's "25 (18 ebp + 7 BFS-new)" — 2 of the 9 are
  re-proofs of ebp-resolved sites (unstated at the time). The "19 sites in the five binaries" scope
  and the 10-run-unresolved vs "4 remaining" (11−7) do not reconcile under any reading stated in
  the doc; flagged.
- §2's "~165" total should be **166** (48+114+4; doc 64 has it right; 168+2+165 = 335 ≠ 336).
  Superseded overall by doc 72's final standing (262 + 74 = 336).
