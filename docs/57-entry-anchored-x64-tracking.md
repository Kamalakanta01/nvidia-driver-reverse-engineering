# Entry-anchored x64 tracking — complementary method, r11-frame class resolved

Date: 2026-12-13. Implements doc 52 §4's missing piece for x64: **entry-anchored,
path-sensitive rsp-delta simulation** (BFS over `(pc, rspΔ, regs, r11abs, phk)` from the
true function entry, anchored on the `int3` padding run — the same anchoring that fixed x86
in doc 51). Run over all 214 x64 sites from agent 2's list.

## 1. Results (x64 only)

| method | MATCH | MISMATCH | unresolved |
|---|---|---|---|
| offset tracker (docs 49–51) | 99 | 1 | 114 |
| **entry-anchored BFS (this doc)** | **73** | **1** | **140** |

The two methods are **complementary, not nested**: the anchored sim resolves the r11-frame
class (doc 52 §1's pattern — `mov r11,rsp` frame switch, `[r11±imm]` slots) that the
offset tracker cannot see, and loses sites whose entries can't be anchored or whose paths
taint on unknown constructs. Per-site verdicts for the offset tracker were not persisted, so
the exact union was not computed; the proven floor remains doc 51's 147 (44 ARM64 + 99 x64 +
4 x86), with the r11 class now additionally proven by sim on its exemplar (`nvsvc64`
`InstallLocation`: sim MATCH, consistent with doc 52's hand proof).

Bugs found and fixed en route (recorded because they manufacture false verdicts):
`qword ptr` prefix breaking load regexes; phk capture overwritten by the *query's own*
arg5 store (frozen at the open call now); off-by-one-push normalization (doc 51).

## 2. The one mismatch

`nvgames.dll` `D3DX` (truncated value name — lenient recovery) under
`Software\Microsoft\Direct3D`: sim finds slot disagreement. Counted as a retracted pairing,
same class as doc 51's 5. Note this is one of the two names (with `D3DXVertexCacheSize`)
that exists in **both** channels (doc 46 §2.1 F5) — its registry pairing specifically is
what fails here, not its existence.

## 3. What remains

184 − (sim-unique resolutions) sites still unresolved across arches. The classes are now
measured, not speculative: (a) r11-frame — resolved where anchored; (b) entry-unanchorable
(no int3 run in window) — sim skips; (c) tainted-path (unknown calls between open and query
on the reaching path) — honest unresolved; (d) ARM64 >160-insn slot setups (doc 50 §3).
True interprocedural tracking (handle through `rax` across a non-inlined wrapper call) is
the remaining method class and was not run — wrapper bodies here are mostly inlined or
single-function (doc 51 §1), so the residual is dominated by (b)+(c).

## 4. Limits

- Anchoring requires an `int3` run within 0x800 B before the open; functions without
  padding-heavy entries are skipped (unresolved, not mismatched).
- BFS state cap (60k steps/site) — pathological functions may truncate to unresolved.
- Union with doc 51's tracker not computed per-site (verdicts not persisted there).
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Verification-round note (2026-12-27)
- §2's cross-ref "doc 46 §2.1 F5": doc 46 §2.1 has no F-numbered items — the overlap is the
  unnumbered bullet "Cross-channel overlap with the env census is exactly 2 names: D3DXOptMagicNumber,
  D3DXVertexCacheSize". The mismatched name's full identity is `D3DXOptMagicNumber` (truncated to
  "D3DX" in the tallies).
