# `PROFAGGR` walked — a vector-like profiling aggregator behind a 12-insn allocator wrapper

Date: 2026-12-13. Closes doc 38 §5's limit *"PROFAGGR's 69-instruction body was read at prologue
level only"* — and corrects the shape of that claim. Capstone disassembly of `nvgpucomp32.dll`
(93,335,984 B), entry `nvGetCompilerInterface` RVA `0xfb410`, image base `0x10000000`.

## 1. The dispatch-side block (found via the 128-bit constant)

Doc 38 §4 recorded `PROFAGGR`'s 128-bit build-id `0xe33c5d24_9833718a_1a27767f_865e00ce`. Locating
those four dwords as little-endian immediates in the file puts them at RVAs `0xfb6f1`/`0xfb6fe`/
`0xfb70b`/`0xfb718` — inside the dispatcher, right after the tag compares. The block in full:

```asm
0x000fb6dd: cmp ecx, 0x41474752        ; "RGGA" (tag tail, compared first)
0x000fb6e5: cmp eax, 0x50524f46        ; "PROF"
0x000fb6ec: mov eax, dword ptr [ebp + 0x10]
0x000fb6ef: cmp dword ptr [eax],    0xe33c5d24
0x000fb6f5: jne 0xfb479                ; reject path (status 2)
0x000fb6fb: cmp dword ptr [eax + 4], 0x9833718a
0x000fb708: cmp dword ptr [eax + 8], 0x1a27767f
0x000fb715: cmp dword ptr [eax + 0xc], 0x865e00ce
0x000fb71c: jne 0xfb479
0x000fb722: push edx
0x000fb723: call 0x13e600              ; RVA 0x13e600
0x000fb728: xor eax, eax               ; success = 0
0x000fb72c: pop ebp / ret 0x10
```

Note the *shape* differs from the other 128-bit service: `NGPUCNTL` (immediately above,
`0xfb680`) loads the build-id via `movups` from `[ebp+0x10]` into xmm0 and compares dwords from the
stack slots `[ebp−0xc..−4]`; `PROFAGGR` compares directly against `[eax]`, `[eax+4]`, `[eax+8]`,
`[eax+0xc]`. Same constant family, different codegen.

## 2. Correction to doc 38 — there is no 69-instruction block with that prologue

Doc 38 §2 said: *"`PROFAGGR` is not a stub: its block is 69 instructions with a real prologue
(`push ebx/esi/edi; mov esi,ecx; mov ecx,[ebp+8]; mov edi,[esi]`) before calling `0x1013e600`."*

That does not match the bytes. What actually exists:

- the dispatch block above (direct `push edx; call`, no prologue);
- the callee at RVA `0x13e600` — **12 instructions to `ret 4`**;
- the 6-entry descriptor the callee points at (below).

The Ghidra reading in doc 38 evidently merged the callee with its neighbour (the function at
`0x13e630` begins `push ebp; mov ebp,esp; sub esp,8; push esi; …`, a `thiscall`-style body calling
`0x13dc10`). Doc 38's description of the *prologue* is retracted; the service's existence, position
in the chain (10th), and its 128-bit build-id are unaffected.

## 3. The callee (`0x13e600`, 12 insns) — allocator wrapper

```asm
0x13e600: push ebp; mov ebp, esp
0x13e603: push 4                 ; element size = 4 bytes
0x13e605: call 0x29c391          ; allocator (std::allocator glue; also called below)
0x13e60a: add esp, 4
0x13e60d: test eax, eax
0x13e60f: je   0x13e620          ; allocation failed -> NULL out-param
0x13e611: mov ecx, dword ptr [ebp + 8]
0x13e614: mov dword ptr [eax], 0x138f2000   ; VA -> RVA 0x38f2000 (.rdata)
0x13e61a: mov dword ptr [ecx], eax          ; *out = heap cell
0x13e61c: pop ebp; ret 4
0x13e620: mov eax, dword ptr [ebp + 8]; mov dword ptr [eax], 0; pop ebp; ret 4
```

So `PROFAGGR` returns, like `NVVMCOMP`/`IFINALIZ`/`DXILCOMP`, by *call* rather than descriptor-write
— but here the call is just "allocate 4 bytes and store the address of the static descriptor
`RVA 0x38f2000`". The caller ends up with a heap pointer whose target is the descriptor pointer.

## 4. The descriptor (`RVA 0x38f2000`, `.rdata`) — 6 entries

| slot | RVA | shape (insns to first `ret`) | first instructions / calls |
|---|---|---|---|
| [0] | `0x13e050` | 51 | `push esi; push 0x44; call 0x29c391` ×2, then `call 0x108cb0` |
| [1] | `0x13e160` | 51 | identical shape to [0] (`push esi; push 0x44; call 0x29c391` ×2, `call 0x108cb0`) |
| [2] | `0x13e9c0` | 36 (`ret 4`) | `mov esi,ecx; mov eax,[esi+4]; test eax,eax` … `call 0x29c3c1` ×2 |
| [3] | `0x140400` | 4 | `mov eax,[ecx+8]; sub eax,[ecx+4]; sar eax,5; ret` |
| [4] | `0x13ea30` | 16 (`ret 4`) | `lea ecx,[esi+4]; call 0x13df60` … `call 0x29c3c1` |
| [5] | `0x140800` | 9 | `mov edx,[ecx+8]; mov eax,0x66666667; sub edx,[ecx+4]; imul edx; sar edx,4; …` |

Slots [6]–[10] are zero; what follows at [11] (`0x41f00000`, `1`, `2`, `3`, `5`, …) belongs to the
next structure, not this table. The bodies are `thiscall` (object in `ecx`), consistent with a C++
class whose vtable-less interface is handed out as a raw function table — the same pattern as the
Linux service tables (docs 13/15) and the ARM64 service records (doc 34).

## 5. What it is

A **container**: fields at `[ecx+4]` (begin) and `[ecx+8]` (end):

- slot [3]: `(end − begin) >> 5` — element count for **32-byte elements**;
- slot [5]: `(end − begin) · 0x66666667 >> 36` (via `imul` + `sar 4`) — the multiply-by-reciprocal
  idiom for division by 5, i.e. a count over a different stride (or a growth factor); recorded as
  observed, semantics not separately proven;
- slots [0]/[1]: two near-identical constructors allocating `0x44`-byte objects;
- slot [2]: frees both owned buffers via `0x29c3c1` (the allocator's deallocation sibling);
- slot [4]: resets via `0x13df60` + `0x29c3c1`.

That is a profiling-profile **aggregator**: a growable array of 32-byte records with construct/reset/
count operations — handed to the caller as a 6-function table. It is *not* a stub, but it is also not
the 69-instruction monolith doc 38 described; the heavy lifting (whatever fills the records) lives
behind the constructors' callees (`0x108cb0`, `0x13df60`), which were not walked.

## 6. Limits

- Constructors' callees `0x108cb0` and reset helper `0x13df60` not walked; record layout (32 B)
  inferred from the `sar 5` stride only.
- Slot [5]'s exact meaning (division-by-5 idiom) is codegen identification, not a proven semantic.
- The `0x138f2000` write is an absolute VA — the DLL is not ASLR-relocated at load (the descriptor
  write would break under a relocated base; this is an observed property, not a recommendation).

## CORRECTION (2026-12-13, doc 43) — §5/§6

§5 called slot [4] a "reset" and §6 assumed 32-byte records throughout. Doc 43 walks the callees:
`0x13df60` is shrink-to-fit (magic `/40`), slot [4] is a deleting destructor, and the descriptor
mixes two strides — 32-byte records (slots [2]/[3], capacity mask `&~0x1f`, `>>5` count) and
40-byte records (slot [5] count + shrink). `0x108cb0` is MSVC vector reserve for a dword-vector at
constructor-object `+0x10`. The 0x44-byte constructor object is fully laid out in doc 43 §3
(vtable, float 1.0 @+4, self-linked sentinel @+8, dword-vector @+0x10, scalars 7/8 @+0x1c/+0x20,
MSVC SSO string @+0x28). §6's limits prose is superseded accordingly; record *fields* remain open.
