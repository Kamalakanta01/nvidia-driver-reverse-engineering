# Shape-aware ARM64 tracking — 69 proven; memory-resident class was struct-field slots all along

Date: 2026-12-13. Final registry pass: slot keys generalized from sp-relative offsets to
**(base-register, displacement)** pairs with versioned base identities, so handles stored in
struct fields (`[x26+0xd0]`) track like stack slots. Motivating case walked by hand first
(doc 66 §1), then automated over all 93 ARM64 sites — scoped runs per binary (the full run's
state space explosion OOM-classed at 28 CPU-minutes with zero binaries finished; per-binary
scoping with 20k-step caps completed every binary).

## 1. The pattern (`nvapia64_impl.dll`, hand-walked)

```asm
0x180077c68: add x4, x26, #0xd0        ; &obj.field_d0 → phkResult (arg5)
0x180077c80: blr RegOpenKeyExA         ; via IAT slot 0x180494088
0x180077c90: ldr x0, [x26, #0xd0]       ; hKey = obj.field_d0
0x180077cb8: blr RegQueryValueExA      ; via IAT slot 0x1804940a8
```

`x26` is a callee-saved struct pointer (preserved across both calls); the handle lives in a
struct field, not a stack slot — invisible to every sp-relative tracker (docs 49–65). This
was doc 65's "memory-resident handles" residue, misclassified: the memory is a struct field
addressed off a preserved base register, fully trackable once slot keys carry the base.

(Agent 2's `a2='~SYSTEM\…'` value-name recoveries for this binary are bogus — `x1` at query
time is a string-view select (`csel` between `[x26]` and `x26`), not the subkey. The
*pairing* (subkey from open) is what handle proof uses; value names here remain lenient.)

## 2. Results (93 ARM64 sites)

**69 MATCH / 1 MISMATCH / 23 unresolved.**

| binary | MATCH | MISMATCH | unresolved | was (doc 65 token) |
|---|---|---|---|---|
| `nvd3dumax.dll` | 18 | 0 | 6 | 20 / 4 |
| `nvwgf2umax.dll` | 12 | 0 | 4 | 9 / 7 |
| `nvapia64_impl.dll` | **14** | 0 | 5 | **0 / 19** |
| `_arm64_nvngx.dll` | 6 | 0 | 2 | 2 / 6 |
| `nvdirectsrax.dll` | 7 | 0 | 0 | 5 / 2 |
| `dbInstaller.exe` | 4 | **1** | 0 | 2 / 3 |
| `nvcudaa64.dll` | 1 | 0 | 0 | 1 / 0 |
| `nvcuvida64.dll` | 1 | 0 | 1 | 1 / 1 |
| `nvfbca64.dll` | 2 | 0 | 2 | 2 / 2 |
| `nvngx_update.exe` | 3 | 0 | 1 | 2 / 2 |
| `nvogla64.dll` | 0 | 0 | 2 | 2 / 2 |
| `nvopencla64.dll` | 1 | 0 | 0 | 1 / 0 |

Net vs doc 65 token-BFS: **+22 MATCH** (47→69), −1 net mismatch accounting (new
`dbInstaller` `PathPrefix` mismatch; doc 49/65's `EnableCE` now lands unresolved, not
mismatch — its pairing remains retracted as unproven under every tracker).

## 3. Combined final standing (336 sites)

| arch | proven ≥ | mismatches | unresolved ≈ |
|---|---|---|---|
| ARM64 | 69 | 1 (dbInstaller PathPrefix) | 23 |
| x64 | ≥99 | 1 (DriverDate) | ≤114 |
| x86 | 25 | 0 | 4 |
| **total** | **≥193 (57%)** | **2 standing** | **~141** |

The x64 residue (≤114) is the same shape class in part (struct-field phk via r11-frame —
doc 57's anchored sim resolved its exemplar; the full x64 shape-aware pass was not run).
Per-site method unions remain uncomputed; floors only.

## 4. What this changes

- Doc 65 §4's "memory-resident handles need shape analysis" → **shape analysis done for
  ARM64**: the class was struct-field slots off preserved base registers. 22 additional
  pairs proven, including the entire `nvapia64_impl` hard case (14/19).
- Doc 62/65's "helper-return class unobserved" stands (no pair needed it); the residual
  classes are now: x64 struct-field phk (same fix applies, not run), ARM64 entry-anchor
  failures (23), and genuinely tainted paths.
- Registry surface: 336 sites, ≥193 slot/token/shape-proven, 2 retracted pairings,
  ~141 unresolved with named obstructions.

## 5. Limits

- State-space caps (20k steps/site) truncate some BFS — unresolved includes cap-exhausted
  sites, not only structural ones.
- Base-register identity assumes callee-saved bases aren't reseated mid-function in the
  resolved set (versioning handles writes; aliasing via `mov` propagates identity).
- x64 shape-aware pass not run (doc 57's anchored sim covers its exemplar class partially).
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Verification-round notes (2026-12-27)
- §2's "was (doc 65 token)" column sums to 47 MATCH / 48 unresolved / 95 sites — matching neither
  doc 65's headline (47/0/46/93) nor doc 65's pre-correction table (47/50/97); doc 65's "others"
  cell was corrected to 8 in the verification round (→ 47/46/93 ✓), and this doc's four-binaries
  breakout (3+1+2+2 = 8) agrees with the correction. The 48-vs-46 and 95-vs-93 residuals were not
  re-walked; doc 65's corrected headline is the standing one.
- The "−1 net mismatch accounting" matches no baseline (from doc 65's ARM64 0→1 it is +1; from doc
  51 it is 0). The stated baseline was lost; the delta is withdrawn.
