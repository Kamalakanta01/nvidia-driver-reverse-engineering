# ebp-aware x86 tracking — 13/13 resolved MATCH; doc 59's wrapper claim corrected

Date: 2026-12-13. Implements the ebp-frame tracking doc 59 §2 named as the missing method
for x86. Headline: **every resolvable x86 site matches** — and doc 59's "wrapper-return"
classification for its exemplar was wrong (see §1).

## 1. Correction to doc 59 §2 (nvsmartmax)

Doc 59 classified `nvsmartmax`'s `InstalledDisplayServers` pair as "wrapper-return" because
the open site `0x1001f0c5` is preceded by `call 0x1002016f`. That callee is a **stack-check
stub** (`bnd jne/bnd ret` prologue at `0x1002016f` — MPX bounds-check, not a handle wrapper).
The actual sequence in one function:

```asm
0x1001f0b3: lea ecx, [ebp - 0x24]     ; &hKey → phkResult (arg5, pushed first)
0x1001f0b6: push ecx / push 1 / push 0 / push subkey / push HKLM
0x1001f0c5: call RegOpenKeyExA
0x1001f0cd: call chkstk-stub          ; (bounds check, unrelated)
0x1001f0eb: mov edx, [ebp - 0x24]     ; same ebp slot
0x1001f0ee: push edx                  ; arg1 hKey
0x1001f0ef: call RegQueryValueExW
```

phk slot `[ebp-0x24]` == hKey slot `[ebp-0x24]`. Intra-function, ebp-frame throughout.
Doc 59 §2's wrapper row is retracted for this exemplar (the class may still exist elsewhere).

## 2. ebp-aware tracker — method and a bug that manufactured mismatches

Tracker: backparse windows ending exactly at each call (doc 41 method); slots keyed by
ebp-relative offset (`lea reg,[ebp±imm]` → slotaddr, `mov reg,[ebp±imm]` → slot); phk =
first slotaddr push in the open's push run; hKey = last push's resolved slot. Callee-saved
regs survive calls; caller-saved cleared.

Two bugs found and fixed en route, both recorded because they change verdicts:
1. `pushes.append(ops[5:])` — `op_str` excludes the mnemonic, so operands were truncated
   to empty strings (0 resolutions).
2. `if is_open:` with string arguments `'open'`/`'query'` — both truthy, so queries took
   the open branch (0 MATCH, phantom mismatches for adjacent locals).

## 3. Results (x86, 29 sites)

**13 MATCH / 0 MISMATCH / 16 unresolved.** All 13 resolvable sites match — including the
`nvcuda32`/`nvopencl32` `TdrLevel` triplets' siblings and both nvsmartmax pairs. The 16
unresolved span the x86 UMD set (verification round: the original per-binary attribution line here was a garbled editing artifact, removed; doc 62 §1 carries the corroborated per-binary state) —
their opens set phk through deeper call
chains (helper calls between lea and push that clear the tracked register, or phk passed
via an out-param pointer argument rather than a stack slot).

Doc 51's BFS x86 mismatches (3) do **not** reproduce under ebp-aware tracking (0 mismatches):
those BFS verdicts were esp-normalization artifacts on ebp-frame code. Superseded.

## 4. Combined final totals (336 sites)

| arch | MATCH | MISMATCH | unresolved | method that resolved |
|---|---|---|---|---|
| ARM64 | 44 | 1 | 48 | stack-slot tracking (docs 49–51) |
| x64 | ≥99 | 1 | ≤114 | offset tracker floor; entry-anchored BFS adds r11 class (doc 57) |
| x86 | 13 | 0 | 16 | ebp-aware (this doc) |
| **total** | **≥156 (46%)** | **2–5** | **~178** | |

Mismatch accounting across methods: ARM64 `EnableCE` (1, unstable across trackers — pairing
false under all), x64 `DriverDate` (1). Doc 51's 3 x86 BFS mismatches are withdrawn as
tracker artifacts (§3). Net: **2 standing mismatches**, both previously retracted.

## 5. What this changes

- Doc 59 §2's class census: "wrapper-return" exemplar retracted; ebp-frame was the real
  class and is now handled. Remaining x86 unresolved (16) are deeper chains (helper-set
  phk), genuinely interprocedural.
- Doc 51's x86 row (4/3/22) superseded by 13/0/16.
- The registry surface's proven core grows to ≥156 sites; every method-applicable site now
  resolves consistently (0 mismatches in the ebp run).

## 6. Limits

- ebp tracking assumes a stable ebp frame; `mov ebp,esp` rebasing mid-function would need
  offset rebasing (not observed in resolved set).
- Helper-set phk (16 sites) still needs true interprocedural analysis.
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## ADDENDUM (2026-12-13, doc 62) — §3's remaining 16 shrinks to 11

The residual x86 unresolved were partly a capstone decimal-immediate regex bug
(`[ebp - 4]` not `[ebp - 0x4]`): slots with small offsets never matched. Fixed:
18 MATCH / 0 MISMATCH / 11 unresolved. The walked exemplars (nvd3dum GOOP, nvsmartmaxapp
EnableRID72201) are intra-function ebp-frame matches. Doc 59's wrapper-return class has no
confirmed instance remaining.

## Verification-round notes (2026-12-27)
- §3's per-binary attribution line was a garbled editing artifact ("— wait,") and was removed; the
  13/0/16 headline stands. Doc 62 §1's remaining-11 set {nvcuda32 3, nvopencl32 3, nvd3dum 3,
  opencl32 2} is the corroborated later state.
- Doc 57's retracted D3DX pairing was pending cross-method resolution through docs 59–68 and is
  absent from their "5/2 mismatches" tallies; it is resolved in doc 69 §1 (token says MATCH →
  proven).
