# Handle-exact verification completed — 143 slot-proven, 1 mismatch, x86 pairs are cross-function

Date: 2026-12-13. Completes doc 49's checker: same 336 proximity-paired sites (agent 2's
`agent2-reg.txt`), now with per-architecture slot extraction and backward-window parsing
(longest contiguous parse ending exactly at each call — the method that fixed the x86-32
census in doc 41). Closes doc 49 §4's "243 x86/x64 sites not covered" limit.

## 1. Results (336 sites, 45 binaries)

| arch | MATCH (slot-proven) | MISMATCH | unresolved | total |
|---|---|---|---|---|
| ARM64 | 44 | 0 | 49 | 93 |
| x64 | 99 | 1 | 114 | 214 |
| x86 | 0 | 0 | 29 | 29 |
| **total** | **143 (43%)** | **1** | **192** | **336** |

- **143 pairs are now handle-proven** (open's `phkResult` slot == query's `hKey` slot):
  44 ARM64 (doc 49's set, unchanged) + 99 new x64.
- **1 MISMATCH**: `nvsvc64.dll` `DriverDate` (~`System\CurrentControlSet`): open phk slot
  `0x40` vs query hKey slot `0x38` — either a false proximity pairing (likely, given the
  `~`-prefixed subkey is itself a lenient recovery) or a slot-reuse pattern. Retracted as
  stated; counted honestly against the proximity method.
- Doc 49's `EnableCE` mismatch (slots 824 vs 56) no longer reproduces under the wider
  backscan — it lands in *unresolved* (the 40-insn linear tracker had followed a stale
  register). Its pair remains **unproven**, not proven-false; doc 49's retraction wording
  ("retracted pending slot-56 identification") stands.

## 2. Why x86 resolved 0/29 (a finding, not a checker bug)

Spot-walked `nvcuda32` `TdrLevel` (`from=0x10265c54` → query `0x10265cab`): the open is in one
function (`sub esp,0xc; push esi/edi; lea eax,[esp+0xc]; push eax; push 0x20019; push 0;
push 0x1293c010; push 0x80000002` — textbook `RegOpenKeyExA(HKLM, …, &hKey@[esp+0xc])`), but
the query sits in the **next function** after a `ret` (`0x10265c95`), taking its handle from
its own stack frame (`push [esp+0x20]` as arg1). Agent 2's proximity pairing linked them
across the boundary; within-function slot proof is therefore impossible by construction for
these. The x86 pairs are **helper-mediated**: open in a small wrapper, query in the caller —
the same shape doc 46 §2.1 finding 8 noted ("wrapper-only" binaries). Recorded as the reason,
not as unresolved-but-probably-fine.

## 3. The 192 unresolved, honestly bucketed

- **ARM64 (49)**: slot set >160 insns back or via register copy chains the tracker drops at
  calls (`regs.clear()` on `bl` — a slot address computed before an intervening call is
  forgotten). CFG-aware tracking would resolve more; linear-window tracking cannot.
- **x64 (114)**: wrapper-mediated patterns dominate (open in helper, handle returned in
  `rax` and stored by caller — the nvdisps shape resolved fine at 99 sites; the failures are
  the multi-call chains where `phkResult` setup is >30 insns back or through a callee).
- **x86 (29)**: cross-function by construction (§2).

None of the unresolved set contains a *detected* mismatch beyond the 1 reported. The
proximity method's measured error rate on resolvable sites is now **1/144**.

## 4. What this changes

- Doc 46 §2.1's NGX channel and `TdrLevel`: slot-proven sites now exist on ARM64 **and** x64
  (99 new). The channel annotations stand, upgraded from proximity-Medium to slot-proven for
  the 143.
- Doc 49's verdict table is superseded by §1 above (its ARM64 numbers are unchanged; its
  "243 not covered" limit is closed).
- The registry surface's remaining uncertainty is concentrated exactly where the binaries use
  wrappers (x86 pairs, multi-call x64 chains) — a structural property of the code, now
  measured rather than assumed.

## 5. Limits

- Linear-window (not CFG) dataflow: retaken slots after `RegCloseKey`+reopen in the same
  window would pass as MATCH; none observed in the proven set.
- x86 cross-function pairs would need interprocedural tracking (open's returned handle →
  caller's slot) — possible but a different tool; counted here as unresolved, correctly.
- EC-hybrid binaries' registry sites were in agent 2's set via stub-map; this checker ran
  the pure streams (x64EC files classify as 0x8664 and their ARM64-stream sites resolve
  under the ARM64 path where present in the paired list).
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## CORRECTION (2026-12-13, doc 51) — §2's x86 conclusion was wrong

§2 claimed the `nvcuda32` `TdrLevel` open/query pair spans a function boundary. Full
disassembly (doc 51 §1) shows one function: the `ret` is on the error path only, success
`je`s forward into the query block. Esp-normalized: phk at entry−8 == hKey at entry−8.
"Cross-function by construction" is retracted for this pair; §3's x86 bucket shrinks to
"4 proven / 3 false pairings / 22 deeper". Final totals in doc 51 §3.

## Verification-round note (2026-12-27)
- §2's "the same shape doc 46 §2.1 finding 8 noted ('wrapper-only' binaries)": doc 46 §2.1 has no
  numbered findings and "wrapper-only" appears nowhere else in the repo — the citation was dangling.
  The shape observation stands on its own evidence.
