# Encoder registry key traced — `HKLM\<adapter device path>`, one open for all values

Date: 2026-12-13. Closes doc 46 §2.1's open item (*"key path UNRECOVERED (preceding open has no
literal — wrapper/dynamic)"*). Target: `nvwgf2umax.dll` (ARM64, image base `0x180000000`), the
`NvEncDisableTDR` query site at `0x181023478` (doc 46 §2.1, agent 2).

## 1. The query site, decoded

```asm
0x181023454: adrp x8, #0x1818bb000
0x181023458: add  x1, x8, #0xb30        ; x1 = 0x1818bbb30 = L"NvEncDisableTDR" (arg2)
0x18102345c: adrp x8, #0x181939000
0x181023460: ldr  x8, [x8, #0xa0]       ; RegQueryValueExW slot (0x1819390a0)
0x181023464: ldr  x0, [sp, #0x38]       ; hKey ← stack slot (set by the open, §2)
0x181023468: add  x5, sp, #4            ; lpcbData
0x18102346c: mov  x4, sp                ; lpData
0x181023470: add  x3, sp, #0x18         ; lpType
0x181023474: mov  x2, #0                ; lpReserved
0x181023478: blr  x8                    ; RegQueryValueExW(hKey, L"NvEncDisableTDR", 0, &type, buf, &size)
```

`x1` resolves to the UTF-16 string at RVA `0x18bbb30` — verified byte-identical.

## 2. The open (same function, `0x1810229a0`)

Walking back to the function start (previous `ret` at `0x181022998`):

```asm
0x1810229c8: str xzr, [sp, #0x38]              ; phkResult = NULL
0x1810229cc: mov x0, x1                        ; x1 = caller's path argument
... helper 0x1812d6278(path, L"\\REGISTRY\\MACHINE\\", 0x12)   ; prefix compare (18 chars)
0x1810229f4: csel x1, x25, x8, ne              ; starts with prefix? use path+0x24 (skip 18 WCHARs) : path
0x1810229fc: add x0, x22, #0x1e8               ; dest buffer = obj+0x131e8, size 0x103
0x181022a00: bl  #0x1812c1fd8                  ; copy chosen path into buffer
...
0x181022a2c: adrp x8, #0x181939000
0x181022a30: ldr  x8, [x8, #0xa8]              ; RegOpenKeyExW slot (0x1819390a8)
0x181022a34: add  x4, sp, #0x38                ; phkResult
0x181022a38: mov  w3, #0x19
0x181022a3c: movk w3, #2, lsl #16              ; samDesired = 0x20019
0x181022a40: mov  w2, #0                       ; ulOptions = 0
0x181022a44: add  x1, x22, #0x1e8              ; lpSubKey = obj+0x131e8 buffer
0x181022a48: ldr  x0, #0x1810247c8             ; literal pool: 0xffffffff80000002
0x181022a4c: blr  x8                           ; RegOpenKeyExW(HKLM, subkey, 0, 0x20019, &hKey)
```

The literal pool at `0x1810247c8` contains `0xffffffff80000002` — sign-extended
`HKEY_LOCAL_MACHINE` (0x80000002). `samDesired = 0x20019` (KEY_QUERY_VALUE | KEY_ENUMERATE_SUB_KEYS
| STANDARD_RIGHTS_READ class bits).

**One open serves every value in the function**: the long query chain (`VideoControl3`,
`VideoGPFifoControl`, `DecodeCtl`, `EncodeCtl`, `NvEncLLEnable`,
`NvEncLLPriorityThreshold`, `NvEncDisableTDR`, …) all do `ldr x0,[sp,#0x38]` — the same `hKey`.

## 3. Where the subkey comes from (one caller)

The function has exactly **one** caller in the binary (`bl` census over `.text`):
`0x181021c7c`, which does `mov x8,#0xb760; add x1,x21,x8; mov x0,x19; bl`. There
`x21 = x1` of *its* caller (`mov x21,x1` at `0x181021518`) — a passed-in adapter/device object,
and the subkey buffer is its field at **+0xb760**. The path argument to the query function is
therefore **runtime data**: a device/adapter registry path supplied by the DDI caller, with an
optional `\REGISTRY\MACHINE\` NT-prefix that the open strips (18 WCHARs = 0x24 bytes) before
copying into the open buffer. `HKLM` + that path is the complete static answer; the final
component (e.g. a `Control\Class\{...}\000x`-style device key) is data, not code, and no literal
in either function names it.

## 4. What this changes

- Doc 46 §2.1's "key path UNRECOVERED (wrapper/dynamic)" → **recovered to**: root `HKLM`
  (literal-proven), subkey = caller-supplied adapter path at struct `+0xb760`, `\REGISTRY\MACHINE\`
  prefix stripped if present, single open (`0x20019` access) reused for all ~15 encoder values.
  The values in doc 46 §2.1 (`NvEncDisableTDR`, `NvencPreemptionYieldTimeInUS`, `NvEncLLEnable`,
  `NvEncLLPriorityThreshold`, `VideoGPFifoControl`, `VideoPpe*`, `VideoOFAHW*`, `DecodeCtl`,
  `EncodeCtl`, `VideoLoggerControl`, `TraceLevel`) are all read from **that one key**.
- Practical consequence: these are per-adapter-instance values under the device's registry key —
  setting them requires the device path (enumerable live via `HKLM\SYSTEM\CurrentControlSet\Control\Class`
  or the DDI), not a single fixed `SOFTWARE\NVIDIA…` location. **Do not set them blind** (doc 46's
  risk column stands; semantics still unknown).
- The same single-open pattern presumably serves `nvd3dumax`/`nvwgf2umaxec`/`nvd3dumaxec`
  (agent 2 found the identical value set there) — verified here only for `nvwgf2umax`.

## 5. Limits

- The device-path *contents* (which adapter key on a given machine) are runtime data by
  construction; the static chain ends at the caller-supplied struct field `+0xb760`.
- Twin binaries (`nvd3dumax`, `*ec`) were not re-walked; identical value sets were agent-2's
  finding, presumed same open mechanism (Medium).
- `TdrLevel`'s key (§46) is a *different* key (`…\Control\GraphicsDrivers`, OS-level) — not
  confused with this adapter key.
- No registry value was written or read live (read-only remit).

Correction appended to doc 46 §2.1 via doc 06 round entry. Doc 06 §6: 32 ✅ / 0 ⚠️.

## ADDENDUM (2026-12-13, doc 49) — §5 twin presumption proven

`nvd3dumax.dll`'s encoder open is walked in doc 49 §1: byte-identical mechanism
(`RegOpenKeyExW` slot `0x181ca20b0`, HKLM literal `0xffffffff80000002` @`0x181a6c208`,
`samDesired 0x20019`, `phkResult=[sp+0x38]`, same guards). §5's "(Medium)" for the twins is
upgraded to High for `nvd3dumax`; EC twins remain by agent-2 set-identity.
