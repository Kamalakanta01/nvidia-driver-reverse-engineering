# The Windows compiler's tag dispatch — found, enumerated, and compared

Date: 2026-12-10. Closes the doc 26/27 item "nvgpucomp64's tag dispatch bounded at 1,441
instructions with no tag compare found".

**Correction first:** the 1,441-instruction walk was invalid — the script lacked a `ret` break, so
capstone walked straight past the function end and into following code. `nvGetCompilerInterface`
(RVA `0x165b50`) is a 6-instruction prologue followed by the tag dispatch, and the tag compares
are there in plain sight.

## 1. The entry, decoded

```asm
sub  rsp, 0x38
test r8, r8
jne  0x180165b63            ; r8 = the out-parameter (must be non-null)
mov  eax, 3                 ; status 3 = NV_ERR_INVALID_ARGUMENT
add  rsp, 0x38
ret
0x180165b63:  movabs rax, 0x4f434741534d434c   ; "OCGASMCL"
              cmp   rcx, rax
              jne   0x180165bba                ; rcx = the service tag
              movups xmm0, [rdx]                ; rdx = the build-info structure
              movabs rcx, 0xa176356e79adb75     ; build id
              movq  rax, xmm0
              cmp   rax, rcx
              jne   0x180165bb0                ; reject on mismatch
```

## 2. The full tag list, in order — and it matches Linux, with one platform swap

| # | tag | Linux (doc 13) | Windows (`nvgpucomp64`) |
|---|---|---|---|
| 1 | `OCGASMCL` | ✓ | ✓ |
| 2 | `LLVMAPIS` | ✓ | ✓ |
| 3 | `NVVMCOMP` | ✓ | ✓ |
| 4 | `IFINALIZ` | ✓ | ✓ |
| 5 | `GLSPIRVC` | ✓ | ✓ |
| 6 | `HOSTTILE` | ✓ | ✓ |
| 7 | `LIBNVVMC` | ✓ | ✓ |
| 8 | `NGPUCNTL` | ✓ | ✓ |
| 9 | `RTCORECP` (RT-core compile) | ✓ | **`DXILCOMP`** (DirectX IL compile) |

So the Windows shader compiler exposes the same eight services and swaps the ninth for the
DirectX compiler — exactly what the platform split (doc 25's WOW64/x64/x86 inventory) implies.

## 3. The shared build-id constants (new cross-component finding)

Four 8-byte constants appear inside this entry's build check:

```
0xa176356e79adb75    0xabb785a8dec55990    0xebebd8da95f2c2c8    0x700e176c97b7652a
```

**These are the same constants that appear in `nvcuda64.dll`'s terminal region** (doc 22/27:
`movabs $0xa176356e79adb75` and siblings inside the error-emitter's build check) — so the shader
compiler and the CUDA driver **check a common build/ABI identifier family**, i.e. the
driver-stack components are version-locked to each other. (The export gates use a separate
constant `0x321cba00`; the `0xa176356e79adb75` family appears in the deeper build checks.)

That is a third independent occurrence of the same constants (compiler entry, CUDA terminal
emitter, and the earlier ARM64 gates) — consistent with driver-stack version cohesion.

## 4. Limits

- Only the entry's compares were walked; each service's handler body (behind the tag) wasn't.
- The build-id constants are observed as compared values; their formal meaning (build id vs ABI
  cookie) is inferred from their repeated cross-component appearance.
## CORRECTION (2026-12-13, doc 46) — the tag count is 11, not 9

A main-agent movabs recount of the dispatch at RVA `0x165b50` finds **11 tags**, in order:
OCGASMCL, LLVMAPIS, NVVMCOMP, IFINALIZ, GLSPIRVC, HOSTTILE, **DXILCOMP** (`0x165d00`),
LIBNVVMC, NGPUCNTL, **PROFAGGR** (`0x165dd5`, 128-bit check, `call 0x1801b44d0`),
**RTCORECP** (`0x165e1a`). The original walk stopped at the first new tag (DXILCOMP) and
described it as swapped for RTCORECP with a different order — both wrong. The build-id
constants and the entry shape in this doc are unaffected. Doc 38's comparison section falls
with this one (see its correction).

## Verification-round notes (2026-12-27)
- §3's "same constants … in `nvcuda64.dll`'s terminal region (doc 22/27)" is not supported: docs
  22/23/27 do not record those constants anywhere (grep-verified). The solid occurrences are the
  compiler-family ones — docs 13 (Linux gpucomp), 31 (this doc), 38 (x86 gpucomp). The "third
  independent occurrence" / "version-locked" conclusions are downgraded to the compiler family
  accordingly; doc 38 §4's "fourth occurrence" inherits this caveat.
- §1's "status 3 = NV_ERR_INVALID_ARGUMENT": in the audit's own 595 source (`nvstatuscodes.h`),
  `NV_ERR_INVALID_ARGUMENT = 0x1F` (31) and `NV_ERR_INVALID_STATE = 0x40`; raw UMD return 3 is not
  an `NV_ERR_*` code. Read it as "status 3 (the interface's own code)" unless a private enum is
  evidenced.
