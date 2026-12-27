# `libnvidia-gpucomp.so` reads two environment knobs the audit had recorded as absent

Date: 2026-12-13. **This doc corrects doc 06's "compiler libs … zero env knobs" row and doc 07's
`libnvidia-gpucomp.so` line "(shader compiler — none)".**

## 1. Method

Streamed the x86-64 member out of the 620.85.02 `.run` (single zstd+tar stream, offset 160500) and
parsed it with pyelftools. Size check that closes the obvious trap: the tar member list contains
**two** files matching `*libnvidia-gpucomp.so*` (the x86-64 129,849,008 B and a `32/` 168,756,920 B
one), and `tar -xO` concatenates them — but member 1's ELF section table ends **exactly** at
129,849,008 (`e_shoff 0x7bd4ef0 + 31×64 = 0x7bd56b0`), so every address analyzed below is inside
the same library doc 07 recorded (129,849,008 B).

Env-var proof method: locate the string's RVA, then scan `.text` (81.7 MB) for rip-relative
references by matching the implied displacement, and resolve the callee through the PLT.

## 2. `NVOMEGA_KNOBS` — the compiler's knob channel

At `0x5150694`:

```asm
lea  rdi, [rip + 0x1d1dd57]   ; -> "NVOMEGA_KNOBS" (rva 0x6e6e3f2)
call 0x3c2c20                 ; PLT stub
mov  r15, rax ; test rax, rax ; je …
mov  rdi, rax ; call 0x3c2300 ; strlen
```

The callee resolves through the GOT: PLT stub `jmp [rip+0x76379ea]` → GOT slot `0x79fa610` →
`.rela.plt` symbol **`getenv`**. So this is a verified `getenv("NVOMEGA_KNOBS")`.

Its surrounding strings describe the mechanism in the library's own words:

```
Env(NVOMEGA_KNOBS)          <- the knob's source descriptor
NVVM option knobs           <- the knob group (appears twice)
Knobs file
Failed to read knobs file '%s': %s
Error while parsing NVVM options
```

So the shader compiler has a **knobs framework**: an `NVOMEGA_KNOBS` environment variable plus an
(optional) knobs *file*, both feeding the "NVVM option knobs" registry. `NVOMEGA` is the internal
name of the gpucomp/omega compiler — this is its documented-in-binary control channel.

## 3. `LIBNVVM_DISABLE_CONCURRENT_API`

At `0x3db794`:

```asm
lea   rdi, [rip + 0x4dd5a05]  ; -> "LIBNVVM_DISABLE_CONCURRENT_API" (rva 0x51b11a0)
call  0x3c2c20                ; the same getenv PLT slot
…
test  rax, rax
setne byte ptr [rip + 0x77fa721]   ; cache (getenv(...) != NULL) in a global flag
```

A one-shot static-init guard: if the variable is set, the library disables concurrent-API use. That
is the libnvvm "concurrent API" switch, now confirmed present in this build.

## 4. Compiler architecture coverage, read from its own enum names

The `NVVM_ARCH_*` enum strings span every shipped architecture — and one ahead of public ones:

```
KEPLER_3_0 3_2 3_5 3_7   MAXWELL_5_0 5_2 5_3   PASCAL_6_0 6_1 6_2   VOLTA_7_0 7_2
TURING_7_3 7_5           AMPERE_8_2 8_6 8_7 8_8   HOPPER_9_0
BLACKWELL_10_0 10_1 10_3 11_0 12_0 12_1
RUBIN_10_7               <- not a Blackwell variant; the next generation (sm_10.7)
```

Also present: `NVVM_DEBUG_INFO_{NONE,LINE_INFO,DWARF}` and `NVVM_VERTEX_MODE_{SINGLE,A,AB,B}`.
(The `AAM_*` and `NVVM_ARCH_*` strings are enum/symbol names, **not** environment variables.)

## 5. What this changes

| doc | said | corrected |
|---|---|---|
| doc 06 §6 row "Compiler libs (gpucomp 130 MB …)" | "swept — **zero env knobs**" | **two knobs**: `NVOMEGA_KNOBS`, `LIBNVVM_DISABLE_CONCURRENT_API` |
| doc 07 line 167 | `libnvidia-gpucomp.so.620.85.02 … (shader compiler — none)` | same two knobs |
| doc 13/15 "shared helpers `0x1240510`/`0x15a6480`/`0x480ebe0`/`0x4810000`/`0x141a870`" | unnamed | **LLVM internals**: `0x141a870` disassembles to LLVM diagnostics (`TypeSize::op…`, `EVT::getVectorNumElements()`, `llvm.icall.branch.funnel`); the library embeds LLVM with **6,208 `llvm.*` strings** and the full `NVVM_*` error enum |

## 6. Limits

- `NVOMEGA_KNOBS`'s value syntax was not recovered — only that it is read, length-checked and
  parsed as an option string. **Do not set it blindly**; a malformed value can break shader
  compilation ("Error while parsing NVVM options").
- The knobs-file path (what filename/location the "Knobs file" path resolves to) was not found in
  strings.
- Only this library was re-scanned; the other members of the package were not re-extracted.
- Doc 20's `0x15a6480`/`0x480ebe0`/`0x4810000` disassemble from inner labels rather than clean
  function starts — they are reachable from the table entries but their exact entry state is not
  independently verified.
## 7. Verified on the machine this audit runs on

The same check against the **installed** `libnvidia-gpucomp.so.595.112.07` (94,079,960 B,
`/usr/lib/x86_64-linux-gnu/`):

| knob | string RVA | `lea` site | call | PLT resolution |
|---|---|---|---|---|
| `NVOMEGA_KNOBS` | `0x4ee53e0` | `0x4162fc4` | `call 0x314bb0` | → GOT `0x58805d8` → **`getenv`** |
| `LIBNVVM_DISABLE_CONCURRENT_API` | `0x4244170` | `0x339104` | `call 0x314bb0` | → GOT `0x58805d8` → **`getenv`** |

(`0x314bb0`'s PLT stub was resolved through its GOT relocation to `getenv`; both sites call the same
slot.) So **both knobs are live on the installed 595.112.07 driver**, not just the 620 package. The
`RUBIN` architecture string is **absent** from 595 — the arch ladder gained it between 595 and 620,
which dates that enum's introduction.

## CORRECTIONS (2026-12-13, doc 46)

1. **§4 ladder**: `NVVM_ARCH_ADA_8_9` was omitted — the ladder has **27** entries, not 26.
2. **§7**: "the RUBIN string is absent from 595" understates it — the **entire plain-string
   `NVVM_ARCH_*` ladder** is absent from the installed 595 gpucomp (raw count 0 in both
   independent greps). §7's lea address `0x4162fc4` is the REX-less decode; the instruction
   starts at `0x4162fc3`, and ~0x31 B of stores sit between lea and call in both versions.
3. **§6 knobs-file limit — closed by doc 46 §2.3**: there is no fixed path. Sources chain
   env → caller options → registry slot 77 (`0x2d6f320`, empty by default → no file read).
   `NVOMEGA_KNOBS` grammar partially recovered from gpucomp's own help text.

## ADDENDUM (2026-12-13, doc 47) — §6 limits narrowed

§6 said "value syntax was not recovered — only that it is read". Doc 47 recovers the full
grammar/types from the help blob (RVA 0x5349cb8) and decodes the 527-entry descriptor format.
Valid knob *names* remain hash-bound (16-byte hash-like keys; MD5 rejected) — a proven limit.
The knobs-file path question is closed (doc 46 §2.3: runtime slot 77, no fixed path).

## Verification-round notes (2026-12-27)
- §6's "**Doc 20's** `0x15a6480`/`0x480ebe0`/`0x4810000` disassemble from inner labels": those are
  **doc 15's** gpucomp shared helpers (§5 of this doc cites them correctly); doc 20 records
  different helpers (`0x62a778`/`0x23b0e0`) and never mentions these three. Citation corrected in
  spirit.
- §7's "both knobs are **live** on the installed 595.112.07 driver": the evidence is static (string
  RVA + lea + call + PLT→getenv in the installed .so); nothing was run. Restate as "both knobs'
  getenv sites are present in the installed 595.112.07 binary".
