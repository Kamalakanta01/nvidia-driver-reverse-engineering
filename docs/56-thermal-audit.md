# Thermal audit — why it runs hot, and how to keep it cooler

Live measurements 2026-12-13 on this box (HP Pavilion Gaming 15-ec2xxx, Ryzen 5 5600H,
6C/12T, boost 4.28 GHz, nominal 3.3 GHz; GTX 1650 Max-Q 50 W; BIOS F.24 2023-02-22;
kernel 7.0.0-48, `amd-pstate-epp`). Sensors read from hwmon directly (`k10temp` Tctl,
`acpitz`, `amdgpu` edge, `hp` fans, `nvme`) + `nvidia-smi` every 5 s during each test.
5600H Tjmax is 105 °C; the hardware protects itself (no shutdowns seen), so this is a
throttling/performance problem, not an imminent-burn problem.

## Measured (the evidence, in order)

| scenario | CPU Tctl | ACPI zone | fans (hp-wmi) | note |
|---|---|---|---|---|
| Idle, `performance` profile (2¾ h steady) | **90–99 °C** | 90–96 °C | 0 / 0 RPM | ~89 % idle (vmstat), loadavg ~1.5 |
| Idle, `balanced` (settled 90 s) | **95–96 °C** | 95–96 °C | 0 / 0 | EPP `balance_performance`, boost 4.28 GHz |
| Idle, `power-saver` (settled) | **52–61 °C** | 55–59 °C | 0 / 0 | EPP `power` — a ~40 °C swing from profile alone |
| CPU 12-thread burn 60 s, `performance` | pins 94–100 °C | 95–100 °C | 0 / 0 | freq crashes to 1.7 GHz (Processor cooling 2–3/3) |
| CPU 12-thread burn 60 s, `power-saver` | 53→**95 °C**, still rising | →94 °C | 0 / 0 | held 3.27 GHz (nominal, no boost headroom used) |
| CPU 6-thread burn, SMT siblings idle, `power-saver` | **plateau 85–88 °C** | 88 °C | 0 / 0 | no throttling, freq held |
| GPU-only (`glxgears`, offload, uncapped) 60 s, `power-saver` | 65→75 °C (cross-heat) | 69–79 °C | 0 / 0 | dGPU 25 W, 40→49 °C and still climbing |
| CPU+GPU combined, `power-saver` | 99–100 °C ↔ throttle | 96–100 °C | 0 / 0 | duty-cycles 3.27 GHz ↔ **1.33 GHz** |

NVMe stayed 36–39 °C and the dGPU 37 °C at idle throughout — the heat is the CPU package,
not a generally-soaked chassis. After a burn ends, Tctl falls ~95→72 °C in seconds, so the
die→heatsink path conducts; a catastrophically bad paste job does not look like that.

## Root causes, ranked

1. **Power policy (proven, biggest lever).** `power-profiles-daemon` was on `performance`;
   `balanced` is nearly as bad here. Both use `performance`/`balance_performance` EPP +
   boost, so every desktop burst (gnome-shell, Firefox snap — no runaway process; PSI cpu
   avg10 = 0.00, ~90 % idle) is served at up to 4.28 GHz / high voltage and the die
   equilibrium lands at 95–99 °C even doing nothing. `power-saver` (EPP `power`) drops
   idle by ~40 °C. This, not paste, explains hot idle.
2. **Fans report 0 RPM always — physical spin unverified from Linux.** Both `hp` hwmon
   fans read 0 at 99 °C idle and 0 through full-load burns, and the ACPI passive trip
   (98 °C, Processor cooling devices) engages before any fan signal. Either (a) the EC
   keeps fans off/near-off until ~98 °C (silent-first curve, or a fan connector left
   unseated by the recent clean — both fans reading 0 points at a common cause), or
   (b) `hp_wmi` fan reporting is broken on this model and the fans do spin. **The OS
   cannot distinguish these. The BIOS test below can.** If (a) is true it is the root
   cause for sustained loads; no amount of paste fixes a fan that never turns.
3. **Chassis TDP vs sustained all-core load (design limit).** Even `power-saver` at
   nominal 3.3 GHz (no boost) climbs to 95 °C in <1 min all-core. A 45 W-class APU in
   this chassis running 88–100 °C sustained is normal-ish for the model; the fix is
   capping sustained power, not chasing a magic paste. Boost-off alone does **not** fix
   sustained all-core temperature (measured: nominal freq already reaches 95 °C) — it
   fixes the idle/burst problem in (1).
4. **Paste/mount after the recent change (possible contributor, not sole cause).**
   Power-saver idle is cool and post-load cooldown is fast, which argues against a
   totally failed interface. Still worth one reopen-check (cheap, and the work was just
   done): heatsink screw torque in cross pattern, all screws fully seated; thermal pads
   present in original spots/thickness (a displaced or doubled pad tilts the coldplate —
   the classic post-repaste regression); no protective film left on the coldplate; thin,
   small paste amount (laptop die is small); fins cleaned root-out with a brush —
   blowing with canned air packs dust into fin roots instead of removing it.
5. **Memory pressure (d) — the stutter cause, separate from thermals.** Under
   parallel agent jobs: available RAM 236 MiB of 6.6 GiB, swap 7.0/7.3 GiB used,
   memory PSI some avg10 ≈ 20 %, `vmstat` iowait 49 % with heavy si/so — the disk
   swap thrash, not the profile, dominated perceived stutters then. Power-saver
   adds slow burst ramp on top (EPP `power`, 3.3 GHz cap; no undervolt involved).
   Relief is finishing/closing jobs or more RAM; fan policy cannot fix it. Boot
   log also shows an ACPI firmware bug (`Invalid critical threshold (-274000)`) —
   noise, not a cause. No kernel thermal errors; throttling is firmware/SMU-side.

## Fixes (tiered, smallest first)

Already applied during this audit: `powerprofilesctl set power-saver` (persists via
power-profiles-daemon; idle 52–61 °C today). Use it as the default.

1. **Default to `power-saver`; drop SMT saturation.** Cap thread counts at physical
   cores for sustained work (`make -j6`, render/compile threads = 6): measured plateau
   85–88 °C vs 95 °C throttle-bound at 12 threads, same clocks. No sudo, works today.
2. **Disable boost for `balanced`/`performance` gaming** (sudo, one-time service so it
   survives reboot and profile switches). Caps bursts at nominal 3.3 GHz and keeps the
   idle win of (1) with near-full multi-thread performance:
   ```
   sudo tee /etc/systemd/system/cpu-boost-off.service >/dev/null <<'EOF'
   [Unit]
   Description=Disable CPU boost (thermal cap)
   After=multi-user.target
   [Service]
   Type=oneshot
   ExecStart=/bin/sh -c 'echo 0 > /sys/devices/system/cpu/cpufreq/boost'
   RemainAfterExit=yes
   [Install]
   WantedBy=multi-user.target
   EOF
   sudo systemctl daemon-reload && sudo systemctl enable --now cpu-boost-off.service
   ```
   Revert: `sudo systemctl disable --now cpu-boost-off.service; echo 1 | sudo tee /sys/devices/system/cpu/cpufreq/boost`.
3. **If sustained loads must go below ~88 °C, cap sustained power** (the trade is
   performance): either the service above plus `scaling_max_freq` 2800000 (note:
   power-profiles-daemon rewrites max-freq on profile switch — reapply or set the
   profile first), or RyzenAdj STAPM/fast limits ~30 W. Try (1)+(2) first; this is
   rarely worth the complexity on this box.
4. **GPU (only if real games ≠ this test):** the synthetic load reached only 25 W /
   49 °C and was still rising; measure a real game with
   `nvidia-smi --query-gpu=temperature.gpu,power.draw,clocks.sm,clocks_throttle_reasons.hw_thermal_slowdown --format=csv -l 5`
   before touching anything. If it thermal-throttles, `sudo nvidia-smi -pl 35`
   (lowering to 35 W — raising above the 50 W default does nothing, doc 03) usually
   costs ~5 % fps for several °C. Persistence mode is Disabled; enabling needs root
   (`sudo nvidia-smi -pm 1`) and is a general responsiveness win, not a thermal one.
5. **Airflow:** rear elevated on a stand/books, hard flat surface, vents unobstructed.
   Free and worth several °C under sustained load. Room temperature was not measured;
   treat the power-saver idle numbers above as the baseline for your room.
6. **BIOS:** F.24 (2023-02) is old; HP lists newer releases for 15-ec2000 (e.g. F.29,
   Nov 2024). Check the exact-model changelog on HP support before flashing — an EC
   fan-curve fix is plausible but unproven; do not flash solely on this audit's say-so.

## The one check only you can do (decides cause #2)

Power on, tap **F2** → HP PC Hardware Diagnostics → Component Tests → **Fan test**.
- Fans spin loudly in diagnostics but Linux still reads 0 RPM → reporting only; ignore
  the RPM numbers, judge by exhaust airflow/noise under load, and accept cause (3):
  cap sustained power per tier 1/3.
- A fan does not spin in diagnostics → re-seat both fan connectors (the recent clean
  is the prime suspect), EC reset (shutdown, unplug, hold power button ~15 s), retest;
  still dead → service/replacement fan. **Fix this before re-pasting again.**

## Can Linux control the fans? (checked 2026-12-13, read-only)

**No manual fan-speed control path exists on this board.** Evidence chain:

- `hp_wmi` (kernel 7.0.0-48) only enables fan PWM/thermal profiles for DMI boards in its
  OMEN/Victus/feature lists. This board (`board_name` **88DD**) matches none — the string
  `88DD` does not appear in `drivers/platform/x86/hp/hp-wmi.c` at all — so
  `hp_wmi_fan_control_supported()` is false at runtime.
- Visible consequence in sysfs: `/sys/class/hwmon/hwmon5/` (`hp`) exposes only
  `fan1_input`/`fan2_input` (read-only, legacy WMI query) and `pwm1_enable` (= 2, auto).
  There is **no writable `pwm1`/`pwm2`** anywhere under hwmon or amdgpu, so
  `fancontrol`/`pwmconfig` would have nothing to write even if installed (they aren't;
  neither are `nbfc`, `ectool`, `liquidctl`, `sensors`).
- No `/sys/firmware/acpi/platform_profile` → the EC thermal-profile handler never
  registered; `powerprofilesctl` changes CPU governor/EPP only, not EC fan curves.
  `hp-bioscfg` firmware attributes expose no fan/cooling setting on this BIOS either.
- NBFC has no working config for 15-ec2xxx (nbfc issue #1178, closed) and would need
  direct EC register access (board map unknown; `ec_sys` not loaded) — not a supported
  path, and blind EC writes risk stopping cooling. Don't.

Why it can work in Windows but not here: both HP WMI GUIDs
(`95F24279-…` events, `5FB7F034-…` BIOS queries — the exact GUIDs `hp_wmi` binds) are
present in this BIOS, so the interface HP's Windows app uses exists. HP ships/tests its
Windows driver per model; the Linux driver implements the same GM sub-commands
(fan count/speed/max, performance mode) but gates them by DMI board list to avoid
breaking untested models, and 88DD was never added/tested. Unlocking manual control
in Linux would need a board-params addition + testing upstream
(platform-driver-x86), not a userspace setting. Waiting for a newer kernel won't
help until that lands.

No official OMEN Gaming Hub / HP Command Center exists for Ubuntu (Windows-only
Microsoft Store apps; HP Support confirms, and Wine cannot run them — UWP app +
HP Windows service/driver, no Linux hardware path). Community clones (OpenOMEN,
OmenLinux, omen-fan-control, hpfand) all sit on the same `hp-wmi` gates above and
list only tested OMEN/Victus boards — none lists Pavilion 15-ec / 88DD. On this
machine they would at best offer the MAX/auto toggle below; install one only
after that experiment succeeds, and prefer its read-only `doctor`/compat check
over a blind `curl | sudo bash`.

One untested, root-only experiment remains in the driver: writing `0` (MAX) to
`pwm1_enable` attempts the WMI "fan speed max" query even on unsupported boards
(manual PWM discounts to `-EOPNOTSUPP`). If you try it: `echo 0 | sudo tee
/sys/class/hwmon/hwmon5/pwm1_enable`, listen for fans at max, restore with `echo 2`.
Kernel keep-alive re-applies every 90 s and firmware reverts after ~120 s if the
query is ignored — the safe direction (more cooling), but unproven on this BIOS.

### Community clones tested read-only on this machine (88DD, no root)

Downloaded to `/tmp/opencode/clones/`; only `doctor`/`status`/`check-compat`-class
checks were run — no fan writes (root-only here) and no DKMS builds.

| Clone | Test result here | Verdict for 88DD |
|---|---|---|
| OpenOMEN 0.6.2 (sha256-verified release binary) | `doctor`: `hp-wmi` loaded, `pwm1_enable` present but not writable w/o root, **no `platform_profile`**, fans 0 RPM; `fan status` = Auto works; `fan max` fails cleanly on sudo, state unchanged | Best diagnostics/CLI; on this board it reduces to the MAX/auto toggle below |
| iam-shanmukha `omen-fan-control` | `check-compat.sh`: **SUPPORTED** (its criterion is just `pwm1_enable` exists); writes `0`/`2` only. **Bug on AMD:** temp sensor hardcoded to `coretemp` (Intel) → reads 0.0 °C here, so Smart mode can never trigger. One-line `coretemp`→`k10temp` fix verified locally: reads 55.0 °C correctly | With that fix + its udev rule (sudo install), the only Smart (temp-triggered MAX) option; Max/Auto work stock |
| hpfand | Own support check (`pwm1` exists?): **unavailable** | Eliminated |
| arfelious `omen-fan-control` | No 88DD/Pavilion anywhere in repo; route is patching `hp-wmi.c` + DKMS build (root/compile). `status` reads `pwm1_enable`, service not installed | Only path to manual % curves, but untested board + fan-table query risk; last resort |
| OmenCore / OmenLinux driver | Docs: OMEN/Victus boards; other HP = monitoring only. DKMS/root installs | Not applicable to 88DD |

Decision rule: every viable clone reduces to the same untested root write
(`pwm1_enable=0`). Run that first (above). If fans spin up: install OpenOMEN for a
clean `fan max`/`fan auto` CLI, or the iam tool with the `k10temp` one-liner for
Smart mode. If nothing happens, no clone works on this BIOS — stop, and use the
power caps in this audit.

**Result (2026-12-13 12:50, user-run sudo test): MAX works.** Write accepted,
`pwm1_enable` read back `0`, CPU fell monotonically 63→58 °C and GPU 44→40 °C
over 30 s at idle, restored to auto cleanly — but `fan*_input` stayed 0 RPM
even at max: the RPM *read* query is broken on this BIOS, the *set* query is
not. Chosen clone: iam tool at `~/omen-fan-control` with the `k10temp` fix
(verified reads real CPU temp; Smart = temp-triggered MAX, the only modes this
hardware path offers). Its `install.sh` adds a udev rule making
`pwm1_enable` group-writable for the `sudo` group (MAX/AUTO writes only).

**End-to-end check (2026-12-13):** group-write `set_mode` flips mode readback
correctly both ways, no sudo needed; GUI Smart (threshold 80 °C, config at
`~/.config/omen-fan/config.json`) self-triggered MAX at 81.2 °C within one poll
cycle and held it (CPU 81→76 °C under loadavg ~9), SIGTERM/close restores auto.
Under a saturated 12-thread burn MAX's advantage is muted at the ~100 °C ceiling
(mid-phase dip to 89.8 °C, GPU −2 °C) — heatsink soak/chassis limit, not a
control failure. RPM readback stays 0 in all modes (BIOS reporting broken);
mode + temperature are the truth. GUI left running in Smart/80.

### Reverse-engineering the official Windows app (planned, not started)

The app that officially supports this device is **HP Command Center**
(`9P92N00QV14J`, Microsoft Store; HP's VBS support doc scopes its fan control to
the 15-ec2000 series). OMEN Gaming Hub's HP feature list excludes Pavilion.
This disk has no Windows install to copy binaries from, and the Store package
needs a Windows-side download (`winget download`/Store install, then hand over
the `.msixbundle`/package folder) — no HP softpaq exists for the app itself.
Plan: extract package → targeted `strings`/ILSpy on the service/UI assemblies
for thermal/fan WMI calls → cross-check against the kernel's known GM commands
(hypothesis: thermal-profile query `0x4C` with values Performance `0x00` /
Default `0x01` / Cool `0x02` / Quiet `0x03`, matching Command Center's profile
buttons) → clean-room Linux implementation of our own (likely an `hp-wmi`
board-params patch for 88DD, DKMS), personal use only, no HP code or binaries
redistributed. Only worth doing if the `pwm1_enable=0` MAX experiment above
fails — if the BIOS answers that, the implementation is already done.

## Dynamic fan policy (implemented + proven, 2026-12-13)

`~/fan-policy.py` (uses `~/omen-fan-control/fanhw.py` for hwmon writes; group-write
via the udev rule, no sudo at runtime). Poll 2 s. Inputs: k10temp CPU, ACPI zone,
dGPU temp (nvidia-smi), loadavg in logs, rate-of-rise over ~10 s.

- **MAX when:** CPU ≥ on-threshold sustained 10 s (short bursts ignored), **or**
  CPU ≥ 75 °C rising ≥ 3 °C/10 s (anticipation), **or** ACPI ≥ 95 °C, **or**
  GPU ≥ 82 °C (or ≥ 40 W) with CPU ≥ 72 °C. **AUTO when:** CPU ≤ off-threshold (on − 8 °C)
  and min dwell met. Every switch logged to `~/fan-policy.log` with temp/load.
- **Presets:** `quiet` 88/80 °C dwell 30 s · `balanced` 82/74 °C dwell 20 s ·
  `max-cooling` 75/67 °C dwell 10 s. Trade-off is noise and how close to the
  ~100 °C ceiling sustained loads run; MAX/AUTO are the only hardware states.
- **Fail-safe:** sensor error → restore AUTO + exit; SIGTERM/SIGINT/close →
  restore AUTO (verified). A watchdog companion (`fan-policy.py --watchdog <pid>`,
  heartbeat + pid-death check every 2 s) covers **SIGKILL**: verified
  2026-12-13 — daemon `kill -9` at MAX, watchdog logged `daemon died ->
  restored AUTO` within ~4 s, `pwm1_enable=2`. dGPU temp **and power** are
  policy inputs + switch-log fields (`gpu=39.0C/3.78W`); GPU ≥82 °C or ≥40 W
  with CPU ≥72 °C counts as hot. Manual revert:
  `python3 -c "import sys; sys.path.insert(0,'$HOME/omen-fan-control'); from fanhw import OmenFans; OmenFans().set_mode('auto')"`
  Drift: each tick re-applies desired mode if firmware state differs.
  Decision logic unit-proven by `--selftest` (8 cases: cold, burst-ignore,
  sustained-on, fast-rise (10 s and 5 s windows), dwell-blocked off, dwell-met
  off, sensor-error → AUTO).

**Proof runs (balanced profile, policy active, 5 s samples):**

| Run | Load | Switches | CPU result | Freq |
|---|---|---|---|---|
| A | 6-thread SMT-off, 120 s | 2 (auto→max at 79.4 °C anticipatory, max→auto at 73.9 °C after) | plateau 85–89 °C, one transient 96.5 °C sample, ended ~89.8 °C | held ~3.27 GHz, no crashes |
| B | 12-thread, 120 s | 1 (auto→max during ramp) | 97–100 °C plateau even at MAX — chassis/TDP ceiling | mostly ~3.3 GHz, one 2.5 GHz sampled dip, **no 1.3 GHz crash** (stock combined test crashed to 1.33 GHz) |

Verdict vs targets: **≤90 °C sustained met for 6-thread and realistic bursty
loads** (Run A, plus earlier GUI-Smart live cycle 82→MAX→76 °C under real load);
12-thread saturated all-core exceeds it on this chassis even with fans at MAX —
cap sustained jobs at 6 threads (`make -j6`) for >60 s work. GPU-only and idle
MAX tests: GPU −2…−4 °C under MAX with no CPU load change. MAX existence also
proves the fans physically spin (temperature responds) — BIOS F2 fan test is
now only a future-failure diagnostic, not needed to prove spin.

**Apply / revert:**
```
python3 ~/fan-policy.py --preset balanced &     # apply (log: ~/fan-policy.log)
kill <pid>                                       # revert (SIGTERM restores AUTO)
powerprofilesctl set balanced                    # responsive default profile
powerprofilesctl set power-saver                 # battery/idle only (slow ramp)
```
GUI alternative (same writes, threshold slider, restores AUTO on close):
`python3 ~/omen-fan-control/omen_fan_gui.py` — do not run both at once.

**Automatic gaming mode (in-daemon):** `fan-policy.py` detects sustained
dGPU load (≥20 W for 10 s, or ≥10 W with a Proton/Wine/Gamescope process) →
`GAME-ON`: boost/cap toggle via `/usr/local/bin/powercap-toggle` (sudoers
NOPASSWD, installed by `~/powercap-wrapper-install.sh`) **first**, then
`powerprofilesctl set performance`, fans forced MAX while active. Exit
(<15 W, no game process, 20 s) → balanced + cap restored + temp-driven fans.
Ordering matters, measured: PPD's performance activation writes per-policy
`boost=1` and **fails** (`policy11/boost: Invalid argument`) while boost=0 —
it only succeeded at boot when boost was already on; hence wrapper-on before
profile-set, and every profile call now logs its rc. Live-tested with a
synthetic GPU load (glxgears offload, ~26 W): GAME-ON after ~10 s sustained,
fans MAX at 67 °C, GAME-OFF + fan AUTO ~20 s after load stopped. **Full-chain
proof (wrapper installed):** during load — `powercap-toggle on rc=0`,
`powerprofilesctl set performance rc=0`, readbacks `boost=1`,
profile=`performance`, fans MAX, CPU 68–80 °C / GPU ≤51 °C; after load —
balanced + toggle-off rc=0, `boost=0`, `scaling_max_freq=2800000` restored,
fans AUTO, daemon alive throughout. (An early full-chain attempt caught a
variable-shadowing crash in the daemon — `r` reused for the toggle result —
whose fail-safe correctly restored everything within 1 s; fixed, hardened
fan-write path, rerun clean.) Do not run GameMode simultaneously (two profile
writers).

**Sustained-power tier (tested 2026-12-13 via desktop-terminal sudo):** boost off +
frequency cap, 12-thread 120 s burns, fan policy live. At **2.8 GHz cap**
(readback quantizes per-policy, burn avg 2769 MHz): fell from hot start to a
**73–75 °C plateau for ~95 s**, zero freq dips; fans AUTO for most of it.
At **2.5 GHz** (avg 2470 MHz): **66–67 °C plateau**, fans AUTO throughout.
vs uncapped Run B (97–100 °C): the cap, not the fan policy alone, is what meets
≤90 °C at 12 threads. Cost ≈15 % (2.8) / ≈24 % (2.5) all-core frequency.
Persistent form: `cpu-powercap.service` (oneshot at boot, after PPD;
boost=0 + `scaling_max_freq=2800000` all policies, written twice 2 s apart) —
installed via `~/powercap-install.sh` in a desktop terminal (verified:
`enabled`+`active`, boost=0, all policies 2800000). Revert:
`sudo systemctl disable --now cpu-powercap.service`, then
`echo 1 | sudo tee /sys/devices/system/cpu/cpufreq/boost` and
`powerprofilesctl set balanced`. Caveat: switching PPD profiles afterwards
rewrites `scaling_max_freq` — re-run `sudo systemctl restart cpu-powercap.service`
after profile switches. **Final proof with the service active** (12-thread,
120 s): peak **82.2 °C**, plateau **74–75 °C**, avgMHz 2769 in every sample
(zero throttle dips), GPU ≤47 °C, exactly **1 switch cycle** (anticipatory
MAX at 76.0 °C on fast rise → AUTO at 72.5 °C after) — all targets met.
(First test run produced no samples due to a bash `local`-expansion bug in
the sampler — reproduced, fixed, rerun; restore behavior was verified
correct even in the failed run.)

**Skipped:** package watts (RAPL/turbostat need root), room ambient (unmeasured),
audibility grading (user's ears at the MAX test), DKMS manual-PWM curves (MAX
works; not pursued), systemd autostart/watchdog for SIGKILL (documented above),
boost-off service (tier 2 in audit; unnecessary now that balanced + Smart fans
hold temps — install only if balanced idle still annoys, via desktop-terminal
sudo prompt), BIOS update (F.24 → check HP changelog first).
**Residual risk:** policy acts only while daemon+watchdog live (both must die
for fans to stay pinned at MAX — noisy, safe); RPM readback is broken so nobody
can verify RPM, only mode+temp;
12-thread sustained loads will still throttle near 100 °C (freq-held, no crash);
memory thrash stutters persist independently until RAM pressure eases.

## Re-verify after any change (30 s)

```
for f in /sys/class/hwmon/hwmon4/temp1_input /sys/class/hwmon/hwmon1/temp1_input \
         /sys/class/hwmon/hwmon5/fan1_input /sys/class/hwmon/hwmon5/fan2_input; do
  echo "$f=$(cat $f)"; done   # ÷1000 = °C for temp*_input
nvidia-smi --query-gpu=temperature.gpu,power.draw,clocks.sm,utilization.gpu --format=csv
powerprofilesctl get
```
Expected after the tiers above: idle ≤ ~65 °C, sustained all-core ≤ ~88 °C steady
(6 threads) with no 1.3 GHz throttle crashes.

Skipped / not checked: package power in watts (AMD RAPL/`turbostat` need root;
`sudo` is interactive-only here), room ambient, and fan audibility — see the F2 test.
