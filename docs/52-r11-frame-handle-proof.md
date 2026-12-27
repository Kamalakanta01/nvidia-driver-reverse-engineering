# The r11-frame sites — manually proven; rsp-delta tracking needs entry anchoring

Date: 2026-12-13. Follow-up to doc 51 §5: the x64 unresolved bucket's dominant pattern is
identified and one site is proven by hand; the automated rsp-delta tracker was attempted and
its failure mode is recorded (it needs function-entry anchoring that windowed parses lack).

## 1. The pattern (`nvsvc64.dll`, `InstallLocation`, open `0x18009bd62` → query `0x18009bd93`)

This site sat in doc 50/51's unresolved x64 set. Manual walk:

```asm
0x18009bd2c: mov r11, rsp                  ; r11 := rsp  (frame base switch)
0x18009bd37: push rdi                      ; rsp -= 8
0x18009bd38: sub  rsp, 0x40                ; rsp = r11_at_assign − 0x48
0x18009bd3e: lea  rax, [r11 - 0x18]        ; rax = &(r11−0x18)  ← phkResult variable
0x18009bd45: mov  [r11 - 0x28], rax        ; [rsp+0x20] slot (arg5): r11−0x28 = rsp_now+0x20 ✓
0x18009bd49: lea  rdx, [rip + …]           ; subkey
0x18009bd50: mov  rcx, 0xffffffff80000002  ; HKLM
0x18009bd57: mov  r9d, 0x20219             ; samDesired
0x18009bd62: call RegOpenKeyExW
0x18009bd6c: mov  rcx, [rsp + 0x30]        ; hKey load: rsp_now+0x30 = r11−0x18 ✓ SAME SLOT
```

`r11_at_assign − 0x48 + 0x30 = r11_at_assign − 0x18` — the query's `hKey` is exactly the
open's `phkResult` variable. **MATCH, hand-proven.** The pattern: MSVC switches the frame base
to `r11` mid-function (`mov r11,rsp` after an epilogue-style `mov rsp,r11` of the previous
frame), then uses `[r11±imm]` addressing that rsp-relative trackers cannot see.

## 2. Why the automated rsp-delta tracker failed (recorded, not hidden)

A tracker simulating esp/rsp deltas over backparse windows was built and run over the x64
sites. It produced **0 MATCH** (213 unresolved, 1 mismatch) — worse than doc 51's offset-only
tracker (99 MATCH). Root cause: backparse windows start mid-function, so absolute esp values
are unanchored; slot comparisons across two windows are meaningless without a shared entry
anchor. Fixing requires entry-anchored simulation (find true function entry like doc 51's
x86 int3-anchor, then simulate rsp from there, path-sensitively). That is the next method
step; it was not completed in this pass and the totals below do **not** claim it.

The offset-only tracker (doc 50/51, 99 x64 MATCH) remains the best automated result; the
r11-frame class is proven to exist and proven matchable by hand (§1), but not yet by script.

## 3. Totals after this pass (unchanged from doc 51, plus manual proofs)

| | MATCH (slot-proven) | MISMATCH | unresolved |
|---|---|---|---|
| doc 51 final | 147 | 5 | 184 |
| + manual r11 proof (§1) | 148 | 5 | 183 |

The single manually-proven site is counted; the class size (how many of the 114 x64
unresolved are r11-frame) was not measured — the tracker patch for `lea r11,[rsp+imm]`
(doc 51 pass) changed no totals because this binary sets r11 via `mov r11,rsp`, not `lea`.

## 4. Limits

- One site hand-proven; class prevalence unmeasured (needs entry-anchored x64 simulation).
- ARM64 unresolved (48) untouched this pass: same entry-anchoring problem for `sp`-relative
  slots after `sub sp` adjustments mid-function.
- Agents A/B/C (miniport/NDIS, nvpcf, PROFAGGR fields) run in parallel; their docs follow.

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Verification-round note (2026-12-27)
- "the tracker patch for `lea r11,[rsp+imm]` (doc 51 pass) changed no totals": doc 51's only
  x64/ARM64 change was callee-saved preservation ("No change in totals"). The patch itself was never
  recorded in doc 51 — noted as undocumented; the effect statement (no totals change) is consistent.
