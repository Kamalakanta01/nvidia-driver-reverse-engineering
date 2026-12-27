# The settings-table builder, isolated — ARM64 `nvlddmkm.sys` PAGE_DD @ `0x1417f6b48`

Date: 2026-12-27. Closes the **builder half** of doc 74 §5's open limit (the reader-loop half remains open — §6; the "248-entry" figure is the lead's x64 count — ours is ~92) ("the single 248-entry table builder + reader loop
not isolated"). The builder function is now **located, its entry layout verified, 18 entries
extracted with {name, dest, default}, and its per-entry handoff helpers characterized** — all from
our own ARM64 621.47 binary. Orbmu2k's x64 work (doc 73 §1) remains the *lead*; every address
below is ours.

## 1. Locator method (how the builder was found)

1. Doc 74's all-code-section scan found 117 distinct `_DDRDATA` strings; a PAGE_DD-only rescan counted 134 raw `adrp+add` ref instances (116 distinct names) — the chain is 134 raw → 116 distinct → 98 setting-style names after fragment filtering.
2. Density clustering (16 KB windows) over the 134 PAGE_DD refs: **92 refs inside
   `0x1417f6bd4..0x1417fa898`** — a 15.6 KB window, ~2.5× denser than any other region.
3. Function prologue scan backward from the cluster: `stp x29, x30, [sp, #-0x60]!` at
   **`0x1417f6b48`** (PAGE_DD) — the builder.

## 2. Builder structure (disassembly-verified)

```asm
0x1417f6b64: bl  0x140dd3040            ; ARM64 stack-cookie init (__security_init_cookie eq.)
0x1417f6b68: mov x15, #0x183
0x1417f6b70: sub sp, sp, x15, lsl #4    ; 0x1830-byte frame: room for ~92+ entries + aux arrays
0x1417f6b74: mov x19, x0                ; x19 = arg0 = adapter/this object
0x1417f6b88: ldr x8, [x19, #0x2330]     ; sub-object
0x1417f6b8c: ldrb w27, [x8, x22]        ; w27 = [[obj]+0x464a] flag byte (gates some entries)
0x1417f6b90: bl  0x140e15d50
0x1417f6b98: ldr w8, [x0, #0x8068]      ; reads a CURRENT setting value
0x1417f6bb4: str w8, [sp, #0x1800]      ; ...stashed for later entries
```

**Entry layout — 0x18-byte stride on the stack, identical in shape to Orbmu2k's 248 × 0x18
`{wchar_t* name, DWORD* dest, DWORD default}` table** (their layout was the lead; ours verified
independently):

```asm
adrp x9, #0x141653000          ; _DDRDATA page
add  x10, x9, #0x668           ; name VA 0x141653668 = 'HdmiColorDepthPolicy' (UTF-16)
add  x9, x19, #0x988           ; dest = adapter object + 0x988
stp  x8, x9, [sp, #0x90]       ; entry {name, dest} at sp+0x90
mov  w8, #4
str  w8, [sp, #0xa0]           ; default at slot+0x10
```

Dest offsets form a dense settings block **`x19+0x980..0x9cc`** inside the arg0 object — the
ARM64 analog of Orbmu2k's `[[adapter]+0x49B0]` dest pointer (different object layout, same idea:
a per-adapter settings block).

## 3. Extracted entries (18 of ~92; linear dataflow, machine-checked strings)

Full machine-readable dump: `work-opencode/builder-entries.json`. ✓ = hand-verified against raw
disassembly.

| stack slot | name VA | name | dest | default |
|---|---|---|---|---|
| 0x060 | 0x141653618 | `hdmiEdidOverride` | x19+0x980 | 0 ✓ |
| 0x078 | 0x141653640 | `ColorDepthPolicy` | x19+0x984 | 2 ✓ |
| 0x090 | 0x141653668 | `HdmiColorDepthPolicy` | x19+0x988 | 4 ✓ |
| 0x0a8 | 0x141653698 | `HdmiColorDepthPriority` | x19+0x98c | (stale) |
| 0x0c0 | 0x1416536c8 | `DisplayPort10bpcPolicy` | x19+0x990 | (stale) |
| 0x0d8 | 0x1416536f8 | `RmEdpBacklightEnGpioMode` | x19+0x994 | 0 |
| 0x0f0 | 0x141653730 | `DpMstModeFiltrationPolicySelect` | x19+0x998 | 2 ✓ |
| 0x108 | 0x141653770 | `dpBpcOverride` | x19+0x99c | (unset here) |
| 0x120 | 0x141653790 | `edpBpcOverride` | x19+0x9a0 | 8960 |
| 0x138 | 0x1416537b0 | `DpMstMaxMonitorsPerLogicalGpu` | x19+0x9a8 | 128 |
| 0x150 | 0x1416537f0 | `DpMstMaxMonitorsPerConnector` | x19+0x9ac | 16 |
| 0x168 | 0x141653830 | `DisplayPortCfgPolicy` | x19+0x9a4 | (stale) |
| 0x180 | 0x141653860 | `LogicScalingMode` | x19+0x9b0 | (unset here) |
| 0x198 | 0x141653888 | `ForceCVT-RB1600x1200x60` | x19+0x9b4 | (unset here) |
| 0x1b0 | 0x1416538b8 | `SDTVScalingRatio` | x19+0x9b8 | 90 |
| 0x1c8 | 0x1416538e0 | `IntlTMDSModeClip` | x19+0x9bc | 1 |
| 0x1e0 | 0x141653908 | `SDTVDefaultMode10x7` | x19+0x9cc | (unset here) |
| 0x1f8 | 0x141653930 | `Override1400x1050` | x19+0x9c0 | (unset here) |

"(stale)" = the linear-scan dataflow picked up a reused register/slot value; the name and dest are
sound (string-verified + stride-verified), the default needs CFG-aware re-extraction. Notable:
`edpBpcOverride=8960`, `DpMstMaxMonitorsPerLogicalGpu=128`, `DpMstMaxMonitorsPerConnector=16` are
plausible real defaults (bit-depth/MST fan-out limits); a magic `0x654321` default appears later
in the function (`mov w9,#0x4321; movk w9,#0x65,lsl#16` at `0x1417f6cc4`).

## 4. Per-entry handoff — two `_DDTEXT` helpers

After each entry is built, the builder calls (repeated per entry, `add x0/x1, sp, #slot` + `bl`):

- **`0x140dd55f0`** (`_DDTEXT`) — **packed-descriptor decoder**: takes the entry + a packed
  descriptor word and extracts ~19 byte fields via `ubfx`/`sbfiz` at bit offsets 8, 0xa, 0xc,
  0xe, 0xf, 0x11..0x1a — the same descriptor-field-encoding family as the NVOMEGA type mapping
  (doc 71: two enums, 12-syntax + 20-descriptor).
- **`0x140dd6168`** (`_DDTEXT`) — **capability-mask merger**: ORs the entry's bits into an
  accumulated 64-bit mask with per-bit propagation (`orr` + `bfi` chains over bits 1..8, 0x21,
  ...). The display driver thus aggregates per-setting capability bits into a global mask while
  registering entries.

The stack-cookie helpers (`0x140dd3040`/`0x140dd3060`) are boilerplate, not table logic.

## 5. Reader side — registry call sites mapped (separate section)

The registry APIs are **not** in PAGE_DD; the builder and the reader live in different sections:

| API | call sites | sections |
|---|---|---|
| `ZwQueryValueKey` | 31 | .text 10, PAGE_K 17, PAGE 3, PAGE_WSV 1 |
| `ZwOpenKey` | 25 | .text 4, PAGE_K 18, PAGE 1, PAGE_WSV 1, INIT 1 |
| `ZwSetValueKey` | 12 | PAGE_K 9, PAGE 3 |
| `ZwCreateKey` | 9 | PAGE_K 8, PAGE 1 |
| `ZwDeleteValueKey` | 7 | PAGE_K 6, INIT 1 |
| `IoOpenDeviceRegistryKey` | 9 | PAGE_K 8, .text 1 |
| `ZwEnumerateValueKey` | 4 | .text 4 |

Sampled PAGE_K function `0x141ad6f00` (contains the `ZwOpenKey` at `0x141ad6f44`): a generic
open-key helper — builds `OBJECT_ATTRIBUTES`, `ZwOpenKey` via IAT slot `0x140eb8470` with access
`2` (GENERIC_READ), queries via slot `0x140eb87e8`, closes via `0x140eb81f8`, logs failure with
tag `0x3874d619`. The dense PAGE_K cluster (`0x141ad6xxx..0x141ad9xxx`) interleaves all five
registry APIs — consistent with a registry-service module that the settings table's readers call
per name, rather than one monolithic loop.

## 6. What remains open (honest)

- **Full ~92-entry extraction**: linear-scan dataflow resolved 18 cleanly; the rest defeat it
  (branches, reused stack slots, multi-table construction in the 0x1830 frame). Needs CFG-aware
  dataflow or dynamic tracing. Names + dests for all 134 refs are already in
  `work-opencode/pagedd-refs.json`.
- **Final table storage**: where the registered entries land (heap object reachable from the
  adapter) is not yet pinned; the two `_DDTEXT` helpers take the entries but the accumulator/mask
  destination object is unresolved.
- **The exact per-name `ZwQueryValueKey` reader loop**: call sites are mapped and the helper
  pattern sampled, but the loop that iterates the registered table and reads each name was not
  isolated to one function (readers are distributed; PAGE_K is a registry-service module).
- **arg0's origin**: which caller constructs/passes the adapter object (ties to the
  `IoOpenDeviceRegistryKey` adapter-key path from the lead).

None of these change doc 74's census (98 names); they refine the mechanism from "runtime-built
table, location unknown" to "builder isolated at `0x1417f6b48`, layout `{name,dest,default}` ×
0x18 verified, 18 entries extracted, handoff helpers characterized."

Doc 06 §6: 34 ✅ / 0 ⚠️.
## Verification-round note (2026-12-27)
- §3's table vs `builder-entries.json`: the JSON records 556 for `hdmiEdidOverride` — a
  stale-register artifact of the linear extractor. The hand-check stands: `str wzr, [sp, #0x70]` at
  `0x1417f6ba0` stores the default slot (0x60+0x10), so the default is 0 as tabled. The JSON is the
  extractor's raw output and was not hand-corrected; the table's hand-verified column is authoritative.

## Correction (doc 77, 2026-12-27)

- **§4 attribution error:** the helper1/helper2 tail (`0x1417fa8d4..0x1417fb2a8`) belongs to
  **sibling function `0x1417fa020`** — a capability-mask compiler (gated merges into
  `[[obj+0x2340]+idx+0x4b0]` accumulators; helper1 = descriptor→mask mixer over literal mask
  tables `0x140dd5958+`) — **not** the builder. The overlapping stack slots were two different
  frames. The builder's true extent is **`0x1417f6b48..0x1417f8fac`** (epilogue `0x1417f8fa8` /
  `ret 0x1417f8fac`); it consumes its entries via an internal 252-iteration read-or-default loop
  at `0x1417f874c..0x1417f877c` (doc 77 §2) — the table is never passed by address.
- §6's reader-loop open item is **closed by doc 77**; §3's extraction refined there
  (`HdmiColorDepthPriority` default = 6 hand-verified; `DisplayPortCfgPolicy` default =
  0x654321 magic confirmed at slot `0x168+0x10`).
- The caller chain (doc 77 §3): the settings object is allocated (0x6dc8 B) and stored at
  **`[adapter+0x49B0]`** by both callers — the lead's dest-pointer offset, verbatim, in our
  binary.
