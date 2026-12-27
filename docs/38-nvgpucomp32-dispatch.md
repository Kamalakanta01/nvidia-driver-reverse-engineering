# `nvgpucomp32.dll` — the x86 compiler's dispatch, and a 10th service (`PROFAGGR`)

Date: 2026-12-13. Closes doc 25 §3's `nvgpucomp*` line for the 32-bit build (doc 31 covered the
x64 build). Also extends doc 31: the x86 compiler exposes **one service the x64 build does not**.

## 1. The build and its exports

`nvgpucomp32.dll` — x86 (32-bit), 89 MB. Three exports:

| export | RVA | what it is |
|---|---|---|
| `___jit_debug_register_code@0` | `0xfa780` | 1-instruction `ret 0` stub; the real JIT-register body follows at `0xfa790` (standard gdb `__jit_debug` hook) |
| `__jit_debug_descriptor` | `0x55a5c48` | the JIT descriptor **data** object |
| `nvGetCompilerInterface` | `0xfb410` | the service dispatch |

`nvGetCompilerInterface` opens with the same null-argument guard as the x64 build
(`test edx,edx` on the 4th stack argument; `lea eax,[edx+3]` = return 3), then the dispatch body
runs from `0xfb426` for **811 instructions**.

## 2. The same nine ASCII tags, split into dword pairs — plus a tenth

x86 has no 64-bit `cmp` immediate, so each 8-byte ASCII tag is compared as **two 32-bit halves**:
`cmp ecx, <last4>` then `cmp eax, <first4>`. Example, verbatim:

```asm
0x100fb42c: cmp ecx, 0x534d434c     ; "SMCL"
0x100fb434: cmp eax, 0x4f434741     ; "OCGA"
```

The full chain, in this build's order:

| # | tag | success path |
|---|---|---|
| 1 | `OCGASMCL` | `mov [edx], 0x1544d000` |
| 2 | `LLVMAPIS` | `mov [edx], 0x1544d030` |
| 3 | `NVVMCOMP` | `push edx; call 0x11769080` |
| 4 | `IFINALIZ` | `push edx; call 0x11772ef0` |
| 5 | `GLSPIRVC` | `mov [edx], 0x1544d114` |
| 6 | `HOSTTILE` | `mov [edx], 0x1544d148` |
| 7 | `DXILCOMP` | `push edx; call 0x1013aa60` |
| 8 | `LIBNVVMC` | `mov [edx], 0x1544d15c` |
| 9 | `NGPUCNTL` | `mov [edx], 0x1544d198` |
| 10 | **`PROFAGGR`** | `push edx; call 0x1013e600` (+ a 69-instruction body) |

So the x86 compiler **has every service the x64 build has, plus `PROFAGGR`** — a profiling
aggregator that appears in neither the Linux nine-tag table (doc 13) nor the x64 dispatch (doc 31).
Ordering also differs from x64: `DXILCOMP` sits before `LIBNVVMC` here.

`PROFAGGR` is not a stub: its block is 69 instructions with a real prologue
(`push ebx/esi/edi; mov esi,ecx; mov ecx,[ebp+8]; mov edi,[esi]`) before calling `0x1013e600`.

## 3. Two handler shapes

- **Descriptor write** (6 services): `mov dword ptr [edx], 0x1544d0xx` puts a **service descriptor
  pointer** into the caller's out-parameter. The six land in one page — `0x1544d000`, `0x1544d030`,
  `0x1544d114`, `0x1544d148`, `0x1544d15c`, `0x1544d198` — i.e. a contiguous descriptor table,
  the same idea as the ARM64 `&svcTable[i]` handles in doc 34.
- **Direct call** (4 services): `push edx; call <code>` — `0x11769080` (NVVMCOMP), `0x11772ef0`
  (IFINALIZ), `0x1013aa60` (DXILCOMP), `0x1013e600` (PROFAGGR).

Rejection: `mov eax, 2; ret 0x10` (status 2) — distinct from the null-argument status 3.

## 4. Build-id checks — the doc 31 constants, plus a 128-bit variant

The tag compare is followed by a build-id compare on the caller's structure. All four constants
doc 31 found in the x64 and CUDA-terminal code appear here too, again as dword pairs:

```
0xa176356e79adb75    (0xa176356 / 0xe79adb75)
0xabb785a8dec55990   (0xabb785a8 / 0xdec55990)
0xebebd8da95f2c2c8   (0xebebd8da / 0x95f2c2c8)
0x700e176c97b7652a   (0x700e176c / 0x97b7652a)
```

Two services use a **128-bit** check instead:

```
NGPUCNTL:  0x1849001b_5f2e9ccf_c452d5c5_727a170e   (compared as 4 dwords)
PROFAGGR:  0xe33c5d24_9833718a_1a27767f_865e00ce
```

This is the **fourth independent occurrence** of the same 64-bit build-id family (x64 compiler
entry, CUDA terminal emitter, ARM64 gates, and now the x86 compiler) and the first 128-bit one —
consistent with doc 31's conclusion that the driver-stack components are version-locked to a common
build identifier.

## 5. Limits

- The descriptor page `0x1544d0xx` was not walked — those are the per-service function tables the
  caller receives, and their interiors are the service implementations (the same "25–116 MB of
  closed code" boundary).
- `PROFAGGR`'s 69-instruction body was read at prologue level only.
- `___jit_debug_register_code@0`'s real body (`0xfa790`) was not walked; it is the standard
  gdb JIT-interface hook.
## CORRECTION (2026-12-13, doc 42) — §2's last paragraph and §5 limit

§2 described `PROFAGGR`'s block as "69 instructions with a real prologue (`push ebx/esi/edi; mov
esi,ecx; mov ecx,[ebp+8]; mov edi,[esi]`) before calling `0x1013e600`". Capstone disassembly shows
that block does not exist: the dispatch-side gate is a direct `push edx; call 0x13e600`
(`0xfb722`), and the callee is a 12-instruction allocator wrapper (`push 4; call 0x29c391`) that
stores the address of a 6-entry static descriptor at RVA `0x38f2000`. The six bodies are walked in
doc 42: two 51-insn constructors, a 36-insn teardown, a 4-insn `(end−begin)>>5` count, a 16-insn
reset, and a 9-insn reciprocal-multiply accessor — a vector-like profiling aggregator over 32-byte
records. §5's "read at prologue level only" limit is closed; the descriptor page `0x1544d0xx`
limit stands.

## CORRECTION 2 (2026-12-13, doc 46) — x64 has PROFAGGR too; x64 is the superset

§2's framing ("x86 has every service the x64 build has, plus PROFAGGR"; "DXILCOMP sits before
LIBNVVMC here [unlike x64]") is wrong. A recount of `nvgpucomp64` (doc 46 §1) shows **11 tags**
including PROFAGGR and RTCORECP, with DXILCOMP in the same position. So: x64 = 11 (superset),
x86 = 10 (missing only RTCORECP). This doc's x86-internal enumeration (10 tags, dword-pair
compares, 128-bit checks, descriptor page) is unaffected. **`PROFAGGR` is not x86-only.**

## Verification-round note (2026-12-27)
- The correction block mixes notations: §2 uses absolute VAs (base 0x10000000, e.g. `0x1013e600`)
  while the correction uses RVAs (`0x13e600`, `0x29c391`) alongside "RVA 0x38f2000". The
  correction's "16-insn reset" for slot [4] is stale — doc 43 corrects slot [4] to a deleting
  destructor.
