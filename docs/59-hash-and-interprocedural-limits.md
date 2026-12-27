# Hash identification attempted and rejected; remaining registry sites are ebp-frame/wrapper class

Date: 2026-12-13. Two continuations, both ending in proven limits rather than closures —
recorded as such (the audit's rule: a limit with evidence beats a claim without).

## 1. NVOMEGA name-hash identification — rejected candidates

Question (doc 47 §3): descriptor blob records start with 16 hash-like bytes; slot 77's name
length is 9. Tested slot-77 candidates (`KnobsFile`, `knobsfile`, `KnobFile`, `knobfile`,
`KnobsPath`, `knobs_file`, `ocgKnobsFile`, `KNOBSFILE`) against both blob prefixes
(A @`0x5f06760`: `654815b0add8d3a61f00…`, B @`0x5f066c0`: `687b10ba000ed57a…`)
under: MD5 (doc 47, rejected), FNV-1a-64, FNV-1-64, djb2, sdbm, xxHash64 seed 0
(implementation validated against the known empty-string vector `0xef46db3751d8e999` after
fixing a P3 constant typo). **No candidate matches under any tested hash.**

Binary census for hash immediates: FNV prime `0x100000001b3` occurs 3× (file offsets
`0x516eda/0x516f31/0x51716b` — inside `nvGetCompilerInterface`'s accessor-ladder region,
doc 15, *not* the parser); xxHash primes occur 19×/13× around file offset `0x6d9xxx`
(generic hashing code, relationship to knob names unproven); Murmur3 constants: **0 hits**.
Conclusion: either the blob prefixes are not name hashes at all (they may be default-value
struct contents — the floats visible behind them in doc 47 support this), or the hash is
seeded/custom. **Name enumeration remains blocked**; identifying it needs the parser's
compare function traced to its hash (inside `0x2d77ff0` beyond the walk in doc 58) or live
probing (user-dependent). Recorded as a proven limit with the rejected set enumerated.

## 2. Remaining registry sites — pattern census

Of doc 51's 184 unresolved, the x86 subset (22) was classified by hKey source:

| pattern | example | why trackers fail |
|---|---|---|
| **ebp-frame** (`mov edx,[ebp-0x24]; push edx`) | `nvsmartmax` `InstalledDisplayServers` (query `0x1001f0ef`) | esp-normalization trackers don't model ebp frames; slot identity needs ebp-delta tracking |
| **wrapper-return** (open via call to helper, handle back in `eax`/stack) | `nvsmartmax` open = `call 0x1002016f` @`0x1001f0cd`, not a direct `RegOpenKeyEx` | intra-function proof impossible; needs wrapper-body walk + return threading |
| **tainted long-range** (open→query distance 0x83d with intervening calls) | `opencl32` `OpenCLDriverName` | BFS taints on unknown-cleanup calls between |

The nvsmartmaxapp pair (`EnableRID72201`) is ebp-frame too (`push [ebp-4]` as arg1). These are
**structural** classes, not checker oversights: doc 51's esp-trackers and doc 57's anchored
BFS both key on rsp-relative slots. Closing them needs ebp-aware + interprocedural analysis
(wrapper bodies walked, returned handle threaded to the caller's slot) — the next method
class, not run here. The pairings themselves are *not* doubted (agent 2's value/subkey
recoveries are literal-exact); only the handle-slot proof is outstanding.

## 3. Totals (unchanged)

147 slot-proven / 5 mismatches / 184 unresolved (docs 51+57). This doc adds: hash-candidate
rejection set (§1) and the unresolved class census (§2). No totals change.

## 4. Limits

- Hash: seeded xxh64, custom hashes, and "prefix is not a hash" all remain possible;
  identification needs parser-compare tracing or live probing.
- Interprocedural: wrapper bodies (`0x1002016f` et al.) not walked; ebp-frame tracking not
  implemented.
- Nothing on the live system was touched (read-only throughout).

Doc 06 §6: 32 ✅ / 0 ⚠️.

## CORRECTION (2026-12-13, doc 60) — §2 wrapper-return exemplar

The `nvsmartmax` "wrapper-return" exemplar is wrong: `0x1002016f` is a stack-check stub
(MPX `bnd` prologue), and the pair is intra-function ebp-frame (`[ebp-0x24]` both sides,
byte-verified). ebp-aware tracking (doc 60) resolves 13/13 x86 sites with 0 mismatches;
doc 59 §2's class table retains ebp-frame (now handled) and tainted long-range; the
wrapper-return class is unproven-as-exemplified. Doc 51's 3 x86 BFS mismatches also fall
(esp-normalization artifacts).

## CORRECTION (2026-12-13, doc 61) — §1 wrong model

The "hash" search assumed hashed names. The blob is transform-obfuscated plaintext
(decoder = the registry's own `0x2d6ced0`); all 527 names decode cleanly (doc 61).
§1's candidate rejections stand as executed, but the premise is retracted.

> **Correction (verification round):** §3's "5 mismatches" omitted doc 57's retracted D3DX pairing;
> the standing at this point was **6 mismatches / 183 unresolved** (147 + 6 + 183 = 336). D3DX was
> later proven via token (doc 69 §1); the final union stands at 262 + 74 = 336 (doc 72).
