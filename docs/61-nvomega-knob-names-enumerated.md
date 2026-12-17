# All 527 NVOMEGA knob names enumerated — the blob is obfuscated text, decoded by the registry's own routine

Date: 2026-12-13. Closes doc 47 §3's "names are hash-bound" limit and doc 59 §1's rejected-hash
search. **The blob prefixes were never hashes.** Descriptor blob A holds *obfuscated name
strings*; blob B holds *obfuscated descriptions*, both encoded with the position-dependent
byte transform that the registry's own string builder (`0x2d6ced0`) applies. Inverting that
transform — read straight out of its disassembly — decodes all 527 names cleanly.

## 1. The transform (in `0x2d6ced0`, the string-copy routine)

Per byte `i` (0-based), output byte:

```
eax = -105*i + 17            (imul by 0xffffff97)
eax.low ^= src[i]            (xor al, [rsi-1])
eax += -41 - 73*i            (edi = 0xffffffd7 - 73i; full add)
dst[i] = al                  (low byte)
```

i.e. `out[i] = ((17-105i) XOR src[i]) + (-41-73i) mod 256`. The routine is a
`std::string` copy-with-transform used by the parser's pre-loop (`0x2d78142`:
`0x2d6ced0(r12, [entry+8], [entry+0x10])`) — it *decodes* descriptor name fields into the
runtime string objects that the binary search (`0x1ae1ac0`, doc 58 §2) then compares
plaintext. There is no hashing anywhere in the name path; doc 59's six rejected hash
families were solving the wrong problem.

Verification on knowns before bulk decode: slot 77 blob A → **`KnobsFile`** (9 bytes =
descriptor name_len ✓), blob B → `Path to a …`; entry 0 → `AddrArithFoldBudget` (19 ✓);
entry 76 → `Help` (4 ✓).

## 2. Census results

- **527 entries, 527 distinct names, 0 non-ASCII bytes** after decode.
- Type histogram (descriptor type byte): `1:245, 3:131, 6:77, 18:43, 8:11, 2:8, 7:7, 9:2, 14:2, 19:1`.
  Type 1 = boolean `Enable*`/`Disable*` switches (245); type 18 = `*Budget` knobs (43);
  type 8 = string knobs (11, incl. slot 77 `KnobsFile`); type 19 = the singleton `When`
  conditional (entry 78); type 3 = integer knobs (131).
- Categories (from `##…` tags in descriptions; 155 entries carry no clean tag in the
  printable prefix): Register Allocation 48, Scheduler 35, Uniform Registers 16+,
  Machine CodeMotion, Loop Unrolling, Anti-Dependency Hints, Address Folding,
  Load-Store Vectorization, Inlining, FMA Folding, Synchronization, Debugging…
- Descriptions decode identically (blob B, printable-prefix): e.g. entry 0
  *"Address arithmetic folding budget. ##Address Folding"*, entry 77 *"Path to a file
  containing additional knobs to parse…"*, entry 526 *"0: Disable PropagateMayExecuteDivergently
  for varying Warpsync."*

## 3. Safety read (unchanged, now with names)

Having the name list does **not** make setting them safe: these are compiler-internal
optimization switches with candidate-specific interactions, no per-knob safety evidence, and
the doc 39/40 warning stands — **do not set `NVOMEGA_KNOBS` values blind**. What this changes:
a maintainer can now *read* the valid-name set (this doc's appendix) and the knobs-file
mechanism is fully specified (doc 58). Any experimentation belongs on a throwaway install
with A/B compile timing — user-dependent (docs/06 open item ② class), not done here.

## 4. What this changes

- Doc 47 §3's "names are hash-bound; static enumeration impossible" → **retracted**: names
  are transform-obfuscated plaintext, statically enumerable (this doc, appendix).
- Doc 59 §1's rejected-hash search → explained (wrong model; transform, not hash).
- Doc 39 §6's "knobs-file path not found" was already closed (doc 46); doc 58 isolated the
  store; this doc completes the surface.

## 5. Limits

- Type-id → type-name mapping beyond type 8 (string) and 18 (budget, by name pattern) is
  inferred from name shapes, not proven per-id.
- Descriptions truncated at record boundaries (printable-prefix decode); full text needs
  record-length fields from blob B headers (not decoded).
- 595 gpucomp's descriptor table not decoded here (same transform presumed; addresses in
  doc 39 §7 differ). The 595 installed library's knob set may differ (doc 46 §2.4:
  `CAN_FINALIZE_DEBUG`/`COLUMNS`/`TERM` literal there).
- No knob was set or tested (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## Appendix — all 527 knob names (index, descriptor type, name)

| # | type | name |
|---|---|---|
| 0 | 18 | `AddrArithFoldBudget` |
| 1 | 1 | `EnableAddrArithFold` |
| 2 | 1 | `EnableHoistInAddressFolding` |
| 3 | 1 | `EnableUrAddrFold` |
| 4 | 6 | `AntiDepHighPressureFactor` |
| 5 | 3 | `AntiDepHighPressureRegTargetSlack` |
| 6 | 3 | `AntiDepHighPressureSegmentCoalescingDistance` |
| 7 | 18 | `AntiDepHintsBudget` |
| 8 | 3 | `AntiDepHintsWindowGPR` |
| 9 | 3 | `AntiDepHintsWindowGPRCuda` |
| 10 | 3 | `AntiDepHintsWindowNonGPR` |
| 11 | 3 | `AntiDepHintsWindowNonGPRCuda` |
| 12 | 3 | `AntiDepHintsWindowNonGPRCudaTight` |
| 13 | 3 | `AntiDepTightPressureBuffer` |
| 14 | 3 | `AntiDepURRegSlack` |
| 15 | 1 | `EnableAntiDepHints` |
| 16 | 1 | `EnableAntiDepPerBBHighURPres` |
| 17 | 1 | `EnableCBankSpecMMOPromote` |
| 18 | 1 | `EnableCBankSpecPerBlockOutSets` |
| 19 | 1 | `LaunchPreRegAlloc` |
| 20 | 1 | `EnableRelaxVector` |
| 21 | 18 | `VectorCompactBudget` |
| 22 | 18 | `ComplPredDepAnalaysisBudget` |
| 23 | 1 | `ComplPredDepAnalysis` |
| 24 | 1 | `Debug` |
| 25 | 8 | `DebugOnly` |
| 26 | 9 | `ExtraPrintAfter` |
| 27 | 1 | `ExtraPrintForceAnalysis` |
| 28 | 1 | `InternalOptimizationRemarks` |
| 29 | 9 | `ClArgs` |
| 30 | 1 | `PrintIRBeforeCodeGen` |
| 31 | 8 | `RemarksOutputFile` |
| 32 | 8 | `RemarksPasses` |
| 33 | 8 | `OptBisectForceRun` |
| 34 | 2 | `OptBisectLimit` |
| 35 | 1 | `OptBisectOutputToFile` |
| 36 | 8 | `OptBisectSkip` |
| 37 | 1 | `OptBisectVerbose` |
| 38 | 1 | `AbortOnRTShader` |
| 39 | 1 | `BlockMatchDivergence` |
| 40 | 1 | `BlockReduxDivergence` |
| 41 | 1 | `BlockVoteDivergence` |
| 42 | 1 | `IgnorePredCheckForBlockDivProp` |
| 43 | 1 | `DisableEarlyIfPred` |
| 44 | 3 | `EarlyIfPredBlockInstrLimit` |
| 45 | 3 | `EarlyIfPredBlockInstrLimitHeuristicExempt` |
| 46 | 1 | `EarlyIfPredIgnoreLiveins` |
| 47 | 1 | `EarlyIfPredMergeElectoneTriangle` |
| 48 | 1 | `EarlyIfPredNonVaryingBranches` |
| 49 | 1 | `EnableEarlyIfProfitabilityHeuristic` |
| 50 | 1 | `EnableNestedCondFlattening` |
| 51 | 1 | `EnableNonMergingBranchPred` |
| 52 | 1 | `EnableNonMergingBranchPredHeuristic` |
| 53 | 1 | `EnablePredPhiToSelectForCUDA` |
| 54 | 3 | `NestedCondFlatteningInstrLimit` |
| 55 | 6 | `SingleThreadInstrCountScaleFactor` |
| 56 | 6 | `SingleThreadInstrPredCostScaleFactor` |
| 57 | 6 | `SingleThreadWithTcgenInstrCountScaleFactor` |
| 58 | 6 | `SingleThreadWithTcgenInstrPredCostScaleFactor` |
| 59 | 1 | `EnableFastDependentLaunch` |
| 60 | 1 | `OptimizeAcqBulkPlacement` |
| 61 | 1 | `EnableWaitXBlock` |
| 62 | 1 | `EnableFmaFold` |
| 63 | 1 | `EnableMultiRefFmaFold` |
| 64 | 18 | `FmaFoldBudget` |
| 65 | 1 | `AllowJumpTableInSeparateCompilation` |
| 66 | 1 | `DisableOptimizerConstants` |
| 67 | 1 | `EnableBrxJumpTableLowering` |
| 68 | 1 | `EnableNVGPULocalizers` |
| 69 | 1 | `EnablePostLegalizerCombiner` |
| 70 | 1 | `EnablePreLegalizerCombiner` |
| 71 | 1 | `EnableEarlyAsmPeek` |
| 72 | 1 | `ValidateEarlyAsmPeek` |
| 73 | 1 | `DisableEarlyInlining` |
| 74 | 1 | `DisableInlining` |
| 75 | 1 | `DisableLateInlining` |
| 76 | 1 | `Help` |
| 77 | 8 | `KnobsFile` |
| 78 | 19 | `When` |
| 79 | 1 | `EnableGEPExpansion` |
| 80 | 1 | `EnableLRIntrinsicProcessing` |
| 81 | 1 | `EnableLinearReplacement` |
| 82 | 1 | `EnablePreLinearReplacementGEPExpansion` |
| 83 | 1 | `EnableStraightLineStrengthReduce` |
| 84 | 18 | `LinearReplacementBudget` |
| 85 | 1 | `EnableIntrinsicVectorizer` |
| 86 | 1 | `EnableLoadStoreVectorizer` |
| 87 | 18 | `LoadStoreVectorizationBudget` |
| 88 | 3 | `LoadStoreVectorizationMaxAnalysisRecursionDepth` |
| 89 | 3 | `LoadStoreVectorizationSizeThrottle` |
| 90 | 3 | `LocalizeGPR32Cost` |
| 91 | 1 | `EnableColdSpinLoopSinking` |
| 92 | 1 | `EnableSpinLoopPeel` |
| 93 | 6 | `SpinLoopPeelThreshold` |
| 94 | 1 | `EnablePipelining` |
| 95 | 18 | `PipeliningBudget` |
| 96 | 1 | `PipeliningDisableMultiOutput` |
| 97 | 3 | `PipeliningMaxSpecInstCount` |
| 98 | 1 | `EnableBarrierLoopUnroll` |
| 99 | 1 | `EnableEpilogueFullUnrollProfGate` |
| 100 | 1 | `EnablePartialUnroll` |
| 101 | 1 | `EnableRuntimeUnroll` |
| 102 | 3 | `EpilogueFullUnrollBudget` |
| 103 | 3 | `PeelingControl` |
| 104 | 3 | `UnrollAllowedExtraBase` |
| 105 | 3 | `UnrollAllowedExtraPerPercentSaving` |
| 106 | 18 | `UnrollBudget` |
| 107 | 3 | `UnrollConstantLoadWeight` |
| 108 | 3 | `UnrollControl` |
| 109 | 3 | `UnrollFoldableLmemAddrWeight` |
| 110 | 3 | `UnrollFullInstLimit` |
| 111 | 6 | `UnrollLargeFuncRatio` |
| 112 | 3 | `UnrollLargeFuncThreshold` |
| 113 | 3 | `UnrollNumBEInsn` |
| 114 | 3 | `UnrollNumInstSavedByTex` |
| 115 | 3 | `UnrollPartialInstLimit` |
| 116 | 3 | `UnrollTex3DPercentSavedThreshold` |
| 117 | 1 | `EnableLoopVersioning` |
| 118 | 18 | `LoopVersioningBudget` |
| 119 | 1 | `EnableMachineBlockPlacement` |
| 120 | 1 | `EnableLoadsInCse` |
| 121 | 1 | `EnableMachineCse` |
| 122 | 1 | `EnablePressureAwareCSE` |
| 123 | 1 | `MachineCSEUseURCandidates` |
| 124 | 18 | `MachineCseBudget` |
| 125 | 2 | `MachineCseDataRegSlack` |
| 126 | 3 | `MachineCseOccupancySlack` |
| 127 | 3 | `MachineCsePRELongLatBlockLimit` |
| 128 | 2 | `MachineCsePredRegSlack` |
| 129 | 3 | `MachineCseRRegLimit` |
| 130 | 3 | `MachineCseRRegLimitCheapOps` |
| 131 | 18 | `BindlessHeaderLoadPlaceBudget` |
| 132 | 3 | `CodeMotionMinDistance` |
| 133 | 3 | `CodeMotionURLimit` |
| 134 | 6 | `ConstHeaderLoadRegPressureThreshold` |
| 135 | 18 | `ConstLoadPlaceBudget` |
| 136 | 3 | `ConstLoadRematInstancesLimit` |
| 137 | 6 | `ConstLoadRematPressureThreshold` |
| 138 | 1 | `EnableBindlessHeaderPlaceOpt` |
| 139 | 1 | `EnableCodeMotionOpt` |
| 140 | 1 | `EnableConstLoadPlaceOpt` |
| 141 | 1 | `EnableKillHoistViaPredication` |
| 142 | 1 | `EnableKillHoisting` |
| 143 | 1 | `EnableLatencyHidingCodeMotion` |
| 144 | 1 | `EnableSinkAcrossBarSync` |
| 145 | 1 | `ForceSinkAcrossBarSync` |
| 146 | 6 | `KillHoistingRegPressureScale` |
| 147 | 18 | `LatencyHidingCodeMotionBudget` |
| 148 | 18 | `SinkAcrossBarSyncBudget` |
| 149 | 6 | `SinkAcrossBarSyncRegTargetScale` |
| 150 | 1 | `SinkCodeTexCriticalPathCheck` |
| 151 | 3 | `SinkCodeTexCriticalPathSlack` |
| 152 | 6 | `SinkCodeTexIntoBlockPredRegPressureScale` |
| 153 | 6 | `SinkCodeTexIntoBlockRegPressureScale` |
| 154 | 3 | `SinkTexCacheIntoBlock` |
| 155 | 1 | `AggressiveLICM` |
| 156 | 1 | `EnableEarlyLICM` |
| 157 | 1 | `EnableEstRPCache` |
| 158 | 1 | `EnableMachineLICMGPRPressureGate` |
| 159 | 18 | `MachineLICMCBankSpecHoistBudget` |
| 160 | 3 | `MachineLICMGPRTightActivationBuffer` |
| 161 | 3 | `MachineLICMMaxUGPRHoistDelta` |
| 162 | 3 | `MachineLICMOccupancySlack` |
| 163 | 3 | `MachineLICMRRegLimitCheapOps` |
| 164 | 3 | `MachineLICMRRegTarget` |
| 165 | 3 | `MachineLICMUGPRRematAntiDepSlack` |
| 166 | 3 | `MachineLICMUGPRReservedRegs` |
| 167 | 3 | `MachineLICMUGPRTightActivationBuffer` |
| 168 | 3 | `MachineLICMUGPRTightUpperBoundBuffer` |
| 169 | 1 | `EnableMIRRemat` |
| 170 | 18 | `RematBudget` |
| 171 | 7 | `RematGlobalHighCostFactor` |
| 172 | 7 | `RematGlobalLowCostFactor` |
| 173 | 3 | `RematInstCountLimit` |
| 174 | 7 | `RematLatencyBackOffEndingRatio` |
| 175 | 7 | `RematLatencyBackOffStartingRatio` |
| 176 | 3 | `RematLongLatencyThreshold` |
| 177 | 3 | `RematPredRegTarget` |
| 178 | 3 | `RematRRegTarget` |
| 179 | 6 | `RematRegTargetFactor` |
| 180 | 7 | `RematResourceBackOffEndingRatio` |
| 181 | 7 | `RematResourceBackOffStartingRatio` |
| 182 | 1 | `EnableMachineSink` |
| 183 | 18 | `MachineSinkBudget` |
| 184 | 1 | `MachineSinkCriticalPathCheck` |
| 185 | 3 | `MachineSinkCriticalPathSlack` |
| 186 | 1 | `SinkOptLivenessChecks` |
| 187 | 3 | `SinkOptLivenessChecksMaxRefs` |
| 188 | 1 | `SinkOptLongLatencyUseCheck` |
| 189 | 3 | `SinkOptMIOPressureMinCount` |
| 190 | 6 | `SinkOptMIOPressureRatio` |
| 191 | 3 | `SinkOptMIOPressureRegCostCap` |
| 192 | 1 | `SinkOptReduceMIOPressure` |
| 193 | 1 | `ExpandMacroIntrinsicsInCodegen` |
| 194 | 1 | `EnableMathVectorizer` |
| 195 | 1 | `MathVectorAllowExtraPrmt` |
| 196 | 18 | `MathVectorizationBudget` |
| 197 | 18 | `MathVectorizationPreProcessBudget` |
| 198 | 1 | `DisableIndexedMemToRegOpt` |
| 199 | 1 | `DisableMemToRegOpt` |
| 200 | 1 | `DisableMemToRegPressureHeuristic` |
| 201 | 1 | `DisableMemToRegProfitabilityHeuristic` |
| 202 | 1 | `DisableSetpBasedHeuristic` |
| 203 | 1 | `EnableMultiAllocaPhiExpansion` |
| 204 | 1 | `EnableSameSizeMismatchedTypePromotion` |
| 205 | 18 | `IndexedMemToRegOptBudget` |
| 206 | 3 | `MemToRegPressureThreshold` |
| 207 | 18 | `MultiAllocaPhiExpansionBudget` |
| 208 | 1 | `EnableMemorySpaceOpt` |
| 209 | 1 | `EnableMergeLoopBackedges` |
| 210 | 18 | `MergeLoopBackedgesBudget` |
| 211 | 1 | `DisableF32X2BcastCommute` |
| 212 | 18 | `PeepHoleOptBudget` |
| 213 | 1 | `PredicateTexBasedOnUses` |
| 214 | 1 | `DebugDKGPerf` |
| 215 | 3 | `DumpPerfMetricsWarpSpecialized` |
| 216 | 1 | `DumpPerfStats` |
| 217 | 8 | `PerfMetricsFuncKey` |
| 218 | 8 | `PerfMetricsWarpSpecializedOutFile` |
| 219 | 8 | `PerfStatsOutFile` |
| 220 | 1 | `EnablePhiCombiner` |
| 221 | 18 | `PhiCombinerBudget` |
| 222 | 3 | `PhiCombinerSelectBestBudget` |
| 223 | 1 | `EnableReassociate` |
| 224 | 18 | `ReassociateBudget` |
| 225 | 3 | `ReassociateRefUpperBound` |
| 226 | 1 | `EnableP2RBitSpilling` |
| 227 | 1 | `EnableRegEvictionScaling` |
| 228 | 1 | `EnableURSplit` |
| 229 | 6 | `HighVecPressureThreshold` |
| 230 | 3 | `MaxBRegCount` |
| 231 | 3 | `MaxRRegCount` |
| 232 | 3 | `MaxURRegCount` |
| 233 | 6 | `RAEvictWidthCostFactor` |
| 234 | 3 | `RALongLatencySpillCostFactor` |
| 235 | 6 | `RegEvictionScaleFactor` |
| 236 | 6 | `RegEvictionScaleVecContribFactor` |
| 237 | 3 | `RegPriorityTrumpsGlobal` |
| 238 | 6 | `RegPriorityTrumpsGlobalVecContribFactor` |
| 239 | 1 | `CombineCopyRZToCS2R` |
| 240 | 18 | `CombineCopyRZToCS2RBudget` |
| 241 | 1 | `RTCompareWithActualSpillCost` |
| 242 | 3 | `RTCrossBankMarginMultiplier` |
| 243 | 1 | `RTEnableComputeLiveThroughPenalty` |
| 244 | 1 | `RTEnableEstimateUGPROverflowCost` |
| 245 | 1 | `RTEnableSpillCostEstimation` |
| 246 | 1 | `RTForceSpillCostEstimation` |
| 247 | 6 | `RTFragFactor` |
| 248 | 6 | `RTGreedyEvictFactor` |
| 249 | 6 | `RTHighRegTargetRatio` |
| 250 | 6 | `RTLMEMBaseScaleFactor` |
| 251 | 3 | `RTLMEML1CacheMissLatency` |
| 252 | 6 | `RTLMEML1CacheSpillFactor` |
| 253 | 6 | `RTLiveThroughPenaltyFactor` |
| 254 | 6 | `RTLocalSpillCostAdjustFactor` |
| 255 | 6 | `RTLowRegTargetRatio` |
| 256 | 6 | `RTMBBNeedsAnalysisFactor` |
| 257 | 6 | `RTMIOHeavyFactor` |
| 258 | 6 | `RTMIOHeavyThreshold` |
| 259 | 3 | `RTNumTargetsAboveMaxLive` |
| 260 | 3 | `RTReduceTargets` |
| 261 | 6 | `RTRegTargetToMaxRegRatio` |
| 262 | 6 | `RTRematBenefitFactor` |
| 263 | 6 | `RTRematCostAdjustFactor` |
| 264 | 6 | `RTSmallestTargetFactor` |
| 265 | 1 | `RTSmallestTargetFactorAggrMode` |
| 266 | 6 | `RTSmemSpillAluLimitedFactorHigherTarget` |
| 267 | 6 | `RTSmemSpillAluLimitedFactorLowerTarget` |
| 268 | 6 | `RTSmemSpillFactor` |
| 269 | 6 | `RTSmemSpillFactorHighRegTarget` |
| 270 | 6 | `RTSmemSpillFactorLowRegTarget` |
| 271 | 6 | `RTSplitCostAdjustFactor` |
| 272 | 6 | `RTSplitCostAluLimitedFactor` |
| 273 | 6 | `RTSplitCostMaxBBFreqLimit` |
| 274 | 6 | `RTTexHeavyFactor` |
| 275 | 6 | `RTUGPRCascadeCostFactor` |
| 276 | 1 | `RTVerboseDump` |
| 277 | 2 | `RTVerboseDumpMBB` |
| 278 | 6 | `RTWideVectorContiguityFactor` |
| 279 | 3 | `RTWideVectorContiguityThresholdDivisor` |
| 280 | 6 | `RTWideVectorCountScaleFactor` |
| 281 | 6 | `RTWideVectorRegFragFactor` |
| 282 | 6 | `RTWideVectorRegFragOffset` |
| 283 | 6 | `RTWideVectorSpillCostFactor` |
| 284 | 1 | `DisableSmemReservation` |
| 285 | 1 | `AllocSharedMemInCodegen` |
| 286 | 1 | `DisableInterleavingInSmemSpilling` |
| 287 | 1 | `DisableSmemSpilling` |
| 288 | 1 | `EnableUPredSpillRedirect` |
| 289 | 1 | `EnableURegSpill` |
| 290 | 2 | `MaxSmemSpillSlots` |
| 291 | 1 | `ConstraintGroupsPerRegisterBank` |
| 292 | 1 | `DisableRegisterCoalescerConstrainedOpcodes` |
| 293 | 1 | `EnableCGUnspillableInterferenceCheck` |
| 294 | 1 | `EnableConstraintGroupCollector` |
| 295 | 1 | `EnableConstraintGroupOverlapResolver` |
| 296 | 1 | `EnableCrossOperandRegAlloc` |
| 297 | 1 | `EnableExclusiveConstraintGroup` |
| 298 | 1 | `EnablePreRAPseudoExpansion` |
| 299 | 1 | `EnableSpillStagingCGExclusion` |
| 300 | 1 | `EnableStagingTempRescueEviction` |
| 301 | 1 | `EnableReloadHints` |
| 302 | 18 | `ReloadHintsBudget` |
| 303 | 3 | `ReloadHintsWindow` |
| 304 | 1 | `EnableRemat` |
| 305 | 3 | `RematRegTarget` |
| 306 | 1 | `EmitCFenceStageInfo` |
| 307 | 6 | `SchedHighPressureThreshold` |
| 308 | 3 | `SchedMaxMemDepSizeLimit` |
| 309 | 3 | `SchedReadyQueueLimit` |
| 310 | 1 | `TreatCFenceAsSchedBarrier` |
| 311 | 1 | `DynamicUnSchedPredLiveCountTracking` |
| 312 | 1 | `EnableLatencySched` |
| 313 | 3 | `LongLatencyThreshold` |
| 314 | 3 | `SchedCarefulPenaltyFactor` |
| 315 | 3 | `SchedCriticalPathDiffThreshold` |
| 316 | 3 | `SchedDepthPressureSlack` |
| 317 | 3 | `SchedLargeSlackThreshold` |
| 318 | 18 | `SchedLatencyBudget` |
| 319 | 7 | `SchedLatencyLimitedRatio` |
| 320 | 3 | `SchedMaxRLiveCarefulSlack` |
| 321 | 3 | `SchedMaxRLiveOKslack` |
| 322 | 3 | `SchedMaxRTarget` |
| 323 | 3 | `SchedMaxURLiveCarefulSlack` |
| 324 | 3 | `SchedMinNeededWideVectorSlack` |
| 325 | 3 | `SchedMinVectorLimitPerWidth` |
| 326 | 1 | `SchedModelExpectedPressure` |
| 327 | 2 | `SchedModelExpectedPressureSlack` |
| 328 | 2 | `SchedTargetLongLatBatchLimit` |
| 329 | 3 | `SchedTargetRegisterALUBoundSlack` |
| 330 | 6 | `SchedTargetRegisterALUBoundSlackFactor` |
| 331 | 6 | `SchedTargetRegisterALUHeavyFactor` |
| 332 | 6 | `SchedTargetRegisterALUInstRatio` |
| 333 | 6 | `SchedTargetRegisterALUTexRatio` |
| 334 | 6 | `SchedTargetRegisterSmallRegTgtFactor` |
| 335 | 6 | `SchedTargetRegisterToMaxRRegsRatio` |
| 336 | 3 | `SchedTargetSelectionMode` |
| 337 | 3 | `SchedTexRegisterSlack` |
| 338 | 3 | `SchedURSlackForUnschedLiveTracking` |
| 339 | 6 | `SchedVecAdjustFactorForUnschedGPRLimit` |
| 340 | 1 | `SchedVecAdjustForUnschedGPRLimit` |
| 341 | 3 | `SchedVecPenaltyFactor` |
| 342 | 6 | `SchedVecThresholdForUnschedGPRLimit` |
| 343 | 3 | `AntiDepMinLatencyForDecoupled` |
| 344 | 1 | `EnablePostSched` |
| 345 | 1 | `ModelRegWBConflicts` |
| 346 | 18 | `PostSchedBudget` |
| 347 | 3 | `PostSchedCriticalPathDiffThreshold` |
| 348 | 3 | `PostSchedCriticalPathDiffThresholdTex` |
| 349 | 1 | `PostSchedPreserveKillLoadOrder` |
| 350 | 1 | `PostSchedPrintDAG` |
| 351 | 3 | `PostschedMaxInstsInSchedRegion` |
| 352 | 1 | `PrioritizeMbarrierArriveViaCriterion` |
| 353 | 1 | `PrioritizeMbarrierArriveViaLatency` |
| 354 | 1 | `RebalancePipes` |
| 355 | 1 | `EnableReduceRegSched` |
| 356 | 1 | `EnableSchedTargetSelection` |
| 357 | 3 | `PreschedMaxInstsInSchedRegion` |
| 358 | 3 | `PreschedP2RBitSpillingPressureThreshold` |
| 359 | 18 | `SchedReduceRegBudget` |
| 360 | 1 | `EnableSelFolder` |
| 361 | 1 | `EnableSelFolderHighLatOnly` |
| 362 | 18 | `SelFoldBudget` |
| 363 | 1 | `EnableSingleThreadIsZeroComparison` |
| 364 | 1 | `ForceSingleThreadIsZeroComparison` |
| 365 | 3 | `CheapInstructionThreshold` |
| 366 | 1 | `EnableSpeculativelySinking` |
| 367 | 6 | `FrequentBlockExecutionThreshold` |
| 368 | 3 | `MaxBlockSizeThreshold` |
| 369 | 3 | `MaxSourceBlockSizeThreshold` |
| 370 | 3 | `MinTargetBlockSizeThreshold` |
| 371 | 1 | `SpecSinkAlwaysAssumeProfitable` |
| 372 | 18 | `SpecSinkCandidateBudget` |
| 373 | 3 | `SpecSinkCandidateThreshold` |
| 374 | 1 | `SpecSinkPropagateCarryPhiConst` |
| 375 | 3 | `SpecSinkRegPressureAfterThreshold` |
| 376 | 6 | `SpecSinkRegPressureFactor` |
| 377 | 3 | `SpecSinkTargetBlockPredLimit` |
| 378 | 3 | `TotalMaxInstCostThreshold` |
| 379 | 1 | `EnableConvertShflToCopy` |
| 380 | 1 | `EnableLocalWarpSyncElimination` |
| 381 | 1 | `EnableRedundantBarrierRemoval` |
| 382 | 1 | `EnableSyncOptimization` |
| 383 | 18 | `LocalWarpSyncEliminationBudget` |
| 384 | 1 | `EnableEnhancedInnerRegionSyncLogic` |
| 385 | 1 | `EnableGenerateUnalignedSyncSlowFastPath` |
| 386 | 18 | `EnableGenerateUnalignedSyncSlowFastPathBudget` |
| 387 | 1 | `EnableSynchronization` |
| 388 | 3 | `ExitSyncInstrThreshold` |
| 389 | 3 | `NumSyncIterations` |
| 390 | 8 | `SynchCFGFile` |
| 391 | 1 | `EnableOptCustomABI` |
| 392 | 1 | `EnableSyscallSelection` |
| 393 | 1 | `EnableTTUIntrinsics` |
| 394 | 1 | `AllowDerivatives` |
| 395 | 1 | `AllowRcpRsqToSqrt` |
| 396 | 1 | `EliminatePhiWithSameInputs` |
| 397 | 1 | `EnableDeviceFunctionSupport` |
| 398 | 1 | `UnitTest` |
| 399 | 3 | `SpeculativelyHoistTex` |
| 400 | 1 | `TexSpecAllowSpeculation` |
| 401 | 1 | `TexSpecHoistLoad` |
| 402 | 3 | `TexSpecMaxNumInstsToSpecBase` |
| 403 | 3 | `TexSpecMaxNumInstsToSpeculate` |
| 404 | 3 | `TexSpecMaxNumTexInstsInBlock` |
| 405 | 2 | `TexSpecMaxRegLiveCount` |
| 406 | 6 | `TexSpecMovWeightForHoisting` |
| 407 | 1 | `TexSpecPredicateTexOnly` |
| 408 | 1 | `DisableAtomicCoalescing` |
| 409 | 1 | `DisableRuntimeDivergenceCheck` |
| 410 | 18 | `MaxUAtomicBudget` |
| 411 | 3 | `UniformAtomicBlockInstrLimit` |
| 412 | 18 | `ConvertToURBudget` |
| 413 | 1 | `DisableTexSurfBindlessOffURpromotion` |
| 414 | 1 | `DisableTexSurfURpromotion` |
| 415 | 8 | `DisableUDPBaseOp` |
| 416 | 1 | `DisableURFLivenessTradeoff` |
| 417 | 1 | `DisableUniformValidation` |
| 418 | 1 | `DisableUreg` |
| 419 | 1 | `EnableHoistInUDP` |
| 420 | 1 | `EnablePostUniformPeephole` |
| 421 | 1 | `EnableSynchronizedCohesiveRegs` |
| 422 | 18 | `FoldImmThroughMovBudget` |
| 423 | 18 | `ForceLdgToLDCUBudget` |
| 424 | 1 | `PreferUDPForSpecialInstrs` |
| 425 | 18 | `RemoveRedundantR2URBudget` |
| 426 | 6 | `TexToConvertRatio` |
| 427 | 3 | `URFAllowedRejections` |
| 428 | 18 | `URFCandidateBudget` |
| 429 | 6 | `URFConvertAdditionalScaleFactor` |
| 430 | 1 | `URFConvertEachProfitableCandidate` |
| 431 | 3 | `URFConvertMaxDistance` |
| 432 | 6 | `URFConvertScaleFactor` |
| 433 | 1 | `URFCostAwareOrdering` |
| 434 | 1 | `URFCumulativeLivenessLimit` |
| 435 | 3 | `URFNumInstsInBlockThreshold` |
| 436 | 6 | `URFTradeoffConvertCostFracLimit` |
| 437 | 6 | `URFTradeoffConvertCostLimit` |
| 438 | 6 | `URFTradeoffConvertCostLimitFactor` |
| 439 | 6 | `URFTradeoffConvertCostPerRefRatio` |
| 440 | 3 | `URFTradeoffHighPressureSlotsReductionThreshold` |
| 441 | 6 | `URFTradeoffHighPressureSlotsThresholdSlack` |
| 442 | 6 | `URFTradeoffLivenessPerInstThreshold` |
| 443 | 3 | `URFTradeoffMaxLiveReductionThreshold` |
| 444 | 6 | `URFTradeoffMaxLiveThreshold` |
| 445 | 6 | `URFTradeoffMaxRegLiveRatio` |
| 446 | 6 | `URFTradeoffRegTargetFactor` |
| 447 | 3 | `URFTradeoffReuseHighPressureRegsConvertsThreshold` |
| 448 | 3 | `UregMode` |
| 449 | 1 | `WarpIdxOffsetDivideRecognition` |
| 450 | 1 | `DisableAutomaticYieldInsertion` |
| 451 | 1 | `DisableFormalArgBasedYields` |
| 452 | 1 | `DisableReturnBasedYields` |
| 453 | 1 | `DisableYieldInsertionAtFunctionEntry` |
| 454 | 1 | `AssertIfPeelingLoopForTexSurf` |
| 455 | 18 | `BranchCoalescingBudget` |
| 456 | 3 | `BranchCoalescingInstrLimit` |
| 457 | 1 | `CloningDisabled` |
| 458 | 3 | `CoalescingHeuristic` |
| 459 | 3 | `CoalescingHeuristicLowestRegCount` |
| 460 | 6 | `CoalescingRegistersMaxliveFactor` |
| 461 | 3 | `CompileMode` |
| 462 | 1 | `ComputeShader` |
| 463 | 18 | `ConvergentBlockCheckBudget` |
| 464 | 3 | `CtaSizeX` |
| 465 | 3 | `CtaSizeY` |
| 466 | 3 | `CtaSizeZ` |
| 467 | 1 | `DisableCpAsyncPeeling` |
| 468 | 1 | `DisableFastMathFmad` |
| 469 | 1 | `DisableImplicitMemDesc` |
| 470 | 1 | `DisableInsertWarpsyncInConvBlockAfterSpill` |
| 471 | 1 | `DisableOperandCommutation` |
| 472 | 1 | `DoInsertWarpsyncAfterSyncRegionsHavingBreak_SW3129085` |
| 473 | 1 | `DoInsertWarpsyncAfterSyncRegions_SW5048043` |
| 474 | 1 | `EnableAAInOpt` |
| 475 | 1 | `EnableBranchCoalescer` |
| 476 | 1 | `EnableBranchFolder` |
| 477 | 1 | `EnableBreakUTCMMAAntiDeps` |
| 478 | 1 | `EnableCGCFGSimplify` |
| 479 | 1 | `EnableDeadLoopElim` |
| 480 | 1 | `EnableEarlyCse` |
| 481 | 1 | `EnableFastMathFtz` |
| 482 | 1 | `EnableFastMathLaxFP16ApproximateDivision` |
| 483 | 1 | `EnableFastMathReorderFloat` |
| 484 | 1 | `EnableHalfPromotion` |
| 485 | 1 | `EnableIRSinking` |
| 486 | 1 | `EnableInstCombine` |
| 487 | 1 | `EnableInstSimplify` |
| 488 | 1 | `EnableIntrRange` |
| 489 | 1 | `EnableLICM` |
| 490 | 1 | `EnableLateIfCvt` |
| 491 | 1 | `EnableLoopOpt` |
| 492 | 1 | `EnableMeshShader` |
| 493 | 1 | `EnableModifierPrinting` |
| 494 | 1 | `EnableNVVMAllocaDemotion` |
| 495 | 1 | `EnableNaryReassociate` |
| 496 | 1 | `EnableOldDivergenceAnalysis` |
| 497 | 1 | `EnablePostOptRegPressure` |
| 498 | 1 | `EnablePreLoopOptInstSimplify` |
| 499 | 1 | `EnablePromoteLmemToUniform` |
| 500 | 1 | `EnableSimpleDSE` |
| 501 | 1 | `EnableSimplifyCFG` |
| 502 | 1 | `EnableSubInsertCoalesce` |
| 503 | 1 | `EnableSubInsertMultiUseNarrow` |
| 504 | 1 | `EnableTcgen05Guardrails` |
| 505 | 1 | `EnableTexNoDep` |
| 506 | 1 | `EnableTmemExpansion` |
| 507 | 1 | `EnableUnrolledTexCSE` |
| 508 | 1 | `EnableWideSrcSubextractCoalesce` |
| 509 | 3 | `ForceLdcToLDCU` |
| 510 | 1 | `ForceLdgToLDCU` |
| 511 | 1 | `GenerateCudaFp16Fdiv` |
| 512 | 1 | `InitUninitializedRegs` |
| 513 | 6 | `LatencyLimitedThreshold` |
| 514 | 3 | `OptLevel` |
| 515 | 14 | `PerfStatsRegTargets` |
| 516 | 1 | `PreVectorizeEarlyCse` |
| 517 | 14 | `RegTargets` |
| 518 | 1 | `RelaxSubInsertHighPressureGuard` |
| 519 | 3 | `SMemPerSM` |
| 520 | 3 | `SharedMemorySize` |
| 521 | 1 | `SkipMbarrierInitPeelingLoopIfPossible` |
| 522 | 6 | `TexHeavyThreshold` |
| 523 | 1 | `TieMMAAccumulators` |
| 524 | 3 | `UniformMbarrierMode` |
| 525 | 3 | `UnrolledTexCSECap` |
| 526 | 3 | `VaryingWarpSyncDiverges` |

## ADDENDUM (2026-12-17, doc 71) — §4/§5 type mapping closed

§4's "type-id → type-name mapping beyond type 8 not proven" is closed (doc 71 §2): full
descriptor-type semantics over all 527 knobs. §5's "0x2d6d170 internals" closed: std::string
move-assign, SSO-aware (doc 71 §3).
