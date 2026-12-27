# `NVOMEGA_KNOBS` grammar recovered; registry format decoded; names stay hashed

Date: 2026-12-13. Closes doc 46 §5's remaining `NVOMEGA_KNOBS` items as far as static evidence
allows: the **grammar and type system are fully recovered** from gpucomp's own help blob, the
**527-entry descriptor table format is decoded to field level**, the dual-table getter is
identified, and the slot-77 setter is located to its function. The **valid knob names themselves
are not statically enumerable** — descriptor records carry 16-byte hash-like keys, and the MD5
hypothesis for those keys was tested and rejected (below). That is a proven limit, not a gap in
effort: enumeration would need the hash function plus a candidate dictionary, or live probing
(needs the user's machine, doc 06 open item ② class).

All addresses are `libnvidia-gpucomp.so.620.85.02` (member-1 file, 129,849,008 B) unless noted.

## 1. Grammar and types (help blob RVA `0x5349cb8`, verbatim content)

The blob is a printf-style template (type names are `%s` substitutions). Recovered rules:

- **Sources**: command-line, file, environment variable, or regkey.
- **Case-insensitive** throughout. Knobs break at whitespace or `~`; `{}` grouping overrides
  breaking; double quotes protect spaces/`~` in string values (leading/trailing whitespace of a
  quoted element is preserved; unquoted elements are trimmed).
- **Bare name = true**; `Name=true|false` (case-insensitive) or integer (hex/dec/oct) RHS.
- **Types** (the `%s` list in the blob): `Overwrite`, `Append`, `Boolean`, `UInteger`, `ULong`,
  `Double`, `UIntRange`, `ULongRange`, `UIntList`, `ULongList`, `Budget`, `When`, plus string-list
  (`StrL="…"` legal, incl. empty).
- **Ranges**: `[100,200]`, `[100, INT_MAX]`; `..` operator form also accepted; omitted bound =
  type min/max.
- **`When` conditions**: `when = ShaderType == {compute, geometry} : Foo=Y`;
  `when = shaderhash == 0x12345678, 0xbadbeef : Foo=Y` — condition true → the knob string is
  parsed at that point; false → knob left unset.
- **`Budget` knobs**: accept an integer limit; return true for the first *limit* queries, false
  afterwards (debug-transform limiting).
- Unknown names produce `"Unrecognized knob name"` (string at RVA `0x534b258`, agent-4).

So a syntactically valid `NVOMEGA_KNOBS` value is e.g. `Foo=Y ~ when = ShaderType == compute :
Bar=3` — but whether `Foo`/`Bar` are *valid* names is registry-determined (§3).

## 2. Registry structure (ctor `0x2d6cb40` → `0x2d71180`)

Wrapper at `0x2d6cb40` sets: `rcx = 0x7c3bd60` (.bss buffer), `r8 = edx = 0x20f` (**527 entries**),
`rsi = 0x77c3aa0` (**descriptor source table**), then tail-jumps to the ctor. Ctor stores:
`[this+0x00] = rsi` (descriptors), `[this+0x08] = count`, `[this+0x10] = this+0x20` (runtime
written-values table), `[this+0x18] = 0`, `[this+0x20] = rcx` (defaults buffer in .bss),
`[this+0x28] = r8`. Entries are **40 bytes** (0x28); the fill loop zeroes
`byte [entry]` and `dword [entry+8]`.

Two getters exist:

```asm
0x2d6f320: mov rax, [rdi+0x10]; lea rdx,[rsi+rsi*4]; lea rax,[rax+rdx*8]; ret   ; raw entry
0x2d6f330: mov r8, [rdi+0x10]; lea rax,[rsi+rsi*4]; shl rax,3; add r8,rax
           cmp byte ptr [r8], 0
           jne done
           add rax, [rdi+0x20]        ; fall back to defaults table
           mov r8, rax
done:      mov rax, r8; ret
```

i.e. **defaults-vs-written duality**: entry's first byte nonzero → written table wins; zero →
defaults table. Typed accessors wrap id getters (`mov esi,7/8/0x12; call 0x2d6f0d0;
lea rax,[rbx+8]` at `0x2d6f2c0/0x2d6f2e0/0x2d6f300`).

## 3. Descriptor table (`0x77c3aa0`, 527 × 40 B) — field format

Per-entry dwords (from entries 0–9, 76–78, 526):

| field | values seen | reading |
|---|---|---|
| `+0x00` lo | `0x01, 0x03, 0x06, 0x08, 0x12, 0x13` | knob **type id** (13 types in §1; exact mapping unproven) |
| `+0x04` | `0x01` (entry 78: `0x02`) | flags/count |
| `+0x08` | `0x5ef1900..0x5f0a640`, descending | pointer into default-value blob A |
| `+0x10` | `0x04..0x2c` | **name length** (slot 77: `0x09` — consistent with a 9-char name such as `KnobsFile`) |
| `+0x18` | `0x5ef1840..0x5f0a600`, descending | pointer into default-value blob B |
| `+0x20` | `0x34..0xb4` | hash/offset field (non-monotonic; not a simple offset) |

Blob records (at `+0x08`/`+0x18` targets) begin with 16 hash-like bytes, then broadening floats
(`33 73 3f` ≈ 0.95f, `cd cc 4c 3f` ≈ 0.8f — numeric defaults), and a u64 equal to the entry's
name-length field. **MD5 hypothesis rejected** for slot 77: `md5("KnobsFile")` and six variants
(`knobsfile`, `KnobFile`, `knobfile`, `KnobsPath`, `knobs_file`, `ocgKnobsFile`) match neither
blob-A nor blob-B 16-byte prefixes at `0x5f06760`/`0x5f066c0`. The hash is either a different
algorithm (two-pass parser hashing, §4) or salted/per-build.

**Consequence**: valid knob names cannot be enumerated from this table statically. The names
exist only as hashes in descriptors (and as query strings at call sites in consuming code, which
is a different, unbounded search). This closes the enumeration question negatively — with
evidence — rather than leaving it open.

## 4. Slot-77 setter location

Chain (all verified): `NVOMEGA_KNOBS` consumer `0x5150640` → parser wrapper `0x514cfb0`
(tokenises via `0x2d6e100`, then iterates) → real parser **`0x2d77ff0`**, which:
takes (out, registry-holder, string, …), calls tokenizer `0x2d6e100`, handles quoted tokens
(`cmp byte [r12],0x22` = `"`), builds the entry cursor from `[rsi]`/`[rsi+8]` (descriptor base +
count×40 walk at `0x2d780ab..0x2d780d4`). The getter side is proven (`mov esi,0x4d;
call 0x2d6f320` at `0x5150832`, sole entry-77 getter — agent 4). The exact store instruction
inside `0x2d77ff0` that writes slot 77's entry was **not isolated** (the function is large;
its head shows the tokenizer + cursor setup, §"Limits").

What this means practically (unchanged safety posture): there is **still no shell-reachable
knobs-file lever** — slot 77 is set only by the parser when a `KnobsFile`-like directive
appears in an incoming knob string, or by internal callers. Setting `NVOMEGA_KNOBS` blindly
remains unsafe (unknown names error; valid names change codegen).

## 5. What this changes

- Doc 39 §6's "value syntax was not recovered" → **grammar recovered** (§1); valid *names*
  remain hash-bound (§3) — a stronger, evidence-backed limit.
- Doc 46 §2.3's "slot-77 setter not isolated" → setter **function** located (`0x2d77ff0`),
  exact store not isolated; dual-table semantics added (written-vs-default fallback at
  `0x2d6f330`) which doc 46 §2.3 implied but did not state.
- Doc 40 §4's knob-safety read is **strengthened**: `FINALIZER_CUBIE` is dump-to-file (doc 46),
  and `LIBNVVM_DISABLE_CONCURRENT_API` serializes — both still "do not set".

## 6. Limits

- Descriptor type-id → type-name mapping not proven (13 types, ~6 ids observed).
- Hash algorithm unidentified; MD5 rejected for 7 candidates at slot 77 only.
- Exact slot-77 store inside `0x2d77ff0` not isolated (function boundary walk stopped at the
  tokenizer/cursor head).
- Name enumeration via consuming-code query strings (the alternate route) not attempted —
  it is unbounded and would still not prove *validity* (only *queried* names).
- 595 gpucomp has the same registry shape (doc 39 §7 addresses verified in doc 46) but its
  descriptor table was not decoded; counts may differ (26 vs 25 literal sites, doc 46 §2.4).

## ADDENDUM (2026-12-13, doc 58) — §6 slot-77 store isolated

The setter is `0x2d751d0`: descriptor type (≤0x13) dispatches via jump table @RVA 0x5f0a874.
Slot 77 is type 8 → handler `0x2d76220`; the store is `call 0x2d6d170` at `0x2d762e1`
(dst = writtenEntry+8, src = parsed string). Types 6/7 share a handler. §6's "exact store
not isolated" is closed; `0x2d6d170` internals and full type-name mapping remain open.

## CORRECTION (2026-12-13, doc 61) — §3 "hash-bound" was wrong

The descriptor blob prefixes are not hashes: blob A/B hold transform-obfuscated name and
description strings, decoded by the registry's own copy routine `0x2d6ced0`
(per-byte: `((17-105i) ^ c) + (-41-73i)`). All 527 names enumerated in doc 61 (slot 77 =
`KnobsFile` ✓). §3's MD5 rejection was correct but aimed at the wrong model; doc 59 §1's
six-family search is likewise superseded. Names are statically enumerable after all.

## ADDENDUM (2026-12-17, doc 71) — §6 type mapping closed

§6's "type-id → type-name mapping not proven" is closed: two enums — a contiguous 12-entry
syntax enum (Overwrite..When = 0..11, byte-exact) and a 20-slot descriptor type byte
(0–0x13) bridged to syntax parsers by the setter handlers. 10 descriptor types semantically
identified over all 527 knobs (doc 71 §2); 10 slots reserved/unused. `0x2d6d170` (doc 58's
store) is a std::string move-assign.

## Verification-round note (2026-12-27)
- §6's "counts may differ (26 vs 25 literal sites, doc 46 §2.4)": doc 46 §2.4 contains no gpucomp
  26-vs-25 figures; doc 40's table gives gpucomp 620 = 25 sites / 23 literal. Citation corrected in
  spirit.
