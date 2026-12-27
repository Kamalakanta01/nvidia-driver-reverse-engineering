# Handle-exact registry verification — and `nvd3dumax`'s encoder open confirmed identical

Date: 2026-12-13. Two closures: (1) doc 48 §5's *"twin binaries presumed same mechanism
(Medium)"* — now proven for `nvd3dumax.dll`; (2) doc 46 §2.1's 93 proximity-inferred
(subkey, value) pairs upgraded to **handle-exact** verification where the slot discipline
allows.

## 1. `nvd3dumax.dll` encoder open — identical to `nvwgf2umax` (byte-level)

Query site `0x181a6aeb8`: `adrp x8,#0x181c6c000; add x1,x8,#0x828` → `0x181c6c828`
(`L"NvEncDisableTDR"`), `ldr x8,[x8,#0x18]` → slot `0x181ca2018` (`RegQueryValueExW`),
`ldr x0,[sp,#0x38]`, `blr x8`. The open in the same function (start `0x181a6a3dc`):

```asm
0x181a6a408: str xzr, [sp, #0x38]          ; phkResult slot zeroed
0x181a6a46c: adrp x8, #0x181ca2000
0x181a6a470: ldr  x8, [x8, #0xb0]          ; RegOpenKeyExW slot 0x181ca20b0
0x181a6a474: add  x4, sp, #0x38            ; &phkResult — same slot
0x181a6a478: mov  w3, #0x19
0x181a6a47c: movk w3, #2, lsl #16          ; samDesired = 0x20019
0x181a6a480: mov  w2, #0
0x181a6a484: add  x1, x22, #0x1e8          ; subkey buffer (obj+0x131e8, as in nvwgf2umax)
0x181a6a488: ldr  x0, #0x181a6c208         ; literal = 0xffffffff80000002 (HKLM)
0x181a6a48c: blr  x8
```

Identical guards too (`x20+0xe980`, `w27=0x2500`, `[x20+0x160]` compare). Every subsequent query
(`0x181a6a4e0, 0x181a6a684, 0x181a6a824, 0x181a6a9c4, 0x181a6ab64, 0x181a6ad04, 0x181a6aea4`)
does `ldr x0,[sp,#0x38]`. **Doc 48 §5's Medium is now High**: the encoder values in both UMDs
(and by agent-2's identical sets, both EC twins) come from one `HKLM\<adapter path>` open.

## 2. Handle-exact dataflow over the inferred pairs

Agent 2's pairs were proximity-based (open near query). Handle-exact test, implemented as a
checker over agent 2's site list (`agent2-reg.txt`): for each inferred site, in the containing
function, recover (a) the open's `phkResult` stack slot (`add x4, sp, #imm` before the
`RegOpenKeyEx*` call) and (b) the query's `hKey` slot (`ldr x0, [sp, #imm]` before the
`RegQueryValueEx*` call). Pair is **MATCH** iff slots are equal. ARM64 binaries only
(register-tracked disassembly); 40-instruction backscan windows.

Parsed: **336 sites** carrying subkey annotations across 45 binaries (doc 46's "93" was distinct
(subkey, value) pairs; sites are the verification unit).

| verdict | ARM64 sites | meaning |
|---|---|---|
| **MATCH** | **44** | phkResult slot == hKey slot, slot-proven |
| **MISMATCH** | **1** | proximity pairing was wrong (below) |
| unresolved-slot | 48 | slot set >40 insns back or via register copy |
| not-ARM64 | 243 | x86/x64 sites — checker is ARM64-only (limit) |

MATCH examples (slot-proven): `_arm64_nvngx` `OverrideFeatureDeny{,_CMSID}` →
`SOFTWARE\NVIDIA Corporation\Global\NGXCore` (slot 8); `dbInstaller.exe` `ForcePackages` →
`…\Global\NVUpdatus` (slot 32); `nvcudaa64` **`TdrLevel`** →
`SYSTEM\CurrentControlSet\Control\GraphicsDrivers` (slot 32 — upgrades doc 46 F1's
Medium-High to slot-proven for this binary); `nvcuvida64` `ToolSetting` → `…\Global\Video`
(slot 32); `nvd3dumax` `MHz` → `HARDWARE\DESCRIPTION\System\CentralProcessor\0` (slot 8).

**The one MISMATCH is instructive**: `nvd3dumax` `EnableCE` paired by proximity with subkey
`Software\Microsoft\Windows\CurrentVersion\Uninstall\NVIDIAStereo`, but handle slots differ
(open phk slot 824 vs query hKey slot 56, sites 5.6 KB apart) — agent 2's proximity heuristic
paired across a function boundary. The pair is **retracted** as stated: `EnableCE`'s true key
is whatever slot 56's open used, not proven here. This is exactly the failure mode handle-exact
exists to catch; 1 false pair in 45 resolved ARM64 sites (verification-round correction: §2's table gives 44 MATCH + 1 MISMATCH = 45 resolved; 93 is the total ARM64 site count, and §3 already says 1/45) bounds the proximity error rate.

## 3. What this changes

- Doc 48 §5 Medium → **High** for the `nvd3dumax` twin (§1).
- Doc 46 §2.1's inferred pairs: the NGX channel (`…\Global\NGXCore`) and `TdrLevel` gain
  slot-proven sites; one pair (`EnableCE`/Uninstall-NVIDIAStereo) is **retracted** pending
  slot-56 identification. The remaining pairs keep Medium confidence (proximity), with an
  empirically bounded error rate (1/45 resolved).
- Doc 46 §4's registry row stands; `TdrLevel`'s subkey annotation is now slot-proven in
  `nvcudaa64` (and pattern-identical in the other five binaries per agent 2).

## 4. Limits

- Checker covers ARM64 only (243 of 336 sites are x86/x64 — their pairs remain proximity-based;
  the checker logic transfers but was not run).
- 48 ARM64 sites unresolved: `phkResult`/`hKey` slot set beyond the 40-insn window or through a
  register copy (`mov x4, x19` style). No mismatch was found among resolved sites except the
  one retraction above, but unresolved ≠ verified.
- Linear (not CFG-aware) analysis: a slot reused after a `RegCloseKey` + re-open between open
  and query would pass the slot test while being a different key. No such pattern was observed
  in the MATCH set, but it is not excluded by construction.
- EC-twin registry sites were agent-2's; the stub-map mechanism is the same as doc 45's, but
  EC binaries were not in this checker's ARM64-pure set.
- Nothing was written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## ADDENDUM (2026-12-13, doc 50) — §4 limits closed

The x86/x64 checker is completed in doc 50: 143 slot-proven total (44 ARM64 + 99 x64), 1
mismatch (nvsvc64 DriverDate, retracted), 192 unresolved. x86 pairs are cross-function by
construction (open in wrapper, query in caller — walked example in doc 50 §2). §2's EnableCE
mismatch does not reproduce under the wider backscan and lands in unresolved; its retraction
wording stands. §4's "243 not covered" is closed.

## Verification-round note (2026-12-27)
- §1's chain "`adrp x8,#0x181c6c000; add x1,x8,#0x828` → 0x181c6c828 … `ldr x8,[x8,#0x18]` → slot
  0x181ca2018": as transcribed, x8+0x18 = 0x181c6c018, not 0x181ca2018 — the slot requires a second
  adrp (`#0x181ca2000`) that the transcription elided. The conclusion is unaffected; the chain was
  incomplete. §'s "doc 46 F1" citation: doc 46 has no F-numbered labels.
