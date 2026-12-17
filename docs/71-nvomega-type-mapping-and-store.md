# NVOMEGA type-id mapping complete; `0x2d6d170` is a std::string move

Date: 2026-12-17. Closes doc 47 §6 / doc 61 §4's open item (*"type-id → type-name mapping
beyond type 8 not proven"*) and walks doc 58's store routine. All addresses gpucomp 620.

## 1. Two enums, not one

The registry carries **two distinct type enumerations**:

**A. Syntax enum — 12 entries, contiguous C strings** at `0x534a388`–`0x534a3e6` (each gap
exactly = prior name length + 1, proven byte-exact):

| idx | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| name | Overwrite | Append | Boolean | UInteger | ULong | Double | UIntRange | ULongRange | UIntList | ULongList | Budget | When |

These are the *value-syntax* types the help blob lists ("The following knob types are
supported via the corresponding syntax"). `StrL` is not in this enum — the help blob calls it
a "special knob type".

**B. Descriptor type byte — 20 slots (0–0x13)** in each of the 527 descriptor records. This
is the knob's *semantic* type, dispatched by the setter jump table (doc 58). It is **not** the
syntax index: `Budget` is descriptor type **18** but syntax index **10**; string is descriptor
**8** while `StrL` sits outside the syntax enum. The per-type handler bridges descriptor type
→ the syntax parser it needs (each handler calls a distinct routine: type 1→`0x2d6f570`,
18→`0x2d71f60`, 19→`0x2d71210`, …).

## 2. Descriptor type → meaning (name-correlated over all 527)

| desc type | knobs | meaning (from the decoded names) |
|---|---|---|
| 1 | 245 | **Boolean** — `Enable*` / `Disable*` switches |
| 2 | 8 | integer limit — `OptBisectLimit`, `*Slack`, `*MBB` |
| 3 | 131 | integer count/window/threshold — `*Window*`, `*Distance`, `*Count`, `*Threshold` |
| 6 | 77 | **Double** scale factor — `*Factor`, `*ScaleFactor` |
| 7 | 7 | **Double** ratio/cost — `*CostFactor`, `*Ratio` |
| 8 | 11 | **string** — `RemarksOutputFile`, `RemarksPasses`, `KnobsFile` (doc 58) |
| 9 | 2 | list/args — `ExtraPrintAfter`, `ClArgs` |
| 14 | 2 | list — `PerfStatsRegTargets`, `RegTargets` |
| 18 | 43 | **Budget** — `*Budget` (the "true for first N queries" type) |
| 19 | 1 | **When** — the conditional-applier singleton |

Types with a handler but **no knob in 620** (reserved/unused): 0 (reject), 4, 5, 10, 11, 12,
13, 15, 16, 17. (10 of 20 slots idle; 245+8+131+77+7+11+2+2+43+1 = 527 ✓.)

This completes the mapping doc 61 §4 left open: every descriptor type with a knob is now
semantically identified, and the two-enum structure (semantic descriptor type bridged to a
12-value syntax enum by the handler) is proven.

## 3. `0x2d6d170` — std::string move-assignment (doc 58's "store")

Doc 58 isolated the slot-77 store as `call 0x2d6d170`. Walking it: it is a **string move
assign** (`dst ← src`) over the MSVC-style `{data*, size, SSO-buf}` layout, SSO-aware:

```asm
0x2d6d170: push rbp/rbx; rbp=dst(rdi), rbx=src(rsi)
0x2d6d178: lea rax,[rbx+0x10]          ; &src.sso_buf
0x2d6d180: mov rsi,[rsi] / mov rdi,[rdi] ; src.data, dst.data
0x2d6d186: cmp rsi,rax; je <src-is-SSO>
0x2d6d18b: lea rdx,[rbp+0x10]; cmp rdi,rdx; je <dst-is-SSO>
; both-heap path (0x2d6d194): steal pointers
   [dst]=src.data; [dst+8]=src.size; [dst+0x10]=src.sso_field
   [src]=dst_old_data; [src+0x10]=dst_sso; [src+8]=0; [old_dst_data]=0  ; zero src
```

So doc 58's "store the parsed value into writtenEntry+8" is a **move** of the parsed
`std::string` into the registry entry — no copy, source zeroed. The SSO branches
(`0x2d6d1d0`, `0x2d6d1f0`) handle heap→SSO and SSO→heap cases. This is ordinary compiler-generated
string-move code; nothing knob-specific remains inside it.

## 4. What this changes

- Doc 47 §6 / doc 61 §4 type-mapping limit **closed**: 10 descriptor types semantically
  identified over all 527 knobs; two-enum structure proven; 10 reserved slots enumerated.
- Doc 58's store routine **closed**: `0x2d6d170` = std::string move-assign (SSO-aware).
- No new optimisation surface: this is registry plumbing. The safety posture (doc 61 §3) is
  unchanged — names known, values not, do not set blind.

## 5. Limits

- Descriptor→syntax *parser* selection is proven structurally (each handler calls a distinct
  parser) but the individual parser bodies were not all walked (only type 1's head).
- The 10 unused descriptor types' intended semantics are inferred as reserved (no 620 knob
  uses them); their handlers exist, so they are supported-but-unpopulated, not dead code.
- Nothing written to any registry (read-only).

Doc 06 §6: 32 ✅ / 0 ⚠️.
