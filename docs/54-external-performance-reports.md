# What others achieved — external performance reports on this stack and this GPU class

Date: 2026-12-13. Instruction: check the internet for anyone else who has done the same and
achieved better performance, how and when. Sources graded per docs/05/09 standard:
**[P]** primary text fetched, **[P-live]** = quoted measurement/config from a fetched page,
**[G]** grey literature (forums/reddit/video), **[S]** secondary only. Nothing here was applied
to the live system (docs/06 open item ② unchanged).

## 1. Shader-cache pruning: independently reproduced, fix confirmed externally [P]

**NVIDIA developer forum, thread 336196** (created 2025-06-14, still active 2026-07-19;
internal NVIDIA bug **4932793**; mirror ValveSoftware/steam-for-linux#11392):

- Symptom: cache builds to **exactly 1 GB** and caps; on every boot/game launch the driver
  **deletes** entries (captured with `inotifywait -m -r ~/.cache/nvidia/GLCache/ -e delete`),
  forcing 15+ min full recompiles, "100% CPU … on all cores"; Steam precache (~20 GB, ~3 h)
  has zero effect and reruns each boot.
- Fix that worked (RTX 3060 Ti, driver 610.43.03, Fedora 44, Overwatch 2 via GE-Proton):
  `__GL_SHADER_DISK_CACHE_SIZE=10737418240` + `__GL_SHADER_DISK_CACHE_SKIP_CLEANUP=1`
  **system-wide in `/etc/environment`**, then reboot. After one 15-min compile: "no issues and
  no hitching", persists across game restarts and reboots; removing the entry reproduces it.
- Per-launch options **do not** persist across reboot (size-only grows then gets cleaned;
  size+skip_cleanup persists across game startups but not reboots) — matching doc 46's
  uniformity requirement and doc 02's wipe-on-size-change semantics.

**Relation to this audit**: doc 03 Tier 0 #1 recommends exactly this pair (10 GiB + skip
cleanup); doc 46 measured this box at 154 MiB (15% of default) so the cap is not currently
binding *here* — but the external reports show the failure is real, driver-version-independent
(5xx→610), game-size-dependent (large-shader games like Overwatch 2 hit 1 GB; this box's
42-container cache has not yet), and **still open in 2026** (bug 4932793). The lever is
insurance with a known trigger, not a placebo. Valve #13622 adds: the size-limit part of
#11392 is real and fixed by `__GL_SHADER_DISK_CACHE_SIZE`; a separate Steam-side merge shrink
is not the driver.

## 2. TU117 undervolting / clock-locking: modest, consistent gains [G]

Grey literature, mutually consistent, no primary benchmarks:

- r/overclocking: `1650-tu117@0.887v 7300mhz vram` scoring 7737 pts (3DMark), ~100 MHz core
  headroom traded for lower voltage. [G]
- r/nvidia beginner thread: undervolted flat **1725–1710 MHz** sustained (vs 1560 MHz throttled
  intensive) = **+4–5 fps**, plus memory OC +835 MHz. [G]
- MSI Prestige 14 (1650 Max-Q): flat ~1400 MHz curve applied as "undervolt" — a frequency cap,
  not a voltage change. [G]
- r/laptops (30 W 1650 Max-Q): max voltage 800 mV, "assuming you are careful with clocks" —
  consistent with TU117's narrow voltage window. [G]
- NVIDIA's own open-gpu-kernel-modules discussion #236: undervolting (= raising clocks at lower
  voltage) runs faster *when power-limited* — running at higher speed when the power limit
  binds, unless overdone. [P-live, vendor forum]

**Relation**: doc 46 §3 row 5 (`-lgc` lock) is the mechanism these reports exercise; doc 56's
thermal measurements (CPU-bound chassis) bound the benefit here. Nobody in the fetched set
reports a large TU117 gain: the consistent envelope is **+4–5 fps class** from clock-locking
at efficient points, **zero** from power-limit increases on 50 W Max-Q parts (default=max=50 W
here, docs/03/doc 46) — one r/GamingLaptops poster claims "+40 fps" from a vbios flash
(45 W→50 W), self-reported, unverifiable, and a firmware change this audit does not recommend
(doc 03 rules: reversible only). [G, flagged not endorsed]

## 3. What the external record does *not* contain

- No public TU117/Max-Q result contradicts doc 03's ranking: shader-cache fix ≫ persistence/
  clock-lock > undervolt. The two "magic" community levers (`DXVK_ASYNC` — doc 46 §2.5; `__GL_MaxFramesAllowed` — community folklore with no in-repo source: verification-round attribution fix)
  are documented no-ops/folklore (doc 46 §2.5, agent-5 findings; `DXVK_ASYNC` never official).
- No external report measured the `RATED_TDP` FORCE_EXCEED path (doc 46 §3 #4) — that lever
  remains this audit's only untested candidate with a mechanism.
- AMD-side comparisons (bigger default cache, no pruning bug) corroborate the NVIDIA-specific
  nature of the 1 GB cap [P-live, forum OP's monitoring].

## 4. Timing / currency

The shader-cache bug: reported June 2025 (thread 336196), confirmed still reproducing
July 2026 on driver 610.43.03, internal bug 4932793 — i.e. **unfixed across the 5xx→620 line**
this audit covers. Undervolt reports span 2020–2024 (r/laptops 2020, r/overclocking 2023);
the mechanism is driver-invariant.

## 5. Limits

- Grey-literature gains are self-reported, uncontrolled (no A/B protocol, mixed cooling/ambients).
- The forum thread's game (Overwatch 2 via Proton) exercises DXVK's cache path, not native GL —
  the fix variables are the driver's, the trigger is shader volume; transfer to this box's
  native titles is by mechanism, not by measurement.
- No external source was found measuring TU117 on this exact laptop (HP 15-ec2xxx) — doc 56's
  thermal data remains the only primary measurement for this chassis.
