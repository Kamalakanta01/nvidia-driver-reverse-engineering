# Interprocedural handle tracking — 147 slot-proven; x86 "wrapper" pairs are single functions

Date: 2026-12-13. Final pass on doc 46 §2.1's registry pairs: path-sensitive (BFS) esp-delta
simulation for x86, callee-saved-preserving register tracking for ARM64/x64. Closes doc 50 §3's
"interprocedural tracking needed" limit as far as linear/BFS methods reach.

## 1. Correction to doc 50 §2 first: the x86 pairs are single functions

Doc 50 said `nvcuda32`'s `TdrLevel` open (`0x10265c54`) and query (`0x10265cab`) are in
*different functions* separated by a `ret`. **Wrong.** Full disassembly shows one function
(`0x10265c30`): the `ret` at `0x10265c94` is on the **error path only**; success falls through
(`je 0x10265c95` at `0x10265c5e`) directly into the query block. The handle flows:

- Open: `sub esp,0xc; push esi; push edi` (esp = entry−0x14); `lea eax,[esp+0xc]` →
  `&hKey` at **entry−8**; pushes eax/0x20019/0/subkey/HKLM; `call RegOpenKeyExA` (stdcall,
  callee cleans 0x14 → esp back to entry−0x14).
- Query (`0x10265c95`): pushes `&size`, `[esp+0x1c]`, `0`, `0`, `L"TdrLevel"`, then
  `push [esp+0x20]` as arg1 — evaluated at esp = entry−0x28 → **entry−8**. Same slot. MATCH.

Doc 50's "cross-function by construction" conclusion for x86 is retracted for this pair;
the general claim is downgraded to: *some* x86 pairs are single-function with mid-function
error-path returns (linear trackers misread them), BFS esp-simulation resolves those.

## 2. Method additions

- **x86**: BFS over `(pc, espΔ, phkAbs, tainted)` from the true entry (anchored on the `int3`
  padding run before the function — desynced parses lie about starts). Conditional branches
  fork states; `Reg*` stdcall cleanups are known constants (table in the checker); unknown
  calls taint their path (error paths that `ret` die naturally; success paths skip them via
  `je`).
- **hKey normalization**: `push [esp+imm]` evaluated at its own esp (after prior pushes),
  normalized to entry-relative — the off-by-one-push bug that initially produced false
  MISMATCHes on the manually-proven `TdrLevel` triplets.
- **ARM64/x64**: callee-saved registers (x19–x28 / rbx,rbp,rsi,rdi,r12–r15) preserved across
  calls in slot tracking (was: clear-all). **No change in totals** — the unresolved x64/ARM64
  sites are not register-copy cases.

## 3. Final totals (336 sites)

| arch | MATCH | MISMATCH | unresolved | was (doc 50) |
|---|---|---|---|---|
| ARM64 | 44 | 1 | 48 | 44 / 0 / 49 |
| x64 | 99 | 1 | 114 | 99 / 1 / 114 |
| x86 | 4 | 3 | 22 | 0 / 0 / 29 |
| **total** | **147 (44%)** | **5** | **184** | 143 / 1 / 192 |

The 5 mismatches, honestly: `nvd3dumax` `EnableCE` (slots `0x338` vs `0x38` — tracker-variant
unstable: `824/56` in doc 49, unresolved in doc 50, `0x338/0x38` now; every variant agrees it is
*not* the paired open, so the pairing is false under all readings), `nvsvc64` `DriverDate`
(`0x40` vs `0x38`), and 3 x86 (`nvcuda32`/`nvopencl32` `TdrLevel` sites other than the walked
triplet, `nvd3dum` `InstallLocation`). Several involve `~`-prefixed (lenient) subkey recoveries
from agent 2 — the mismatches concentrate exactly where recovery was weakest.

**184 unresolved** remain: x86 wrapper chains hitting unknown-cleanup calls (tainted paths),
ARM64/x64 slots set beyond window or through helpers. No *detected* false pair beyond the 5.

## 4. What this changes

- Doc 50 §2's x86 conclusion is **retracted** (§1): same-function, slot-proven for the walked
  triplet. Its 29 x86 sites move from "cross-function by construction" to "4 proven here, 3
  false pairings detected, 22 needing deeper interprocedural work".
- Doc 49's `EnableCE` retraction is **confirmed** (all three tracker variants reject the
  pairing, with different slot pairs each time — the signature of a wrong `from=`).
- Registry pairs overall: **147 slot-proven**, 5 retracted, 184 open. Proximity error rate on
  resolved sites: 5/152 ≈ 3%.

## 5. Limits

- BFS assumes the success path is the one reaching the query; a query reachable only via an
  unknown-cleanup call stays tainted→unresolved (correct, but incomplete).
- x86 stdcall cleanup table covers `Reg*` + a few CRT functions; other callees taint.
- x64/ARM64 unresolved sites need true interprocedural analysis (handle returned in
  `rax`/`x0` and stored by caller) — the next method class, not run here.
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.
