# Linux 620.85.02 — open kernel modules + closed RM core

Extracted (now deleted; contents re-listed from the `.run` archive index without extracting, then
re-extracted on demand by streaming — see doc 06 §2/§5).
`kernel-open/` (MIT/GPL): **449 `.c`/`.h` files (203 `.c` + 246 `.h`), 249,785 SLOC** — file counts per
component (files only, not dirs): nvidia-uvm 225, nvidia 106, common 67, nvidia-drm 44,
nvidia-modeset 5, nvidia-peermem 3 (verification-round note: these component counts sum to 450, one more than the 449 `.c`/`.h` headline — the extra entry's type was not recorded at extraction; flagged). The prebuilt installable mirror `kernel/` holds the same set
(494 entries). Prebuilt closed blobs: `kernel-open/nvidia/nv-kernel.o_binary` (ELF relocatable x86-64,
**not stripped: 21,000 symbols**, sha256 `4c9883c8…`; Ghidra: 16,003 procs, 44,145 strings, original
`src/…:line` paths intact) **and** `kernel-open/nvidia-modeset/nv-modeset-kernel.o_binary` (2,150,784 B,
not stripped, 3,727 symbols (2,562 global), sha256 `fadcd285…`; the modeset half of the closed RM —
surveyed at symbol level (doc 06 §5): 164 `rm_*` symbols (the same `rm_pvt_NV_ERR_*` diagnostic string
table as the KMD), a full DSC encoder (`DSC_GeneratePPS`, `DSC_PpsCalcRcParam`, …), a **software
floating-point implementation** (`f32_add`, `f32_mul`, `f32_to_f64`, …), display-timing/HDMI-packet
code (`NvTiming*`, `NvHdmiPkt*`, `minqp*`), and the nvkms EVO surface (`AllocateSurface`,
`AllocSwapGroup`, `AcquireSurface`, `NvHdmi*`). Deep analysis not needed — on this laptop the panel is
driven by the Vega iGPU, so this blob is outside the perf path.
**Scope note (verified, doc 06 §7c):** "closed" applies to this 620 `.run` package. In the matching
GitHub tag for the *running* driver (595.112.07) the same components are built from source —
`nv-kernel.o_binary` is a symlink to `src/nvidia/_out/.../nv-kernel.o`, and `src/` holds 3,284
`.c`/`.h` files / 1,966,348 SLOC. Binary analysis of the 620 blob therefore describes 620, while
any code changes belong in the 595.112.07 tree at `tools/src-595.112.07/`.

## RM core internal map (from embedded debug paths)

Top subsystems: `src/kernel/gpu` (28), `src/kernel/rmapi` (27), `src/kernel/mem_mgr` (27),
`src/kernel/gpu/mem_mgr` (+arch/blackwell), `src/kernel/diagnostics`, `src/kernel/gpu/fifo`,
`src/libraries/mmu`, `src/kernel/gpu/subdevice`, `src/kernel/gpu/gr`, `src/kernel/gpu/{nvlink,bus,mmu,disp,rc,mig_mgr,hwpm,gsp,conf_compute,perf}`.

## Perf / power / clock path (decompiled)

- `kperfPerfSetPowerstate_KERNEL` (0x307420, `src/kernel/gpu/perf/kern_perf_pwr.c`): checks
  `gpuIsGpuFullPower_IMPL`, then sends **NV2080_CTRL_CMD_PERF_SET_POWERSTATE (0x2080205b) as an RPC**
  via the GPU's RPC vtable, then `_kperfSendPostPowerStateCallback` + `gpuNotifySubDeviceEvent_IMPL(0x76)`.
  ⇒ On GSP GPUs (Turing+), power-state changes are RPCs to GSP firmware, not host code.
- `gpuGetGspClientRpc` (`src/kernel/gpu/gpu.c`): returns the GSP-RPC client object (offsets +0xa60/+0x188).
- `gpuBootGspRmProxy_IMPL`: boots the GSP RM proxy through the engine vtable.
- Perf control surface symbols: `RmRpcPerfGetCurrentPstate`, `rpcPerfGetLevelInfo_v2B_0D/v30_06`,
  `subdeviceCtrlCmdPerfGet/SetPowerstate`, `subdeviceCtrlCmdPerfGetLevelInfo_V2`,
  `cliresCtrlCmdSystemGetGpusPowerStatus`, `cliresCtrlCmdSystemNVPCFGetPowerModeInfo`,
  `cliresCtrlCmdSystem*PerfSensorCounters`, boost-group controls `cliresCtrlCmdSyncGpuBoost*`. 481 GSP symbols.

## Kernel module interface (from open source; subagent map)

- `nvidia.ko`: fops `nvidia_fops` (nv.c:262) → `nvidia_ioctl` (nv.c:2649), escapes in `nv-ioctl-numbers.h`
  (NV_ESC_RM_* 0x100+ go to the closed RM blob); mmap hot path `nv-mmap.c:647`; shrinker `nv-vm.c:342-520`.
- `nvidia-uvm.ko`: `uvm_ioctl` switch uvm.c:1011-1065 (MM_INITIALIZE, REGISTER_GPU_VASPACE, channels, …).
- `nvidia-drm.ko`: `nv_drm_ioctls[]` nvidia-drm-drv.c:1957; `nvidia-modeset.ko`: `nvkms_ioctl` nvidia-modeset-linux.c:2023.
- Module params: all `NVreg_*` in `nvidia/nv-reg.h:1060-1114`, incl. `NVreg_RegistryDwords` (feeds arbitrary
  RM registry keys, parsed os-registry.c:582), `InitializeSystemMemoryAllocations`, `DynamicPowerManagement`,
  `EnableMSI`, `EnablePCIeGen3`, `EnablePCIERelaxedOrderingMode`, `MemoryPoolSize`, `EnableStreamMemOPs`…
  UVM knobs: `uvm_perf_thrashing_*`, `uvm_perf_prefetch_*`, `uvm_perf_fault_*`, `uvm_channel_num_gpfifo_entries`,
  `uvm_page_table_location`, `uvm_cpu_chunk_allocation_sizes`, `uvm_global_oversubscription`…
- RM registry-key strings visible in the blob (feed via NVreg_RegistryDwords): `RmBootGspRmWithBoostClocks`,
  `RmCeEnableAutoConfig`, `RmCeUseGen4Mapping`, `EnableStreamMemOPs`, `RmAccessRegistry`, …

## User-mode (closed, stripped x86-64 ELFs)

61 versioned closed `*.so.620.85.02` incl. `libcuda.so` (101,136,808 B), `libnvidia-glvkspirv` (10,646,096 B),
`libnvidia-gpucomp` (130 MB, the shader compiler), `libnvidia-nvvm`, glcore (35,774,760 B) / glsi /
eglcore (33,248,816 B), ml, encode, opticalflow, allocator, ngx/dlssd.
Firmware: `firmware/gsp_tu10x.bin` (16,704,400 B), `gsp_ga10x.bin` (18,290,840 B),
`ucodes_tu10x.bin` (12,532,480 B), `ucodes_ga10x.bin` (56,128,512 B).

**Env knobs — now verified against the binaries (doc 07, method: `strings -a` on 7 libs + NVIDIA's own
`html/openglenvvariables.html`):** every knob previously listed here is present —
`__GL_SHADER_DISK_CACHE{,_PATH,_SIZE,_SKIP_CLEANUP,_READ_ONLY}` in **glcore + eglcore**,
`__GL_SYNC_TO_VBLANK`, `__GL_THREADED_OPTIMIZATIONS`, `__GL_VRR_ALLOWED`, `__GL_SINGLE_THREADED`,
`__NV_DISABLE_EXPLICIT_SYNC`, `__GL_YIELD`, `__GL_HEAP_ALLOC_LIMIT` (glcore only),
`__NV_PRIME_RENDER_OFFLOAD` (glcore, eglcore **and glsi**). Total knobs found in the binaries: **67**;
NVIDIA's HTML documents 22; **46 exist only in the binaries** (doc 07 lists all, per library).
Perf-relevant undocumented ones include `__GL_FORCE_DIRECT`, `__GL_CONSTANT_FRAME_RATE_HINT`,
`__GL_FLUSH_CONTROL`, `__GL_SHADER_DISK_CACHE_APP_NAME`, `__GL_SHADER_DISK_CACHE_FORMAT_COMPATIBILITY`,
`__NV_PRIME_RENDER_OFFLOAD_PROVIDER`, `__VK_ENABLE_DEVICE_GROUPS`, `__GL_APPLICATION_PROFILE`.

**Cache behaviour, from NVIDIA's own doc (doc 07 / §5 evidence):** cache is *always disabled for
indirect rendering, for setuid/setgid binaries, and by default for direct rendering as root*; cached
binaries are **driver-version specific** (a driver update forces recompiles); and — the exact failure
mode behind Valve's shader-cache report — *"if the default cache is used and
`__GL_SHADER_DISK_CACHE_SIZE` is set locally, any applications that subsequently run without setting
it will revert the cache to the default size and cause the cache to be wiped if it now goes over…
to increase the cache size globally, `__GL_SHADER_DISK_CACHE_SIZE` can be set in e.g. `~/.bashrc` or
`~/.profile`"*. The binary itself carries the matching message
`"program %d is being recompiled based on GL state, and was not found in the disk cache"` and
`"CreatePipeline: unexpected error writing compiled shader to the disk cache"`.

## Version caution

This tree is **620.85.02**; the user's laptop runs **nvidia-open 595.112.07** (verified live, doc 06 §3).
Source-level module patches must be built from the matching **595.112.07** tag of
github.com/NVIDIA/open-gpu-kernel-modules.

## CORRECTIONS (2026-12-13, doc 46)

1. **Param inventory was a sample**: live `/proc/driver/nvidia/params` has **44 entries**
   (verified line count), `modinfo` declares 52 parms (8 not exported). This doc named 8.
   All `NVreg_*`/UVM changes need a module reload — recorded for completeness, not as levers.
2. **Perf ctrl census** (source-verified): 16 `NV2080_CTRL_CMD_PERF_*` defined, 13 dispatched;
   `GET_LEVEL_INFO` v1 / `GPU_IS_IDLE` / `AGGRESSIVE_PSTATE_NOTIFY` are header-only in 595.
   The boost path is 3-layer (public `0x2080200a` → internal `0x20800a9a` BOOST_SET_2X →
   GSP), and the 2X struct's `NvBool flags` truncates BOOST_TO_MAX to boolean true.
3. `SET_AUX_POWER_STATE 0x20802092` and `0x20800a7f` are confirmed-defined (not merely inferred).
   RPC 172 `CTRL_PERF_LIMITS_SET_STATUS_V2` has no defined NV2080 ctrl ID in 595 headers.
4. `NVSMI_PSTATE_LOCK` gates one internal ML setter only — **not** locked clocks or persistence
   mode (doc 46 §2.2). Doc 02's `0x2080205b` wire behaviour is unchanged; the layering runs
   through the internal client (`pRmApi->Control`).

## Verification-round note (2026-12-27)
- The knob triple in the module-param section (67 found / 22 documented / 46 binary-only) does not
  reconcile with doc 07's own list (68 unique names: 21 `[D]` + 47 `[U]`); it closes only if the
  truncated `__VK_LAYER_NV_` grep artifact is excluded, which was never stated. Superseded by
  docs 40/41 (96 sites / 90 literals in five libs; 848/809 package-wide).
