# Miniport and nvpcf interiors — no NDIS exists; nvpcf is a KMDF driver with exactly 3 IOCTLs

Date: 2026-12-13. Closes doc 06 §6 rows ④⑤ (miniport/NDIS interiors, nvpcf body). Two agent
sweeps (A: miniport family, B: nvpcf) + main-agent verification of every load-bearing claim
(NDIS/NETIO import sweep, nvpcf `pacibsp` byte counts, `EvtIoDeviceControl` IOCTL compares —
all re-run independently).

## 1. There is no NDIS miniport in this package [High]

Import sweep over the kernel set: the **only** network-ish import is
`nvlddmkm.sys → NETIO.SYS` (`NmrRegisterProvider`, `NmrProviderDetachClientComplete`,
`NmrWaitForProviderDeregisterComplete`, `NmrDeregisterProvider`) — an **NMR provider**
(inspect/filter registration), not an NDIS miniport. No `NDIS.SYS` import exists in any
`.sys`; no NDIS INF entries. Doc 06 row ④'s "NDIS" half is closed negatively: the surface
does not exist to walk. (Main-agent re-verification: NETIO.SYS hit reproduced exactly.)

## 2. The seven .sys files and their shapes [High]

| file | size | arch | shape |
|---|---|---|---|
| `nvlddmkm.sys` | 103,534,312 | ARM64 | KMD (docs 01/04); entry chains to 3 table installers (§4) |
| `nvhda64a.sys` | 144,616 | ARM64 | PORTCLS audio miniport; `PcInitializeAdapterDriver` |
| `nvvad32v/64v/64a.sys` | 55–64 KB | x86/x64/ARM64 | PORTCLS virtual-audio; identical import set ×3 |
| `nvpcf.sys` | 315,112 | ARM64 | KMDF platform driver (§3) |
| `FrameViewKMD.sys` | 29,808 | ARM64 | KMDF stub device + worker thread |

All subsystem=kernel; user companions are subsystem-2 DLLs (`HDAudioExt.dll`,
`nvaudcap*.dll`). `nvhda64a` installs `MajorFunction[27]=PnP→0x140014530`,
`[14]=DEVICE_CONTROL→0x140014050`, `[2]=CLOSE→same`, `DriverUnload=0x1400148f0` after
`PcInitializeAdapterDriver(…, AddDevice=0x140014000)`; its handler gates CREATE/CLOSE on
device names `\audioprotection` / `\audioparameters` and forwards IOCTLs
(`0x268804/08/0c`, `0x8de0004`, range `0x264800..0x26480c`) to the miniport vtable or
`PcDispatchIrp`. NvVAD (all 3 arches): same 8 `portcls.sys` imports, handler does an
open-count gate (<2 else `0xc0000001`) and forwards 5 IOCTL codes to vtable slots; ETW
`perfCount` string present; **no registry imports** (PORTCLS object only).

## 3. nvpcf.sys beyond DriverEntry (agent B; IOCTL compares main-agent verified)

KMDF driver; **no `MajorFunction[]` table is written** (global scan for code-pointer stores
to a DriverObject base in the MajorFunction range: none). `DriverEntry 0x140038f98` chains
only `DriverUnload` (wrapper `0x140039100` → saved original via fothk `0x14003c010`).
Registration: `sub_140002798` builds `WDF_DRIVER_CONFIG` (Size `0x20`, `EvtDriverDeviceAdd =
0x140005650`) and calls WDF (table offset `0x3a0`). Device-add builds PnP/power callback
structs (`0x90` B: `0x140009a10/0x14000a010/0x14000a0d0/0x140009bd0`), IO queue (`0x60` B:
`EvtIoDefault=0x140008960`, **`EvtIoDeviceControl=0x1400078b0`**), maps MMIO
(`MmMapIoSpace(0x1C238000, 0x814, 0)`), and creates 3 device interfaces
(GUIDs `e8695f63-…`, `29d92575-…`, `3b96f4f2-…`).

**`EvtIoDeviceControl` implements exactly 3 user IOCTLs** (main-agent verified at
`0x1400079c8`: `cmp w20,#0x320,lsl#12`; `movk w9,#0x32,lsl#16` +4/+8):

| code | handler | gating |
|---|---|---|
| `0x00320000` | `0x140008528` | state gate + **admin token** (`PsReferenceImpersonationToken`/`SeTokenIsAdmin` @`0x1400087cc–824`) |
| `0x00320004` | `0x140007a74` | state gate (`g_140044b0c==2` + rundown) |
| `0x00320008` | fallthrough `0x140007a00` | state gate |

`CTL_CODE(0x32, func 0/1/2, METHOD_BUFFERED, FILE_ANY_ACCESS)`; anything else completes
`STATUS_INVALID_DEVICE_REQUEST` (`0xC0000010`). `EvtIoDefault` completes
`STATUS_NOT_IMPLEMENTED`. Outbound: `_DSM` packet (`"AeiC_DSM"` + GUID
`36b49710-2483-11e7-9598-0800200c9a66`, IOCTL `0x0032C004`) to a lower ACPI device, and an
opaque admin-device call (`\Device\NvAdminDevice`, IOCTL `0x08DE0008`, 0xC8C-byte buffers —
the KMD creates that device; nvpcf only opens it). Internal service `0x140001580` accepts
5 codes (`0x01000201/203/204`, `0x01000901`, `0x01000a01`) from 13 internal call sites,
**zero** from `EvtIoDeviceControl`. Platform power policy is **registry-driven** (reader
`0x14000aa88`, `ZwOpenKey(0x000F003F)`): `pcfKeyDcSystemPowerLimits1x`, `pcfKeyDcTppLimit1x`,
`pcfKeyThermalZone1x`, `pcfKeyCpuControl1x`, `pcfKeySupportedFuncs`, `pcfKeyConfigVersion`, …
Actuation primitives exist (`MmMapIoSpace`, `HalSetBusDataByOffset` callers) but **no
CTGP/`ctgpOffsetmW`/`0x2080xxxx` constants anywhere in the binary** (0-hit censuses) — any
power actuation must hide in the opaque `0x08DE0008` payload or RM-common callees.

**Correction to doc 12**: §1 called `sub_140039240`/`sub_140039148` "literally `return 0`…
stub-level". Byte evidence (main-agent): both start `pacibsp`, 104 and 59 insns to `ret` —
standard KMDF bind stubs returning status, *not* empty stubs. Zword pseudocode's `return 0`
carried its own "cached, unauthenticated" note. Doc 12's "plain WDM init" framing also falls:
inbound dispatch is KMDF's, substantive work is reached via callbacks.

## 4. `nvlddmkm.sys` entry neighbourhood [High facts, Low labels]

Entry `0x146358e00` (12 insns) → `0x14635c450` → DriverEntry `0x146358070` (doc 01's 3,452 B,
walk capped). Three installers called at `0x1463583dc/e4/ec`:
`0x14635b6e8` writes ~28-slot tables at `[0x14152be80+#0x68..#0x148]` (base is a `.data`
global — **cannot be a `DRIVER_OBJECT`**; field semantics unresolved, most plausibly internal
DDI dispatch structs); `0x14635a610` writes `[x0+#8..#0x1e0]` from arg base; `0x14635c0f0`
checks magic `0xd0a7000d` and builds a stack config. This neither confirms nor refutes doc 01's
universal-handler install nor doc 04's `DAT_141563db8` negative search (no writes to that
address found).

**Scope correction recorded**: doc 01's "all MajorFunction[1..27] = `FUN_141b05bb0`" is
*not* sustained as a `DRIVER_OBJECT` statement by these tables (one base is a `.data` global);
doc 04's scoped negative stands unrefuted. Both readings recorded; semantics Low.

## 5. What this changes

- Doc 06 rows ④⑤ closed: ④ NDIS does not exist (negative proven); miniport interiors walked
  (PORTCLS gates, IOCTL forwarding, power imports). ⑤ nvpcf expanded to dispatch/IOCTL depth:
  3 user IOCTLs, admin+state gated; remainder = opaque `0x08DE0008` payload + RM-common callees.
- Doc 12 §1 corrected (KMDF, not WDM; stubs are bind stubs, not `return 0`).
- No new laptop lever: everything here is Windows-only; registry `pcfKey*` values have unknown
  units/envelopes — **do not set blind** (doc 46 §2.2's caution extends).

## 6. Limits

- Linear-to-first-ret walks (350-insn cap): multi-ret functions truncated; ctor bodies and
  FrameView worker loop beyond first ret not walked; PAGErGEN (71.7 MB section) untouched.
- WDF API names inferred from signatures/table offsets (no `wdffuncenum.h` locally) — Medium.
- `.pdata` decodes garbled on ARM64 (packed unwind); boundaries from `bl` targets instead.
- `0x08DE0008` payload semantics and `_DSM` target identity not decoded.
- No live Windows system — no runtime confirmation.

Doc 06 §6: 32 ✅ / 0 ⚠️.
