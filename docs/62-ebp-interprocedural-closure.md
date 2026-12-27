# ebp-frame closure — x86 unresolved cut to 11; a decimal-immediate bug class found across trackers

Date: 2026-12-13. Completes the x86 registry verification started in doc 51 (esp-BFS) and
doc 60 (ebp-aware): the remaining blocker was a **capstone immediate-format bug** shared by
the trackers — small displacements print decimal (`[ebp - 4]`, not `[ebp - 0x4]`), and every
regex requiring `0x` silently missed them.

## 1. The bug and its blast radius

`ebp_slots` (doc 60) pattern `\[ebp ([+-]) (0x[0-9a-f]+)\]` never matches `[ebp - 4]`.
Sites whose phk/hKey slots are small offsets (−4, −8, +8…) resolved to `None` regardless of
window size — masquerading as "wrapper/interprocedural" cases in docs 59–60. Fix:
`((?:0x[0-9a-f]+|\d+))` + `int(…, 0)`. Walked exemplars after fix (both previously
"unresolved", both intra-function ebp-frame MATCH by hand):

- `nvd3dum` `GOOP`: phk `lea eax,[ebp-4]` @`0x101dbb37`, query `push [ebp-4]` @`0x101dbb73` ✓
- `nvsmartmaxapp` `EnableRID72201`: phk `[ebp-4]`, query `push [ebp-4]` ✓ (2/2 now match)

**x86 totals: 18 MATCH / 0 MISMATCH / 11 unresolved** (was 13/0/16). Remaining 11:
`nvcuda32` 3 + `nvopencl32` 3 (esp-frame — resolved by doc 51's BFS for the TdrLevel triplets;
ebp tracker correctly abstains), `nvd3dum` 3, `opencl32` 2 (long-range tainted).

Same fix applied to the x64 offset tracker: **no change** (99 MATCH stands — verification-round correction: 143 was doc 50's stale all-arch total; doc 51's x64 offset tracker is 99/1/114) — x64's
unresolved are the r11-frame/entry-anchor classes of doc 57, not decimal-immediates.
ARM64 patterns already accepted `\d+` — unaffected. The bug class was x86-only in practice.

## 2. Combined final accounting (336 sites)

| arch | MATCH | MISMATCH | unresolved | resolving method |
|---|---|---|---|---|
| ARM64 | 44 | 1 | 48 | stack-slot tracking (docs 49–51) |
| x64 | ≥99 | 1 | ≤114 | offset tracker floor + entry-anchored BFS r11 class (doc 57) |
| x86 | 18 | 0 | 11 | ebp-aware (docs 60/62) + esp-BFS overlap |
| **total** | **≥161 (48%)** | **2** | **~173** | |

Standing mismatches: exactly 2 (`EnableCE` ARM64 — rejected by every tracker variant;
`DriverDate` x64). Doc 51's 3 x86 BFS mismatches remain withdrawn (esp artifacts, doc 60).
The x86 ebp run found **zero** mismatches in 18 resolutions.

## 3. What this changes

- Doc 59 §2's "wrapper-return" class: the exemplar was a stub (doc 60); the class itself is
  now **unproven to exist** in the remaining set — every walked "wrapper" case resolved to
  intra-function frame tracking (esp, ebp, or r11). True interprocedural (handle through
  `rax` across a non-inlined call) remains *possible* in the 173 but has no confirmed instance.
- Doc 60's remaining-16 framing → 11, with the decimal bug as the cause of 5.
- General lesson recorded: capstone immediate formatting (`4` vs `0x4`) silently breaks
  slot regexes; both x86 trackers shipped with it.

## 4. Limits

- Per-site union across methods (esp-BFS ∪ ebp ∪ anchored-sim) not computed; ≥161 is a floor
  by disjoint per-arch minima, x64 union uncomputed (doc 57 §4).
- 173 unresolved need entry-anchored interprocedural analysis (helper-set phk, handle-through-
  return-value) — the remaining method class, still not run.
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.
