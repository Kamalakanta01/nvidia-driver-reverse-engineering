# `PROFAGGR`'s callees walked — reserve, shrink, and two strides (32 and 40)

Date: 2026-12-13. Closes doc 42 §6's limits (*"Constructors' callees `0x108cb0` and reset helper
`0x13df60` not walked; record layout (32 B) inferred from the `sar 5` stride only"*). Capstone
disassembly, `nvgpucomp32.dll`.

## 1. `0x108cb0` (83 insns to `ret 8`) — vector reserve/grow, dword elements

```asm
0x108cb0: push ebp; mov ebp, esp; sub esp, 8
0x108cb6: mov eax, ecx                       ; this = vector object
0x108cbb: mov ebx, dword ptr [eax + 4]       ; end
0x108cc0: mov edx, dword ptr [eax]           ; begin
0x108cc2: sub esi, edx                       ; bytes
0x108cc9: sar ecx, 2                         ; count = bytes / 4
0x108cd2: cmp ecx, edi                       ; requested count (arg2)
0x108cd4: jae done
0x108cda: cmp edi, 0x3fffffff                ; overflow guard
0x108ce6: shl edi, 2                         ; bytes
0x108ce9: cmp edi, 0x1000
0x108cef: jb  small                          ; <4 KiB: plain alloc
0x108cf1: lea eax, [edi + 0x23]              ; ≥4 KiB: rounding + footer (aligned-alloc idiom)
…        call 0x29c391 (alloc) ×2, copy, call 0x29c3c1 (free old) at 0x108d60
0x108d92: ret 8
```

A textbook MSVC `std::vector` `_Xlen`/`_Ucopy` reserve: element size **4 bytes**, max count
`0x3fffffff`, large allocations rounded with a `+0x23` footer (the `esi − edx` back-pointer check
seen in `0x13df60` below). Called by both constructors with `this = obj+0x10`, requested count
`0x10`, and the sentinel pointer as third argument.

## 2. `0x13df60` (35 insns) — shrink-to-fit, 40-byte elements

```asm
0x13df64: mov esi, dword ptr [edi]           ; begin (edi = this)
0x13df6a: mov ecx, dword ptr [edi + 8]       ; end_of_storage
0x13df72: sub ecx, esi                       ; capacity bytes
0x13df74: imul ecx                           ; eax = 0x66666667
0x13df76: sar edx, 4                         ; count = bytes / 40  (magic 0x66666667 = ceil(2^36/40))
0x13df7b: shr eax, 0x1f; add eax, edx        ; sign correction
0x13df80: lea ecx, [eax + eax*4]             ; ×5
0x13df83: shl ecx, 3                         ; ×8  → alloc = count × 40
0x13df8e: (≥0x1000) mov edx, [esi - 4]; …     ; footer check, cmp eax,0x1f
0x13dfa0: push ecx; push esi; call 0x29c3c1  ; realloc-style replace
0x13dfc0: ret
```

`0x13df60` is *not* a reset (doc 42 called slot [4]'s helper a reset): it is
`shrink_to_fit` — recompute capacity in 40-byte elements, reallocate to exactly that size, free the
old buffer. Slot [4] (`0x13ea30`) is therefore the aggregator's **destructor**:
shrink/rebind the vector at `this+4`, then the deleting-destructor idiom
(`test byte [ebp+8],1` → `push 0x10; push esi; call 0x29c3c1`) frees the 16-byte object itself.

## 3. The constructor object (0x44 bytes), field by field

Both descriptor slots [0] (`0x13e050`) and [1] (`0x13e160`) are 51-insn factories differing in
exactly two immediates: sentinel allocation `0x30` vs `0x38` bytes, and final vtable
`0x138f1fc0` vs `0x138f1fe0`. `this` is ignored on entry. Full layout of the `0x44`-byte object:

| offset | initial value | meaning (evidence) |
|---|---|---|
| `+0x00` | `0x138f1fc0` / `0x138f1fe0` (after `0x138f1fa0` during construction) | vtable pointer |
| `+0x04` | `0x3f800000` | float `1.0` — a scale factor, stored bit-exact |
| `+0x08` | self-linked sentinel (`[p]=[p+4]=p`, 0x30/0x38 B alloc) | intrusive-list head or ring sentinel |
| `+0x0c` | `0` | spare / second scalar |
| `+0x10` | vector {begin, end, cap} zeroed, then reserved to 16 dwords via `0x108cb0(0x10, sentinel)` | `std::vector<…4-byte elements…>` |
| `+0x1c` | `7` | scalar (init constant; semantics unproven) |
| `+0x20` | `8` | scalar (init constant) |
| `+0x24` | `0` | scalar |
| `+0x28` | `std::string`: SSO buffer 16 B (`+0x28..+0x37`), size `+0x38`=0, capacity `+0x40`=`0xf` | MSVC string layout, empty |

The second vtable (`0x38f1fe0`) interestingly lists the two factories themselves at slots [8]/[9]
(`0x13e050`, `0x13e160`) — they are virtuals of the object they construct (`clone`-style), a shape
worth noting but not over-interpreted. Vtable1 (`0x38f1fc0`) has 10 entries, none of them the
descriptor's [2]–[5]; the descriptor is a separate C-style table, not a vtable.

## 4. The aggregator object (16 bytes) and the two strides

Slots [2]–[5] operate on a *different, smaller* object — `{+0: vptr-or-pad, +4: begin, +8: finish,
+0xc: end_of_storage}`, exactly `0x10` bytes (the deleting-destructor free size in both
`0x13e9c0` and `0x13ea30`). The vector member sits at `+4`, which is why slot [4] passes
`this+4` to `0x13df60`.

And here is the honest tension, recorded rather than resolved by preference:

| operation | code | implied element size |
|---|---|---|
| slot [3] count (`0x140400`) | `(finish−begin) >> 5` | **32 bytes** |
| slot [2] teardown capacity mask (`0x13e9c0`) | `(cap−begin) & ~0x1f` | **32 bytes** |
| slot [5] count (`0x140800`) | `(finish−begin) · 0x66666667 >> 36` | **40 bytes** |
| shrink (`0x13df60`) | `((cap−begin)/40) · 40` | **40 bytes** |

The descriptor therefore serves **two aggregator instantiations** (32-byte and 40-byte records) with
the same field layout — most plausibly two profile-record types templated over the same container.
The evidence in these six bodies does not decide which records are which; both strides are
byte-exact observations.

## 5. What this changes

- Doc 42 §5's "reset" reading of slot [4] is corrected: slot [4] is a **destructor**
  (shrink + deleting free), and `0x13df60` is shrink-to-fit, not reset-to-empty.
- Doc 42 §6's 32-byte record claim is **qualified**: 32-byte records for slots [2]/[3], 40-byte
  records for slots [4]/[5]+shrink. The constructors' own object is a third shape (0x44-byte
  profile-session object with a dword-vector and an SSO string).
- `0x108cb0` identified as MSVC vector reserve (dword elements, `0x3fffffff` cap, `+0x23` large-alloc
  footer) — the same allocator idiom family as `0x29c391`/`0x29c3c1` used throughout the DLL.

## 6. Limits

- Record *fields* (what the 32/40 bytes contain) were not determined — only strides, via the
  arithmetic.
- `+0x1c=7` / `+0x20=8` constants identified as scalars; roles unproven.
- The sentinel at `+0x08` (0x30 vs 0x38 bytes between the two factories) is characterized by shape
  (self-linked), not by use — no consumer of it appears within slots [2]–[5].
- Whether the 32/40 split is two record types or two template instantiations of record-struct
  sizes is undecidable from these bodies alone.

Correction appended to doc 42. Doc 06 §6: 32 ✅ / 0 ⚠️.

## CORRECTION (2026-12-13, doc 53) — §3 vtable claims

§3 said vtable1 "has 10 entries, none of them the descriptor's [2]–[5]". A dump of
`0x38f1fc0` (main-agent verified) shows **22 entries**, with [16]–[21] byte-identical to
descriptor [0]–[5]: the descriptor at RVA `0x38f2000` is the **shared tail** of both vtables
(vt1+0x40 = vt2+0x20), not a separate table. §3's factory differences (sentinel sizes,
vtable pointers) stand. §6's record-fields limit is closed by doc 53.
