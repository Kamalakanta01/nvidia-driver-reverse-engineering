# The ARM64EC stream resolved — +60 sites; exact union 168/214; combined 262/336 (78%)

Date: 2026-12-20. **Corrects doc 70's central claim.** Doc 70 §5 asserted, without measuring,
that extending the stub-map/token method to the EC-stub x64 sites "would re-resolve token-method
sites, not new ones." That was an assertion, not evidence. This doc measures it — and the
assertion was **wrong**.

## 1. What was measured

The unresolved x64 set was first classified by machine kind (measured, not assumed):
**81 of 107** union-unresolved sites live in **ARM64EC-hybrid** binaries (`.a64xrm` present),
only 26 in pure x64. Doc 45 had already established that a hybrid's `.text` is **ARM64** code
with only ~5 KB of x64 thunks — so the x64 trackers (offset/token/shape, all disassembling
`ff 15`/`e8` IAT patterns) were reading ARM64 bytes as garbage and correctly abstaining. The
registry calls are real; they were in a stream no x64 tool could see.

The fix: run the **ARM64 shape-aware tracker** (doc 66's method — base-register+displacement
slot keys, EC dispatch-stub resolution, x0/x4 handle threading) on the hybrids' ARM64 stream.
Gated on `.a64xrm` so pure-x64 binaries are correctly skipped (verified: `nvdisps` bytes
*misdecode* as ARM64 but lack `.a64xrm` and are excluded).

## 2. Result — three parallel shards, disjoint binaries

| shard | binaries | MATCH | unresolved |
|---|---|---|---|
| 1 | `nvd3dumaxec` | 18 | 6 |
| 2 | `nvapi64_impl`, `_nvngx`, `nvopencl64`, `nvcuda64` | 22 | 10 |
| 3 | `nvwgf2umaxec`, `nvdirectsraxec`, `nvdiagclt64`, `nvogla64ec`, `nvcuvid64` | 20 | 5 |
| **total** | 10 hybrid binaries | **60** | **21** |

**60 net-new sites** — none proven by offset, token, anchored, *or* x64 shape-aware. This is
the direct refutation of doc 70 §5: the EC-stream extension resolves 60 sites that **no prior
method could**, because it is the only method that disassembles the stream the calls are in.

## 3. Exact five-method union (x64, 214 sites)

Merging all persisted per-site verdicts (offset ∪ token ∪ anchored ∪ x64-shape ∪ arm64ec):

| | sites |
|---|---|
| proven by ≥1 method | **168** |
| proven by offset/token/anchored only | 107 |
| + x64 shape-aware (net) | +1 (`nvdisps`) |
| + **ARM64EC stream** (net) | **+60** |
| unresolved after all five | **46** |

The 2 mismatch-carrying sites are unchanged outliers: `D3DX` (`nvgames`) — anchored says
MISMATCH but token+shape say MATCH (proven; anchored is the outlier); `DriverDate` (`nvsvc64`)
— offset MISMATCH, unresolved elsewhere (pairing stays retracted, doc 51).

## 4. Residue (46 x64 unresolved, measured)

| kind | sites | binaries |
|---|---|---|
| ARM64EC-hybrid | 21 | `nvapi64_impl` 6, `nvd3dumaxec` 6, `_nvngx` 4, `nvogla64ec` 2, `nvdiagclt64` 2, `nvcuvid64` 1 |
| pure x64 | 25 | `nvgames` 7, `nvdisps` 7, `nvxdapix` 4, `nvui` 3, `nvwss` 2, `nvsvc64` 1, `nvshext` 1 |

The 21 hybrid residue are sites the ARM64 stream tracker *did* reach but could not thread a
handle through (deep interprocedural / heap-resident within the EC stream). The 25 pure-x64
are the genuine hard residue (docs 69–70 classes).

## 5. Combined final standing (336 sites)

| arch | proven | method |
|---|---|---|
| ARM64 (pure, 0xaa64) | 69 | shape-aware (doc 66) |
| x64 (0x8664, pure + hybrid) | **168** | five-method union (this doc) |
| x86 (0x14c) | 25 | ebp-aware + unified BFS (docs 60/63) |
| **total** | **262 / 336 (78%)** | |

Standing mismatches: 2 (both retracted pairings). Unresolved: 74 (46 x64 + 23 ARM64 + 4 x86 +
1 ARM64-PathPrefix-mismatch site), each with a named obstruction.

## 6. What this changes

- **Doc 70 §5 retracted**: the EC-stub extension does *not* merely re-resolve known sites —
  it resolves 60 net-new. The "method-limit closure" framing in doc 70 was premature; the
  limit was a *tooling* limit (wrong stream), not a method limit.
- Doc 69's x64 "107 union" → **168** (exact, five methods).
- The registry verification is no longer "closed at method level with a measured negative" —
  it is closed at a **higher** level: 78% proven, with the remaining 74 each carrying a
  measured obstruction and no untried static technique remaining for them.

## 7. Limits

- The 21 hybrid residue were reached by the ARM64 tracker but not threaded — deep
  interprocedural/heap within the EC stream; no further static technique identified.
- Per-shard BFS used the 20k-step cap; a site truncated by the cap counts unresolved (could
  undercount slightly).
- Per-site verdicts persisted for all five methods (`union-final.json`); the union is exact
  for the persisted set.
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.
