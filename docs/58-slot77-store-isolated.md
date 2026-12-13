# Slot-77 store isolated — type-8 dispatch in the NVVM knob setter

Date: 2026-12-13. Closes doc 47 §6 (*"Exact slot-77 store inside `0x2d77ff0` not isolated"*).
All addresses in `libnvidia-gpucomp.so.620.85.02`.

## 1. The setter's dispatch (`0x2d751d0`)

The per-knob setter called from the parser at `0x2d78413` (`call 0x2d751d0`, args: registry,
name-context, **matched entry id**, value-string cursor). Prologue computes both entry pointers:

```asm
0x2d751e3: lea rbp, [rbp + rbp*4]; shl rbp, 3        ; rbp = id*40
0x2d75245: add rbp, qword ptr [r10 + 0x10]           ; rbp = writtenTable + id*40
0x2d75249: add rbx, qword ptr [r10]                  ; rbx = descriptorTable + id*40
0x2d75254: cmp byte ptr [rbp], 0                     ; written entry empty?
0x2d75261: cmp byte ptr [rbx], 0x13                  ; descriptor type ≤ 0x13 (19 types)?
0x2d7526a: movzx eax, byte ptr [rbx]                 ; type = descriptor[0]
0x2d7526d: lea rdx, [rip + 0x3195600]                ; jump table @ RVA 0x5f0a874
0x2d75274: movsxd rax, dword ptr [rdx + rax*4]
0x2d75278: add rax, rdx
0x2d7527b: jmp rax
```

Full jump table (19 types + fail at type 0 → `0x2d7634c`): 
`0x00→fail, 0x01→0x2d75530, 0x02→0x2d75480, 0x03→0x2d75a00, 0x04→0x2d75b70,
0x05→0x2d755b0, 0x06/0x07→0x2d753b8, 0x08→0x2d76220, 0x09→0x2d75f10, 0x0a→0x2d75cc8,
0x0b→0x2d75c30, 0x0c→0x2d75fe0, 0x0d→0x2d75670, 0x0e→0x2d76078, 0x0f→0x2d75850,
0x10→0x2d75d60, 0x11→0x2d75ac0, 0x12→0x2d757b0, 0x13→0x2d75710`.
This also fixes doc 47 §6's type-id mapping problem partially: 20 slots (0–19), types 6/7 shared.

## 2. Slot 77 = type 8 → `0x2d76220`

Descriptor entry 77 re-dumped: `type=0x08, flags=0x1, name_len=0x09` (entries 76/78:
`0x01/0x04`, `0x13/0x04` — main-agent verified). Type-8 handler:

```asm
0x2d76220: lea rax, [rsp + 0x80]        ; parsed-value string object
0x2d76236: call 0x2d71a60               ; parse value string into [rsp+0x80]
... string-flag bit ops on [rsp+0x90] ...
0x2d76263: lea r13, [rbp + 8]           ; r13 = &writtenEntry.field@+8
0x2d762ce: mov esi, 8
0x2d762d3: mov rdi, rbp
0x2d762d6: call 0x2d6f0d0               ; mark/prepare entry (cf. doc 47 typed getters)
0x2d762db: mov rdi, r13                 ; dst = &writtenEntry+8
0x2d762de: mov rsi, r15                 ; src = parsed string ([rsp+0xe0] obj)
0x2d762e1: call 0x2d6d170               ; ★ STORE: copy string into written entry +8
0x2d762e6: mov rdi, r15
0x2d762e9: call 0x4d5cde0               ; dtor/temp cleanup
0x2d762ee: mov rdi, qword ptr [rsp + 0x18]
0x2d762f3: call 0x18bb840
0x2d762f8: jmp 0x2d75470                ; common exit
```

**The exact slot-77 store is `call 0x2d6d170` at `0x2d762e1`**: destination `writtenEntry+8`
(`r13 = rbp+8` set at `0x2d76263`), source the parsed value string. Type 8 is therefore the
string-valued knob type (consistent with the knobs-file path being a string, and with the
help blob's `StrL`).

Match side (for completeness, from the parser walk): name token parsed via `0x2d6d110`/
`0x2d6cbe0` char-class scans, entry binary-searched by `0x1ae1ac0` strcmp over the
`[rbp+0x20]/[rbp+0x28]` name fields (`0x2d78333–0x2d7839c`), then setter invoked at
`0x2d78413` with `rdx = [rbx+0x40]` (matched entry's id field) — index via
`0xcccccccccccccccd` magic (÷40) in the pre-loop at `0x2d78120`.

## 3. What this changes

- Doc 47 §6 closed: setter function `0x2d751d0`, type dispatch table recovered in full,
  slot-77 (type 8) store instruction isolated (`0x2d762e1`, dst entry+8).
- Type ids 6/7 share a handler (`0x2d753b8`) — relevant to any future descriptor decoding.
- Practical posture unchanged: slot 77 is set only when a type-8 knob with slot 77's
  (hashed) name appears in an incoming knob string; there is still no shell-reachable file path.

## 4. Limits

- `0x2d6d170`'s internals (string copy mechanics) not walked — store *site* proven, copy
  internals not.
- Type-id → help-blob type-name mapping beyond type 8 (=`StrL`-consistent) not proven for
  the other 18 slots.
- Other descriptor entries' stores follow the same table; only type 8 walked to the store.

Doc 06 §6: 32 ✅ / 0 ⚠️.
