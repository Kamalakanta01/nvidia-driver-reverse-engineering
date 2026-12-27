# The reader loop decoded, the lead's `+0x49B0` verified, and the census corrected 98 → ~389

Date: 2026-12-27. Closes doc 76 §6's open limits: the settings-table **consumer/reader is
isolated**, the builder's true extent corrected, the lead's dest-pointer offset
(`[[adapter]+0x49B0]`) **independently verified in our binary**, and doc 74's name census
corrected — the old scanner had a systematic blind spot, and the true kernel-registry
settings surface is **~389 distinct names, not 98**, with Orbmu2k corroborations rising
**3 → 37**. Cleanroom unchanged: the lead is the lead; every address and count below is ours.

## 1. Builder extent correction (doc 76 §2–§4)

The builder is **`0x1417f6b48..0x1417f8fac`** (epilogue `ldp x29,x30,[sp],#0x60` @
`0x1417f8fa8`, `ret` @ `0x1417f8fac`) — not the 0x1830-frame monster doc 76 described.
Six sibling functions sit between it and the code doc 76 §4 dissected
(prologues @ `0x1417f9050, 0x1417f91dc, 0x1417f9250, 0x1417f96f8, 0x1417f9910,
0x1417fa020`). **Doc 76 §4's helper1/helper2 tail (`0x1417fa8d4..0x1417fb2a8`) belongs to
sibling `0x1417fa020`, not the builder** — the overlapping stack slots were two different
frames. That sibling is a **capability-mask compiler**: gated (`tbz` on flag bits 0xf/0x13/…
of `[x20+0x4b0]`) merges of helper1-transformed descriptors into per-object 64-bit
accumulators at `[[obj+0x2340] + idx + 0x4b0]`, helper1 being a descriptor→mask mixer over
literal-pool mask tables (`0x140dd5958+`). The characterization stands; the attribution is
corrected (doc 76 carries an appended correction).

## 2. The reader loop — decoded (closes doc 76 §6)

**The reader is in the builder**: after constructing the entry table on its stack, the
builder iterates it and reads every name (disassembly @ `0x1417f874c..0x1417f877c`):

```asm
0x1417f874c: add  x23, sp, #0x60        ; entry-table base (first entry)
0x1417f8750: mov  w25, #0xfc            ; 252 iterations
0x1417f8754: ldr  x20, [x23, #8]        ; entry.dest
0x1417f8758: mov  w3, #2                ; read type/mode
0x1417f875c: ldr  x1, [x23], #0x18      ; entry.name; x23 += 0x18
0x1417f8760: ldr  x0, [x19, #0x2330]    ; registry-context sub-object
0x1417f8764: mov  x2, x20
0x1417f8768: bl   0x141ad9fa8           ; readValue(ctx, name, dest, 2)  [PAGE_K]
0x1417f876c: tbz  w0, #0x1f, 0x1417f8778 ; success -> skip
0x1417f8770: ldur w8, [x23, #-8]        ; failure -> entry.default (slot+0x10)
0x1417f8774: str  w8, [x20]             ;          *dest = default
0x1417f8778: sub  w25, w25, #1
0x1417f877c: cbnz w25, #0x1417f8754     ; loop
```

**Read-or-default, textbook.** The table is **252 entries** (252 × 0x18 = 0x1680, fits the
0x1830 frame) — vs the lead's 248 on x64 621.12: a version delta, same layout. The builder
references **261 distinct name VAs** internally (252 table entries + ~9 direct reads).

**The per-value readers (PAGE_K)** — the builder also calls three readers directly for
settings outside the table (6+4+2 sites): `0x141ad9fa8`, `0x141ad9f20`, `0x141ad98a0`
(typed/enumerating variant). `0x141ad9fa8`/`0x141ad9f20` share a shape: init context via
IAT `0x140eb89c0`, gate on `0x140e64a70`, then dispatch to one of two backends
(`0x141ad6680`/`0x141ad7110` and `0x141ad67d0`/`0x141ad71f8`) — a registry-mode vs
alternate-mode split. These sit on the same Zw* service cluster doc 76 §5 mapped
(`ZwQueryValueKey` ×31, opener fn `0x141ad6f00`, …). Example call site: `0x1417f8970`
reads **'ColorDepthPolicy'** (`adrp #0x141653000; add x1,x1,#0x640`) into the entry's dest
with type 2 — the direct reads name-verify the wiring.

## 3. The caller chain — the lead's `+0x49B0`, verbatim

Exactly two callers invoke the builder (`0x14168da44`, `0x141809740`, both PAGE_DD), and
both run the same sequence:

```asm
mov  x0, #0x6dc8            ; settings-object size
bl   <alloc>                ; 0x1417efc20 / 0x140e861f0
bl   0x140eb7050            ; memset(obj, 0, 0x6dc8)
mov  x1, <adapter>; bl 0x14000b2a8   ; placement-construct obj(adapter)
str  x0, [adapter, #0x49b0] ; <<< [[adapter]+0x49B0] = settings object
bl   0x1417f6b48            ; the builder (x0 = obj)
ldr  w8, [obj, #0x9d0]      ; readback immediately after
```

**`[adapter+0x49B0]` is the lead's documented dest-pointer offset, found verbatim in our
ARM64 621.47 binary** — the settings object (0x6dc8 B) whose `+0x980..0x9cc` block receives
the table's dests and whose `+0x9d0` is read back post-build. The builder's `x19` is that
object; `[x19+0x2330]` is its registry-context sub-object; `0x140e15d50` is the
obj→adapter back-pointer getter (used at `0x1417fa274+` to reload `[x0,#0x49b0]`).

**Model mapping vs the lead (x64 621.12):** builder ✓ (`0x1417f6b48`), 0x18-stride
`{name,dest,default}` ✓, dest via `[[adapter]+0x49B0]` ✓ verbatim, table 248 → **252**
(version delta). Difference: the lead's reader was a separate function chain
(`16A4D93 → 195C7C0`); here the **iteration lives in the builder** and per-value reads go
through the shared PAGE_K registry service. Same mechanism, different decomposition.

## 4. Census correction — doc 74's 98 was a floor; the truth is ~389

**Root cause of the undercount:** docs 74/76 tracked only `adrp xA,#page; add xA,xA,#off`
(**same-register**). The builder's table construction mostly uses
`adrp x8,#page; add x1,x8,#off` (**different registers**) — systematically missed. A
corrected tracker (different-register adds + `mov` propagation, string-verified) over all
code sections: **623 refs / 453 distinct VAs** (vs 134 refs / 116 distinct from the
same-register PAGE_DD rescan; 117 distinct from doc 74's all-code same-register scan).

After fragment filtering (25 dropped: short-hex, strict-suffix fragments, case-dupes;
`work-opencode/new-names-clean.json`): **291 clean distinct new names** beyond doc 74's 98
→ corrected census **≈389** (98 + 291; minor cross-set text duplicates possible).

**34 of the 291 are Orbmu2k-published VRR registry values** — corroborations rise
**3 → 37**: `vrrFrameSplitBehavior, vrrEntropyThreshold/Decrease/Decay/Max/
DelayPeriodMs, vrrSlideShowModeThresholdMs/PeriodMs, vrrSmartDetection, vrrHysteresisParam,
vrrDecayCoefficient, vrrMonAdj, vrrCursorMarginUs, vrrDeflickerMaxUs/MaxPulsar/MarginUs,
enableVrrFrameSmoothing, enableVrrCursorRelease, minVrrCursorFPS, vrrNBTestMode,
dumpVrrInfoIntervalMs, enableVrrLowFreqFrameTimeEstimation, enableVrrDisplayValidation,
forceVrrTearingMode, enableAdaptiveSync, VRRAlwaysOn, VrrNBFMinOverride, vrrMaxRRx1k,
vrrVblankExtension, GsyncTimingOptimizationPolicy, bIgnoreBlankingReqForDRR,
anomalousFrametimeDetectionCooldown, minimumFramePeriod100Ns_FRL21,
EnableEdpMinRefreshOverride`. Doc 74's "95 new beyond the lead" becomes **~380 new beyond
the lead's VRR-focused publication** — and doc 74's "3 exact corroborations" understated
the overlap by an order of magnitude.

**New families** (counts from the clean 291): `EnableGR*` ×36, `EnableRID*` ×18,
`EnableDDC*` ×10, `EnableDDW*` ×3 (bug-fix toggles keyed by tracking numbers —
`EnableGR482 … EnableGR3640`, `EnableRID50422 …`, referenced densely at `0x14169ef04..
0x14169fa90`, the second builder's table); classic mode-list overrides `NV_Modes`,
`NV_HDTVModes`, `NV_HDTVModesFRR`, `NV_CustModes`, `NV_TargetData`, `NV_R&T`; MPO/plane
control `MpoControl`, `MpoUserControl`, `MaxExposedPlanesPerSource`, `Dmss*` ×5; RS2 flip
`enableRS2ImmediateFlipCompletionReporting` and siblings ×4; VR flip `VRDirectFlip*`,
`VRDirectJITFlip*` ×5; power `EnableDisplayPowerGating`, `DelayAfterPgExitMs`,
`EnablePgLogging`, `EnablePrOnBlackwell`, `PSCRK`, `PowerSavingTweaks`; dimming
`enableSmartDimmer`, `SDAggressiveness{Desktop,Dynamic,Dimmed}`, dither ×3; Mosaic ×5;
bug-ID names `KMD22181813124`, `KMD71270201608`, `KMD25078517310`, `KMD82620161457`,
`RM461011`; plus `MonitorCapabilityList`, `HdrOverride`, `RLCtrl`, `OverscanComp`,
`CustomDisplay`, `T71873WAR`-family, `ModePersistence`, `Nv_MultimonState`, `tmm*`,
`Lid*`/hotplug, and ~190 "other" one-offs (full list: `new-names-clean.json`).

**Second builder confirmed:** the `0x14169ee90`-region function (PAGE_DD) builds a
same-pattern entry array from `0x14164e`-page names (`LimitDPAudio`,
`EnableColorSpaceConfig`, `RotateFlag`, `AudioState`, `FeatureControl`, the
Enable*ID* families, `MpoControl`…) and calls PAGE_K registry functions (`0x141ad7350`,
`0x141ad82c0`, `0x141ada0b0`, `0x141ad9f20`). The settings-array pattern is instantiated
**per subsystem** — consistent with doc 74's distributed refs, and the reason a
single-table census undercounts.

## 5. Scoped extraction refinements (doc 76 §3)

Re-running the extractor scoped to the builder's true range (no sibling contamination):
**`HdmiColorDepthPriority` default = 6** (hand-verified match: `mov w8,#6; str w8,[sp,#0xb8]`;
the unscoped run's 1272 was stale), **`DisplayPortCfgPolicy` default = 6636321 = 0x654321**
(the magic default, now correctly resolved to slot `0x168+0x10`), `hdmiEdidOverride`
default = 0 (hand-verified `str wzr,[sp,#0x70]`; the extractor's regex can't see `wzr`
stores). The remaining ~234 table entries' **names are fully censused** (261 distinct VAs
in-builder); their per-entry {dest,default} extraction remains open — linear dataflow, no
payoff (census + loop + layout + caller chain are closed). Machine-readable:
`builder-entries-scoped.json`.

## 6. Limits (honest)

- ~234 of 252 table entries have name + layout verified but not per-entry {dest,default}
  extraction (linear-dataflow limit; CFG-aware re-walk is bounded future work, no payoff).
- The 291 new names are reference-verified settings-style strings in builder/array contexts;
  a few (`Enabled`, `Config`, `RotateFlag`) are generic enough that registry-vs-internal
  use wasn't individually traced. The Enable*ID* families' dense construction context
  (second builder's table) makes registry reading the strong inference, not a per-name proof.
- Cross-set text duplicates between doc 74's 98 and the 291 were not diffed (VA-level
  dedup only); ~389 is ±a handful.
- The two-backend split inside `0x141ad9fa8`/`0x141ad9f20` (registry vs alternate mode) is
  characterized by structure, not by executing both paths.
- Version scope: ARM64 621.47; the lead's 248-entry x64 table and any per-version deltas
  beyond the count are not claimed.

Doc 06 §6: 34 ✅ / 0 ⚠️ (matrix row for the settings surface updated to the corrected census).