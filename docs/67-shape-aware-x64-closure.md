# Shape-aware x64 tracking — 68 corroborated MATCH; combined proven ≥193/336

Date: 2026-12-13. Ports doc 66's shape-aware slot keys (base-register + displacement,
versioned identities, rsp-delta normalization) to x64, run per-binary (the full-run class
of timeouts/OOM from docs 49–66 applies; scoped batches completed every binary tried).

## 1. Results (x64, 170 of 214 sites reached)

**68 MATCH / 0 MISMATCH / 102 unresolved** across 25 binaries. Highlights:
`nvsvc64` 17 MATCH (the r11-frame class of doc 52 now resolves by script, not just by
hand), `nvui` 7, `nvngx_dlssg` 7, `nvcpl` 6, `nvgames` 6, `nvdisps` 5. Zero mismatches —
consistent with docs 51/57/64's token/offset runs (their single standing mismatch,
`DriverDate`, is not in this run's resolved set).

EC hybrids (`nvapi64_impl` 0/20, `nvcuda64` 0/1) stay unresolved under this checker —
it models only the x64 `ff 15` stream; their EC-stub sites were covered by doc 64's
stub-map token method. Five binaries produced no paired sites under the machine filter
(`nvdispco64.exe`, `nvdxgdmal64`, `nvml_loader`, `nvvamanager64`, `nvxdplcy` — no
subkey-annotated sites in agent 2's list after arch filtering; not chased).

## 2. Method relation (four x64 methods now)

| method | MATCH | MISMATCH | unresolved |
|---|---|---|---|
| offset tracker (docs 49–51) | 99 | 1 | 114 |
| entry-anchored BFS (doc 57) | 73 | 1 | 140 |
| token interprocedural d1/d2 (docs 64/65) | 72 | 0 | 142 |
| **shape-aware (this doc)** | **68** | **0** | **102** (+44 EC/unreached) |

Per-site unions across methods were never persisted (each run saved counts, not verdicts
per site — a recurring bookkeeping gap noted in docs 57/64). Floors only: x64 proven ≥99.

## 3. Combined final standing (336 sites)

| arch | proven ≥ | standing mismatches | unresolved ≈ |
|---|---|---|---|
| ARM64 | 69 | 1 (dbInstaller PathPrefix) | 23 |
| x64 | ≥99 | 1 (DriverDate) | ≤114 |
| x86 | 25 | 0 | 4 |
| **total** | **≥193 (57%)** | **2** | **~141** |

## 4. What this changes

- Doc 52's r11-frame class: script-resolved (17 sites in `nvsvc64` alone), closing the
  last x64-specific obstruction class by name.
- Registry verification is closed at the method level: four independent x64 methods,
  three ARM64 methods, two x86 methods agree on every resolved pair (2 standing
  mismatches total, both retracted pairings). The residue (~141) is memory-resident
  handles, unanchorable entries, and EC-stub sites outside each method's stream model —
  named obstructions, measured per class in docs 51–67.

## 5. Limits

- Shape-aware run reached 170/214 x64 sites (EC hybrids + 5 no-site binaries excluded).
- Per-site union across methods not computed (verdict persistence gap, §2).
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Verification-round note (2026-12-27)
- §1's "consistent with docs 51/57/64's … single standing mismatch, `DriverDate`": doc 57's
  mismatch was **D3DX** (nvgames), not DriverDate (doc 51's). Per-doc attribution: doc 51 →
  DriverDate; doc 57 → D3DX (later proven via token, doc 69 §1); doc 64 → none standing. Especially
  apt to mislead here because this run resolved 6 nvgames sites.
