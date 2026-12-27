# Display-driver settings census — 98 kernel-registry value names in our ARM64 `nvlddmkm.sys`

Date: 2026-12-27. Applies Orbmu2k's documented methodology (doc 73 §1) to the audit's **own**
ARM64 621.47 `nvlddmkm.sys` (103,534,312 B), enumerating the kernel-registry settings surface
that our user-mode census (docs 44–72) never covered. Cleanroom: Orbmu2k's work is the *lead*;
every name below was found in **our** binary; no third-party address or spec is adopted.

## 1. The key structural finding (why earlier scans found nothing)

`nvlddmkm.sys` is not single-text-section. It has **~30 sections**: `.text`, `_DDTEXT`
(Display-Driver text), `_KTEXT`, `fothk`, and a large family of paged sections (`PAGE_DD`,
`PAGE`, `PAGE_NVA`, `PAGE_K`, `PAGEcRM`, `PAGErGEN`, …). The display-driver settings code is
**spread across the paged display sections**, not concentrated in `.text` or `_DDTEXT`.

Evidence: scanning `.text` (3.6 M insns) for `adrp+add` xrefs to the known settings strings →
**0 hits**; scanning `_DDTEXT` alone → **2 unrelated strings**; scanning **all code sections** →
**117 distinct `_DDRDATA` string references**. The settings strings live in `_DDRDATA`
(VA `0x14164e000..0x141656c3a`, UTF-16); the RM value names live in `.rdata`. There are **no
static name pointers** in any data section — the table is built at runtime (matching Orbmu2k's
"builds a table in function …"), and individual names are reached by `adrp+add` from paged code.

## 2. Method

For every non-data section: linear ARM64 disassembly (capstone, `skipdata`), track `adrp reg,#page`
then resolve the following `add reg,reg,#off` (non-adjacent allowed) to an absolute VA; keep those
landing in `_DDRDATA`; decode the UTF-16 string at each. Fragments (mid-string suffixes, format
specifiers, hex blobs) filtered; a name that is a strict suffix of a longer captured name is
dropped unless independently known.

## 3. Census result

**98 distinct setting-style names**, of which **3 exactly corroborate Orbmu2k's published
registry values** (`vblCooldownTimeMs`, `disableOSVRR`, `enableVrrFlipMetering`) and **95 are new**
(not in Orbmu2k's VRR-focused writeup). Grouped by domain:

| domain | names |
|---|---|
| **Power gating / DRR** | `powerGatingVBlankThresholdMs`, `powerGatingCursorThresholdMs`, `powerGatingBrightnessThresholdMs`, `enableKeepPanelPowerDrrModeset`, `disableBlackwellSwDpIdlePattern`, `vDispLpwrPolicy`, `lowPowerHdr`, `lowPowerHdrAllowDwm` |
| **HDR / color** | `autoEnableHDR10PlusMode`, `enableHdrBrightnessControl`, `enableHdrDpcdCheck`, `useEdidChromaticityForDefaultHdrMetadata`, `useBlankingOnInternalHdrPanel`, `send2secSDRInfoFrameOnInternalHdrPanel`, `HdmiColorDepthPolicy`, `HdmiColorDepthPriority`, `DisplayPort10bpcPolicy`, `HdmiPixelClockOverrideKHz`, `colorVolumeMapping`, `allowColorVolumeMappingOnExternalHdrDisplay`, `allowColorVolumeMappingOnDwmPlane`, `EnableColorSpaceProfileMgmt`, `quadroEnable10bitDesktopColorDepth`, `QuadroDefaultWireColorDepthOverride`, `QuadroDefaultDesktopColorDepthOverride`, `enforceReferenceColorAccuracyMode`, `defaultUncalibratedBrightness3`, `BrightnessCalibrationDataFromEdid`, `cabcSupport`, `enableSynchronizedOlutChange`, `WarZeroGammaRamp`, `oprMappingPolicy` |
| **MPO / DWM** | `VideoRestrictMPO`, `MpoMaxShrinkFactorX1024`, `disableDWMCheckMpoCache`, `AllowOsDedicatedDisplayOnLastDwmDisplay`, `postCompScalerCapOverrides` |
| **PSR / self-refresh** | `overridePsrForGlitchlessBoot`, `overrideSrMode`, `overrideSrModeForGlitchless`, `flipWaitCountForGlitchlessExit`, `EnableVesaPsrForDDS`, `disablePsrForMdm`, `RestoreAssrAfterLrst`, `DelayToRestoreAssrAfterLrstMs`, `selfRefreshPolicyOverride`, `selfRefreshEnableSuWithDrr` |
| **VR / Mosaic / tiled** | `enableLateFlipsOnVr`, `enableOpForVr`, `enableHeadReassignmentForVrDisplay`, `disallowVRDesktop`, `enableVirtualRefreshOnMosaic`, `allowUsb4MonitorInMosaic`, `enableMosaicLifetimeChanges`, `ForceMuxOnDgpu`, `forceTwoHeadOneOrForPclk`, `enableTwoHeadOneOrForAllTimingInEdp`, `AllowTiledDisplayOverride`, `forceEnableSingleTileTiming`, `usePrimaryTileEdidForTiledDisplay`, `bUseTiledDisplayTokenOverwriteEdp`, `displayLessMaxWidth`, `displayLessMaxHeight` |
| **Virtual refresh / FRL** | `preferredVirtualRefreshMechanism`, `rgMethodVirtualRefreshUseFrontPorch`, `ddFrlOverrides` | (verification round: `enableVirtualRefreshOnMosaic` deduped — it sits in the VR/Mosaic row)
| **Panel / EDID / timing** | `modeEnumCtrl`, `novatekNT71873WAR`, `LimitDPAudio`, `useCachedPerfStateForImpMaxDuration` (verification round: `allowColorVolumeMappingOnDwmPlane` deduped — it sits in the HDR/color row), `useBR3InterfaceForMdm`, `enableMdmRunTimeSupport`, `enableAdaptiveBrightnessForMdm`, `enableCheckEachDpTimingAudioCaps`, `enableInternalMonitorLiveConnectCheck`, `DdsCertHoldSr`, `AllowForceDispOnDDS`, `DDSendDpSdpPacketWithDscMethod`, `DDSendHdrUsingSharedIf`, `AvoidFlushMode` |
| **Stereo / 3D / misc** | `DOGL_StereoWindowedSupportEnabled`, `IBMBladeClone`, `setMedicalImagingMode`, `DDInternal_ErratumE3UnComplied`, `vbRemapAllowList`, `vbRemapMinSpoolTimeNs`, `ddInfoframeRefactoringPolicy`, `DxLabSuppressErrorBreak`, `DebugConfig` |

(Plus the VRR subset Orbmu2k published — `disableOSVRR`, `enableVrrFlipMetering`,
`vblCooldownTimeMs` confirmed here — and the `.rdata`-resident RM keys `RmVrrMaxFrameDeltaOverride`,
`RmCLFCDisable`, `RMOnDemandVBlank`, etc., verified present in doc 73.)

## 4. What this establishes

- **Coverage extension**: the display miniport's kernel-registry settings surface is **~98 named
  values**, roughly 2.5× Orbmu2k's VRR-focused publication. Our registry audit (docs 44–72) covered
  user-mode `Reg*` in the DLLs; this adds the kernel `Zw*` surface of `nvlddmkm.sys` at the
  name level, from our own binary.
- **Independent corroboration**: the 3 exact overlaps confirm Orbmu2k's methodology transfers to
  our binary/version; the 95 new names are ours, found independently.
- **Understanding** (the user's stated goal): the driver's tunable surface is far broader than the
  VRR/flicker values — it spans power gating, HDR/color, MPO, PSR, VR/Mosaic, and medical-imaging
  policy, all read from the per-adapter registry key at adapter start.

## 5. Limits (honest)

- **Not a Linux perf lever.** These are Windows display-driver settings; our cleanroom target is
  Linux/Ubuntu (doc 73 §3). This is audit-coverage work, not a tunable for the GTX 1650 Max-Q laptop.
- **The exact 248-entry table builder function and `ZwQueryValueKey` reader loop were not isolated
  to a single function.** References are distributed across paged display sections; the census is
  name-level (which values exist + where referenced), not the per-entry `{dest, default}` offset
  extraction Orbmu2k did for 621.12. Doing that would mean locating each referencing paged function
  and reconstructing the table — bounded future work, no perf payoff.
- A handful of fragment artifacts may remain in the 98 (suffix strings whose full form wasn't
  independently captured); the domain-grouped list above is the clean subset.
- Version scope: 621.47 ARM64. Orbmu2k's is 621.12 x64; names overlap heavily but per-version
  deltas are not claimed.
- Nothing written to any registry or system (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Verification-round notes (2026-12-27)
- Ref-count chain, stated once: doc 74's all-code-section scan found **117 distinct** `_DDRDATA`
  strings; a later PAGE_DD-only rescan counted **134 raw ref instances / 116 distinct names** (doc
  76 §1); after fragment filtering, **98 setting-style names**.
- §3's third corroboration (`vblCooldownTimeMs`): the name is present in our binary per
  `pagedd-refs.json` ✓, and the three-name Orbmu2k comparison set was built from the published-value
  list analyzed in the doc-73 session; doc 73 §1's recorded excerpt lists `disableOSVRR` +
  `enableVrrFlipMetering` but not `vblCooldownTimeMs` (it was in the session's full name set, not
  transcribed into doc 73). The corroboration stands on the session set; the transcription gap is
  flagged.

## Correction (verification follow-up, doc 77, 2026-12-27)

- **The 98-name census is a floor, not a total.** This doc's adrp+add tracker followed only
  same-register chains (`add xA,xA,#off`); the builder's table construction mostly uses the
  different-register form (`adrp x8,#page; add x1,x8,#off`), which was systematically missed.
  A corrected scan (different-register + `mov` propagation, string-verified) found **623 refs /
  453 distinct VAs**; after fragment filtering, **291 clean distinct new names** → census ≈ **389**.
- **Corroborations rise 3 → 37**: 34 of the 291 new names are Orbmu2k-published VRR registry
  values (full list: doc 77 §4). This doc's "95 new beyond the lead" becomes ~380 new.
- Root cause, method, and corrected lists: doc 77 §4; machine-readable:
  `work-opencode/new-names-clean.json`. Original text kept verbatim per the no-silent-edits rule.
