# VoltageOS 17 for Xiaomi Redmi Note 10 5G / Redmi Note 10T 5G / POCO M3 Pro 5G (`camellia`)

Manifest repository, build guide, and device-specific change ledger for **Unofficial VoltageOS 6.4** (Android 17 / `cp2a`) on MediaTek MT6833 (`camellia` / `camellian` / `camelliap` / `camellianp`), built on top of [cristidclxvi](https://github.com/cristidclxvi)'s LineageOS 24.0 trees and [VoltageOS](https://github.com/VoltageOS).

**Latest Published Release:** [v6.4-20261227-0424](https://github.com/sksalapur/voltage_camellia/releases/tag/v6.4-20261227-0424) *(upcoming draft: `v6.4-20270101-1228`, not published yet)* · **Kernel Release:** [flux-6.6-v1.4](https://github.com/sksalapur/kernel_xiaomi_mt6833/releases/tag/flux-6.6-v1.4) · **Support:** [Telegram (`@camellia_builds_by_sks`)](https://t.me/camellia_builds_by_sks)  
**Upcoming Draft Build:** `voltage-6.4-camellia-20270101-1228-UNOFFICIAL` *(1 January 2027 · Security patch: 1 December 2026 — pending release approval; current OTA & public release remains `v6.4-20261227-0424`)*  
**Draft Build Kernel:** **`FLUX v1.4` `6.6.30-Flux-v1.4-g537a021e5a1f`** *(optional root zips: `FLUX-KSU v1.4` with `tiann/KernelSU v3.3.2`, `FLUX-SukiSU v1.4` with `SukiSU Ultra` + `SUSFS v2.4.0`)*

[![Telegram Support](https://img.shields.io/badge/Telegram_Support-Camellia_Lab-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/camellia_builds_by_sks)

> [!WARNING]
> **Testing Status (`v6.4-20270101-1228` draft & `FLUX 6.6 v1.4`):** Tested only on **`M2103K19I` (`camellia`, India)** so far. The `mtk_battery` fuel-gauge changes inside `FLUX 6.6 v1.4` (`537a021e5a1f`) are a **possible fix** for reported heavy-load drops to `1%` and have **not yet been tested on affected devices**. Only `FLUX-SukiSU` was individually boot-tested on `537a021e5a1f`; `FLUX-base` and `FLUX-KSU` are built from the same commit. Paid Amazon Prime Video and Netflix remain untested on this maintainer's device (verified on JioHotstar, Chrome `HW_SECURE_ALL`, and Prime Video trailer).

> [!NOTE]
> **Pending in Upcoming Draft `v6.4-20270101-1228` (since `v6.4-20261227-0424`):**
> - **Upgraded Kernel to `FLUX 6.6 v1.4` (`537a021e5a1f`, `278` modules):**
>   - Added `FLUX-SukiSU` variant (`SukiSU Ultra` + `SUSFS v2.4.0`, inline hooks, log disabled) and `CONFIG_DEBUG_INFO_BTF=y` (`/sys/kernel/btf/vmlinux`).
>   - Scheduler, compiler & memory tuning: `KCFLAGS="-march=armv8.2-a+lse -mtune=cortex-a76"` (`LTO_NONE` default; ThinLTO `__weak` GOT relocs fixed), `CONFIG_HZ=300`, EEVDF, `MTK_SCHED_VIP_TASK` on `EAS_5_5_1` (+ `vip_cfs_tick` guard), `CONFIG_ARM64_HW_AFDBM=y` (`lru_gen=0x0003`), `CONFIG_RCU_LAZY=y` + `CONFIG_RCU_NOCB_CPU_DEFAULT_ALL=y`, `transparent_hugepage=madvise`.
>   - **GPU tuning & hardening:** hardened `/proc/gpufreqv2/fix_custom_freq_volt` (returns `-22 EINVAL` instead of `BUG_ON(1)` panic, bounds clamps, signed deltas) and added `/proc/gpufreqv2/vgpu_offset` (`-6250..+2500`, step `625`) + `/proc/gpufreqv2/gpu_max_freq` (`0` or `390000..978000` kHz; stock default `955 MHz`) for [FLUX GPU Tuner `v1.0`](https://github.com/sksalapur/flux-gpu-tuner/releases/tag/v1.0).
>   - **Battery (`mtk_battery`) hardening** *(possible fix for heavy-load drops to `1%`; untested on affected devices)*: profile `0` fallback (`COSMX 68K`, ~`4893 mAh`), `sw_uisoc_timer_work_handler` `container_of` fix, division guards, `fg_c_soc` `[0,10000]` clamp, `lt_gap` floor `0.1% -> 0.4%`, dropped double `ui_soc/soc` scaling, daemon netlink ignore when `gm->algo.active`, `get_charger_vbat()` `/10` & `charger_dev_get_adc()` fixes, assigned `qmax_t_0ma*` clamps, `set_fg_bat_tmp_c_gap()`, ignored non-discharge `int2_l` deltas, `gm->algo.ui_soc` in `fgr_dlpt_sd_handler()`, `profile_p[-1]` (`high <= 0`) guard, and `car <= 0` in `coulomb_interrupt_lt_set()`.
>   - **Hardware/driver fixes & trims:** SD card `ocr-voltage 0x001f0000` + `GPIO4` CD pinmux + `bootdevice`/`externdevice` names; `camera_mem.ko`; `musb` `otg_port = 0`; `camellia_ft8722` `FTS_PATCH_COMERR_PM` + bootargs fixes; `camellia_nt36672c`/`spi-mt65xx` `irq_wake` & `spi4` IRQ flags; `sdcardfs` `-EEXIST` lock/cred & negative-lookup fixes (from `ChenXingHai / AstraCore-Kernel`); `mtk_sec_heap`, `ti-lmu-backlight-core`, `mtk_cooler_camellia`, `camellia_vcodec`, and `dvfsrc-helper` fixes; trimmed unused configs & 3 debug modules (`281 -> 278`).
> - **MIUI Camera `10×` Zoom Crash Fix (`e4cdcef`):** Set `vendor.camera.sensesr.bypass=1` and split it into `vendor_restricted_prop(vendor_camera_sensesr_prop)` (`sepolicy/vendor/`) so `com.android.camera` (`platform_app`) can read it instead of silently hitting `dontaudit` denial and throwing `8BclError` `SIGABRT` in `libsdk_sr.so`.
> - **Widevine L1 Live Blur Upgraded `v3` → `v5` + `EXPENSIVE_RENDERING` GPU Boost (`6415118`, `frameworks/native` `8dee51ffb3`):** Upgraded [`patches/frameworks_native/`](patches/frameworks_native/) to skip redundant `bltStream2.invalidate()` calls on unchanged 24 fps protected video frames (`171 → 99`, `-42%`; `GPUAUX` alloc/free `52/53 → 0/0`) and added `GPUBoostFreq` (`955 MHz` **only** during `EXPENSIVE_RENDERING`; `390 MHz` during plain overlay-only DRM playback) — lifting QS swipe blur over Widevine L1 video from `~45 fps` (`v3`) to **`~48–54 fps` (`v5`, stock GPU) / `~52–73 fps` (`~63 fps` avg with boost)**, zero flashes.
> - **Always-On Display (AOD) Defaulted OFF (`e4cdcef`):** Set `config_dozeAlwaysOnEnabled=false` in `FrameworksResOverlayCamellia` for `camellia`'s IPS LCD.

> [!NOTE]
> **Current Published OTA Release `v6.4-20261227-0424` (`FLUX v1.3` @ `d936539dd`):** Upgrades **`FLUX 6.6 v1.3`** to include the squashed single atomic Widevine L1 commit ([`e7a5ce910`](https://github.com/sksalapur/kernel_xiaomi_mt6833/commit/e7a5ce910) — adds stock BL31 `0xC20002B0` secure bank backup/restore `0x750`/`0x850` fixing stalls after screen lock/unlock, keeping `mtee_m4u_pm_get()`/`put()`), enables **flash-free true live `KawaseDualFilterV2` blur over Widevine L1 DRM video** on Mali-G57 MC2 (`ro.surface_flinger.protected_contents=true`, `ueventd.mtk.rc` `0660 system system` on `/dev/dma_heap/mtk_{svp,prot}_region*`, and [`patches/frameworks_native/`](patches/frameworks_native/) `mProtectedTextureCache`), **MP3 decoder crash fix** (`c2.mtk.mp3.decoder` dropped in favor of AOSP's decoder), and **`0.5x` animation scale defaults**.

> [!NOTE]
> **Previous OTA release `v6.4-20261225-0416` (`FLUX v1.2`):** Upgraded to **`FLUX 6.6 v1.2`** fixing **SD card initialization** (`cd-gpios = GPIO_ACTIVE_HIGH`, `sdcard-hlact = <0>`) plus `/devices/platform/11240000.mmc*` in `fstab.mt6833`, **excluded fingerprint navigation keys** (`uinput-fpc`/`uinput-goodix` — Power + Vol Down screenshots fix), **Bluetooth A2DP AAC VBR support**, **5 GHz DFS channel 100 refresh patch**, and **dead WAP APN proxy removal** (`10.1.89.130:8000`).

---

## Key Highlights *(Included Since Initial Release)*

Core device features built into every release of this ROM:

- **MIUI 14 Camera (`MiuiCamera`) + `Aperture` Dual Support:** Full MIUI 14 Camera (`V14.0.6.0.TKSINXM` — 48 MP main, 8 MP front, macro, portrait, 120 fps slow-motion `HSR_120`) integrated right alongside LineageOS `Aperture` (with macro/auxiliary lenses unlocked via `ApertureOverlayCamellia`).
- **Prebuilt IR Blaster App (`MiRemote`):** Ships Xiaomi's `MiRemote` app out of the box (since Play Store marks older MIUI IR apps incompatible on Android 17).
- **5G NR Standalone (SA) Support & SIM Hot-Swap:** Enables `config_telephony5gStandalone=true` plus the `mtk_5g_sa` boot helper (`AT+E5GOPT=7`) so 5G NR SA attaches reliably at boot without manual `*#*#4636#*#*` toggles (verified live on Jio True5G NR SA Band 78), alongside `config_hotswapCapable=true`.
- **Touchscreen Support in AOSP / VoltageOS Recovery:** Enables touchscreen input inside recovery-as-boot across **`NT36672C`**, **`NT36672D`**, and **`FT8722`** panels (`c4f935356` on `FLUX` 6.6 with 5 bundled recovery touch firmwares; `c88153013f53` on legacy 4.14), paired with the `minui` DRM connector/CRTC null-guard fix (`85bcd136` in `bootable/recovery`).
- **Widevine L1 (`SVP_ON_MTEE`) Hardware Playback & Live Blur (`FLUX 6.6 v1.3`):** End-to-end hardware secure decode (`c2.mtk.avc.decoder.secure`, `c2.mtk.vp9.decoder.secure`) and protected overlay display on MIUI 14 firmware (`V14.0.6.0.TKSMIXM`), including screen-lock/unlock survival (`e7a5ce910`), paired with flash-free live `KawaseDualFilterV2` blur over DRM video (Quick Settings, Volume slider, and PiP — via `ro.surface_flinger.protected_contents=true`, `ueventd.mtk.rc` `0660 system system`, and `patches/frameworks_native/`). Verified live on `M2103K19I` across JioHotstar *Avengers: Endgame* (`1280x720`, `crypto=1`, `1493/1481` frames + 15–22s lock/unlock), Chrome (`HW_SECURE_ALL` AVC & VP9), and standalone `SurfaceView`, with MIUI 14 Camera unaffected.

---

## Why `FLUX` 6.6 Is a Huge Upgrade Over the Previous 4.14 Build

This release replaces the aging **Linux 4.14** kernel with **`FLUX` (Linux 6.6.30)** — tuned specifically for `camellia` with factory debug bloat stripped. Here is what that actually changes in day-to-day use (even if you don't care about kernel internals):

- **Smoother scrolling, app switching & Quick Settings:** Linux 6.6's **EEVDF** scheduler, faster `300 Hz` timer tick, **`schedutil`** default (A/B benchmark winner; MediaTek `cpufreq_sugov_ext.ko` bundled optional), live **`/dev/cpuctl` uclamp** (fixing Android 11 `schedtune` leftovers), and our open-source **ADPF (`AdpfMtkBridge`)** boost the exact UI thread you're interacting with before frames drop — then relax when idle.
- **Much newer GPU driver (`Mali r32p1` → `r49p1`):** 17 releases newer ARM Mali Valhall graphics driver for better frame pacing, Vulkan support, and fewer stalls.
- **Better multitasking on 6 GB RAM:** **MGLRU** memory management plus **two-stage ZRAM compression** (`lz4` for speed + `zstd` to compress idle apps more tightly) holds more background apps open.
- **Snappier 5G & Wi-Fi:** **BBR** congestion control + **FQ** packet pacing (plus `CAKE` & native **WireGuard**) cut latency spikes and bufferbloat on mobile data and Wi-Fi.
- **Charging Control, `fastbootd`, security & storage:** Fixed `battery-manager` Charging Control (`charge_enabled` bypass + `fast_charge`), built-in **`fastbootd`** inside `boot.img`, active **`dvfsrc_req_ddr_opp`** DRAM bandwidth scaling, native **exFAT**, compressed **F2FS/EROFS**, **`io_uring`**, and modern ARM64 mitigations (**kCFI**, **BTI**, **PTR_AUTH**, **MTE**, **LSE atomics**).

### Verified On-Device Metrics (`M2103K19I`)

| Metric | Baseline `6.6.30-4k` | **`FLUX-base` (`6.6.30-Flux`)** | Result |
| --- | --- | --- | --- |
| Kernel `Image` / `Image.gz` | `31M` / `13M` | **`29M` / `12M`** | **-4.5% / -6.9% smaller** |
| **SystemUI Janky frames** | `15.75%` (`276/1752`) | **`5.19%` (`89/1715`)** | **-67.0% (3.0× fewer)** |
| **Janky frames (legacy)** | `36.42%` | **`14.99%`** | **-58.8% (2.4× fewer)** |
| Frame time **p50 / p90 / p95 / p99** | `14 / 38 / 57 / 97 ms` | **`10 / 31 / 34 / 81 ms`** | **-28.6% p50 / -40.4% p95** |
| Missed Vsync / Slow UI / Slow draw | `63 / 221 / 176` | **`32 / 66 / 43`** | **-49% / -70% / -76%** |
| GPU `4950ms` fence timeouts | `102` | **`52`** *(down to `18` post-flash)* | **-49% to -82%** |
| Settings cold launch (`am start -W`) | `497ms` | **`431–475ms`** (avg `453ms`) | **~9% faster** |
| Runtime crashes / device AVCs | `0` | **`0`** | Clean (`Enforcing`) |

> *Metrics above were measured apples-to-apples against the unoptimized `6.6.30-4k` factory-debug baseline on `M2103K19I`. Over the previous `v6.4-20261217-0213` (`4.14.357`) release, you also gain EEVDF, Mali `r49p1`, MGLRU, `zstd` multi-comp ZRAM, BBR/FQ, WireGuard, native exFAT, `dvfsrc`, `AdpfMtkBridge`, and working `uclamp`.*

---

## Supported Models

| Model | Market Name | SKU |
|---|---|---|
| M2103K19C | Redmi Note 10 5G (CN) | `camellia` |
| M2103K19I | Redmi Note 10T 5G (IN) | `camellia` |
| M2103K19G | Redmi Note 10 5G (Global) | `camellian` |
| M2103K19PI | POCO M3 Pro 5G (IN) | `camelliap` |
| M2103K19PG | POCO M3 Pro 5G (Global) | `camellianp` |

---

## VoltageOS 6.4 Test Status

| Model | Device | SKU | Status on this release |
|---|---|---|---|
| M2103K19I | Redmi Note 10T 5G (India) | `camellia` | **Tested** |
| M2103K19C | Redmi Note 10 5G (China) | `camellia` | Unverified |
| M2103K19G | Redmi Note 10 5G (Global) | `camellian` | Unverified |
| M2103K19PI | POCO M3 Pro 5G (India) | `camelliap` | Unverified |
| M2103K19PG | POCO M3 Pro 5G (Global) | `camellianp` | Unverified |

Only M2103K19I has been tested on VoltageOS 6.4. M2103K19C was tested previously by cristidclxvi on the upstream LineageOS bring-up; this does not constitute a test of this VoltageOS release.

### Hardware notes and known issues
- **Quick Settings Blur FPS over Widevine L1 Video (DRM playback only):** True live `KawaseDualFilterV2` blur over active Widevine L1 DRM video works with zero flashes (QS, Volume slider, and PiP). On current published `v6.4-20261227-0424` (`v3` patch), QS drag drops to **~45 fps** during DRM video; upcoming draft `v6.4-20270101-1228` upgrades to `v5` (`frameNumber` reuse) + `EXPENSIVE_RENDERING` `955 MHz` GPU boost, lifting it to **`~48–54 fps` (stock GPU) / `~52–73 fps` (`~63 fps` avg)**. Normal non-DRM Quick Settings stays at 90 fps.
- NFC hardware is absent on `camellia` (China/India) and `camelliap` (India); this is expected, not a ROM bug. Global `camellian` and `camellianp` have NFC hardware, but global NFC is untested on Android 17.
- MIUI Camera is verified on M2103K19I. It has not been independently verified on `camelliap` or `camellianp`.
- FM Radio is untested on VoltageOS 6.4.
- DT2W immediately after DT2S may not register; wait approximately 0.6 seconds after the screen turns off.

## What Works (Tested on `M2103K19I`)

- **Boot & Security:** Enforcing SELinux, VoltageOS recovery with MT6833 DRM guard & Novatek/FocalTech recovery touchscreen support
- **Telephony & 5G:** 5G NR SA/NSA (`mtk_5g_sa` `AT+E5GOPT=7` + `config_telephony5gStandalone=true`, verified live on Jio True5G NR SA Band 78), LTE, VoLTE (`com.mediatek.ims`, `ccmni0` `NrQos`), dual-SIM & `config_hotswapCapable=true`
- **Connectivity:** Wi-Fi 2.4/5 GHz (stale DFS ch100 refresh patch), Wi-Fi hotspot (single-band repeater sharing), Bluetooth + **LHDC V5** (`persist.bluetooth.a2dp_aac.vbr_supported=true`), dead WAP APN proxy (`10.1.89.130:8000`) excluded, GPS/GNSS
- **Storage & Input (`FLUX v1.2`):** SD card initialization & `vold` mounting fixed (`cd-gpios = GPIO_ACTIVE_HIGH`, `sdcard-hlact = <0>`, `/devices/platform/11240000.mmc*`), fingerprint navigation keys excluded (`uinput-fpc`, `uinput-goodix` — Power + Vol Down screenshots fixed)
- **Cameras:** Full **MIUI 14 Camera** (`MiuiCamera` from `V14.0.6.0.TKSINXM`: 48 MP main, 8 MP front, macro, portrait, 120 fps slow-motion `HSR_120`) alongside **LineageOS `Aperture`** (macro auxiliary camera unlocked via `ApertureOverlayCamellia`)
- **Hardware & Power:** Side fingerprint sensor, auto-brightness (fixed `0–255` curve), 90 Hz / 60 Hz display, HBM / LiveDisplay Outdoor mode, Charging Control (`charge_enabled` bypass, `0` `LineageHealth` errors) & `fast_charge` toggle (QC 2.0 `9 V` `ac/VOLTAGE_MAX=9000000` verified live at `79%` SoC), OTG host sleep USB fix (`host-suspend-disable;`), hardware sensors, IR blaster (`consumerir` HAL + prebuilt `MiRemote`).
- **Kernel & Performance (`FLUX 6.6 v1.4` in draft `v6.4-20270101-1228`; `v1.3` in published `v6.4-20261227-0424`):** `6.6.30-Flux-v1.4-g537a021e5a1f` (`278` modules + `5` recovery touch firmwares, `CONFIG_DEBUG_INFO_BTF=y`, `HZ=300`, EEVDF, `MTK_SCHED_VIP_TASK`, `HW_AFDBM`, `RCU_LAZY` + `RCU_NOCB_CPU_DEFAULT_ALL`, `THP=madvise`, `schedutil` default / `cpufreq_sugov_ext.ko` optional, `BBR`/`FQ`, MGLRU `0x0003`, `lz4` + idle `zstd` multi-comp ZRAM, `vgpu_offset` / `gpu_max_freq` / hardened `fix_custom_freq_volt`, `AdpfMtkBridge` + `ADPF_DEFAULT` + `EXPENSIVE_RENDERING` `GPUBoostFreq`, live `/dev/cpuctl` `uclamp`, `dvfsrc_req_ddr_opp`, `fastbootd` inside `boot.img`, `CONFIG_KALLSYMS_ALL=y`)
- **Root Options:** Ships unrooted (**`FLUX-base`**). Patch `boot.img` with **Magisk / APatch**, **or** flash **`FLUX-camellia-6.6-ksu-v1.4-AnyKernel3.zip`** (`tiann/KernelSU v3.3.2`) or **`FLUX-camellia-6.6-sukisu-v1.4-AnyKernel3.zip`** (`SukiSU Ultra` + `SUSFS v2.4.0`). *(Use matching `v1.3` zips when on `v6.4-20261227-0424`. Do **not** patch `boot.img` using KernelSU/KSU-Next/ReSukiSU Manager apps — non-GKI `6.6.30-Flux` kernel.)*

---

## Repository Map

All forked platform, device, kernel, and camera trees live on branch **`voltage-17`** under [`sksalapur`](https://github.com/sksalapur):

| Tree Path | Repository | Summary of Changes |
|---|---|---|
| `device/xiaomi/camellia` | [android_device_xiaomi_camellia](https://github.com/sksalapur/android_device_xiaomi_camellia) | VoltageOS 17 (`cp2a`) bring-up (`d036f10`), `FLUX` 6.6 integration, `fastbootd`, `AdpfConfig` (`powerhint.json`), `/dev/cpuctl` `task_profiles.json` override, `mlstrustedsubject`/`setsched`/`sys_nice` & `primary_chg` sepolicy, `ueventd` `battery-manager` charging control, `mtk_5g_sa` NR SA helper, `config_hotswapCapable`, QS blur/SF tuning, `MiRemote`, `MiuiCamera` hooks, `11240000.mmc*` fstab entry, `excluded-input-devices.xml`, `a2dp_aac.vbr_supported=true` |
| `device/xiaomi/miuicamera-camellia` | [android_device_xiaomi_miuicamera-camellia](https://github.com/sksalapur/android_device_xiaomi_miuicamera-camellia) | MIUI 14 Camera Android 17 integration, `Surface::connect` vtable analysis, `classes4.dex` stubs, SELinux `platform_app` policy, `ApertureOverlayCamellia` |
| `kernel_camellia_6.6` *(prebuilt for `FLUX`)* | [kernel_xiaomi_mt6833](https://github.com/sksalapur/kernel_xiaomi_mt6833) (`camellia-6.6`) | **`FLUX` `6.6.30` (`flux-6.6-v1.4` @ `537a021e5a1f` for draft `20270101-1228`; `v1.3` @ `d936539dd` for published `20261227-0424`)** — `flux.config`, `BTF`, `SUSFS v2.4.0` (`FLUX-SukiSU`), `HW_AFDBM`/`RCU_LAZY`/`VIP_TASK`/`THP=madvise`, `vgpu_offset` & `gpu_max_freq` ([flux-gpu-tuner `v1.0`](https://github.com/sksalapur/flux-gpu-tuner/releases/tag/v1.0)), experimental `mtk_battery` hardening, Widevine L1 (`e7a5ce910`), SD card & `sdcardfs` fixes, `278` modules |
| `kernel/xiaomi/camellia` *(legacy 4.14 fallback)* | [android_kernel_xiaomi_camellia](https://github.com/sksalapur/android_kernel_xiaomi_camellia) | `4.14.357-openela` + Linux 5.10 BPF + `CONFIG_KALLSYMS_ALL=y`, APatch compat, LLVM incremental fix, NT36672C/FT8722 recovery touch |
| `kernel/xiaomi/vendor` | [android_kernel_modules_xiaomi_camellia](https://github.com/sksalapur/android_kernel_modules_xiaomi_camellia) | Out-of-tree MT6833 Wi-Fi/BT/GPS/FM/WMT/FEM connectivity kernel modules |
| `vendor/mediatek/ims` | [android_vendor_mediatek_ims](https://github.com/sksalapur/android_vendor_mediatek_ims) | Unified prebuilt MediaTek IMS (`com.mediatek.ims`) for VoLTE |
| `device/mediatek/sepolicy_vndr` | [android_device_mediatek_sepolicy_vndr](https://github.com/sksalapur/android_device_mediatek_sepolicy_vndr) | Switch `libperfmgr` sepolicy include path from Lineage to Voltage |
| `vendor/voltage` | [vendor_voltage](https://github.com/sksalapur/vendor_voltage) | Drop obsolete `privacy/discrete_history_ops_cslist` from `SimpleDeviceConfig` (`AppOpHistoricalRegistry` boot warning fix) |
| `bootable/recovery` | [bootable_recovery](https://github.com/sksalapur/bootable_recovery) | `minui`: guard null connector/CRTC and free connectors in `DisableNonMainCrtcs` |
| `frameworks/av` | [frameworks_av](https://github.com/sksalapur/frameworks_av) | MediaTek Codec2 `dequeueBuffer` release-fence FD leak fix |
| `hardware/interfaces` | [hardware_interfaces](https://github.com/sksalapur/hardware_interfaces) | Allow Xiaomi MultiHAL vendor sensor type `75` without aborting |
| `hardware/voltage/interfaces` | [hardware_voltage_interfaces](https://github.com/sksalapur/hardware_voltage_interfaces) | Configurable sysfs HBM enable value (`2`/`3`) for LiveDisplay `SunlightEnhancement` + open-source `AdpfMtkBridge.h` for MTK `ioctl_powerhal_adpf` |
| `packages/apps/FMRadio` | [packages_apps_FMRadio](https://github.com/sksalapur/packages_apps_FMRadio) | Fix LP64 `RDSData_Struct` size mismatch for FM RDS |
| `packages/modules/Bluetooth` | [packages_modules_Bluetooth](https://github.com/sksalapur/packages_modules_Bluetooth) | MTK sniff-subrating guard, stray HCI event filter, multipoint A2DP reconnect |
| `packages/modules/Wifi` | [packages_modules_Wifi](https://github.com/sksalapur/packages_modules_Wifi) | MTK `configureChip` quirk, country-code HAL fallback, SoftAP/STA channel sharing |
| `frameworks/native` | [`patches/frameworks_native/`](patches/frameworks_native/) | Lazily cache protected external textures in `SkiaRenderEngine` (`mProtectedTextureCache`, 2 files, generic AOSP fix — cuts `GPUAUX` alloc/free from `52/53` to `0/0` during live blur over Widevine L1, zero flashes) |
| `external/wpa_supplicant_8` | [`patches/external_wpa_supplicant_8/`](patches/external_wpa_supplicant_8/) | Refresh stale cached channel list after vendor country-code update (5 GHz DFS ch100 fix) |
| `vendor/apn` | [`patches/vendor_apn/`](patches/vendor_apn/) | Drop dead WAP proxy `10.1.89.130:8000` (`default,supl`) |
| `hardware/mediatek` | [LineageOS/android_hardware_mediatek](https://github.com/LineageOS/android_hardware_mediatek) | Unmodified `lineage-24.0` upstream MediaTek HAL interfaces |

> **Private proprietary repositories:** `vendor/xiaomi/camellia` ([proprietary_vendor_xiaomi_camellia](https://github.com/sksalapur/proprietary_vendor_xiaomi_camellia)) and `vendor/xiaomi/miuicamera-camellia` ([proprietary_vendor_xiaomi_miuicamera-camellia](https://github.com/sksalapur/proprietary_vendor_xiaomi_miuicamera-camellia)) remain private. Their two entries are commented out in the public `camellia.xml`. Builders with authorized access may uncomment them. Public builders must leave them commented and prepare/extract the required blobs from stock MIUI 14 Android 13 (`V14.0.x` / `V14.0.6.0`) firmware for the target SKU instead.

---

## Build Instructions

1. **Initialize VoltageOS 17:**
   ```bash
   mkdir voltage-17 && cd voltage-17
   repo init -u https://github.com/VoltageOS/manifest.git -b 17 --git-lfs
   ```
2. **Download the local manifest:**
   ```bash
   mkdir -p .repo/local_manifests
   curl -fsSL https://raw.githubusercontent.com/sksalapur/voltage_camellia/voltage-17/local_manifests/camellia.xml -o .repo/local_manifests/camellia.xml
   ```
3. **Before repo sync, verify the manifest and prepare proprietary blobs.** The two private project entries are commented out in the public manifest. Leave them commented for unauthenticated public builds; builders with authorized access may uncomment them. Public builders must obtain matching stock MIUI 14 Android 13 (`V14.0.x` / `V14.0.6.0`) firmware for the target SKU and prepare the vendor blob source locally. Do not expect private repositories to sync without authorization.
4. **Synchronize sources only after the manifest and firmware/blob preparation:**
   ```bash
   repo sync -c --no-clone-bundle --no-tags -j$(nproc)
   ```
   Then apply the 3 platform patches from `voltage_camellia/patches/`:
   ```bash
   git clone --depth=1 -b voltage-17 https://github.com/sksalapur/voltage_camellia.git /tmp/voltage_camellia
   git -C frameworks/native am /tmp/voltage_camellia/patches/frameworks_native/*.patch
   git -C external/wpa_supplicant_8 apply /tmp/voltage_camellia/patches/external_wpa_supplicant_8/*.patch
   git -C vendor/apn am /tmp/voltage_camellia/patches/vendor_apn/*.patch
   ```
5. **Extract blobs (public builders).** After sync, use the device tree's `extract-files.py` workflow with the prepared stock MIUI 14 firmware/device source to populate `vendor/xiaomi/camellia` and `vendor/xiaomi/miuicamera-camellia`. Do not redistribute proprietary blobs unless authorized.
6. **Clone Clang `r383902` (required for the 4.14 kernel):**
   ```bash
   git clone --depth=1 -b android-12.1.0_r27 \
     https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86 \
     prebuilts/clang/host/linux-x86-r383902
   touch prebuilts/clang/host/linux-x86-r383902/.find-ignore
   ```
7. **Build:**
   ```bash
   source build/envsetup.sh
   lunch voltage_camellia-cp2a-userdebug
   mka bacon
   ```

## Flashing VoltageOS 6.4 (clean flash)

Required firmware: stock MIUI 14 Android 13 (`V14.0.x` / `V14.0.6.0`). This device uses recovery-as-boot: recovery is included in `boot.img`; there is no separate `recovery.img` or `vendor_boot.img`.

Use the matching images from the [VoltageOS 6.4 release (`v6.4-20261227-0424`)](https://github.com/sksalapur/voltage_camellia/releases/tag/v6.4-20261227-0424):

```bash
fastboot flash dtbo dtbo.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
fastboot flash vbmeta_vendor vbmeta_vendor.img
fastboot flash boot boot.img
fastboot reboot recovery
```

In VoltageOS Recovery:
1. Select **Factory Reset -> Format data / factory reset** *(only for clean flash from MIUI / another ROM; **upgrading from any earlier `v6.4` build** — `v6.4-20261223-1654`, `v6.4-20261223-1259`, `v6.4-20261222-0746`, or `v6.4-20261217-0213` — can dirty flash via `adb sideload` directly with no data wipe! Always flash the full ROM zip before using AnyKernel3 zips)*.
2. Select **Apply update -> Apply from ADB** and run:
   ```bash
   adb sideload voltage-6.4-camellia-20261227-0424-UNOFFICIAL.zip
   ```
3. At the post-sideload A/B prompt, select **No** for Vanilla without GApps or the preferred **Sandboxed Google Play** route. Boot Android and install the GrapheneOS App Store; use its Setup Wizard offer to install Sandboxed Google Play.
4. Select **Yes** only if immediately sideloading **MindTheGapps (Android 17, ARM64)** after recovery reboots. Then select Apply update -> Apply from ADB, sideload MindTheGapps, and reboot system.

### Rooting (`FLUX-base` vs. `FLUX-KSU`)
- **Magisk / APatch:** Patch `boot.img` from this exact release (`CONFIG_KALLSYMS_ALL=y` is enabled) and flash it via `fastboot flash boot <patched.img>`.
- **KernelSU (`FLUX-KSU`):** First boot into VoltageOS 6.4 (`FLUX-base`), then reboot to recovery and sideload **`FLUX-camellia-6.6-ksu-v1.3-AnyKernel3.zip`**. Install **official KernelSU Manager (`me.weishu.kernelsu` v3.3.2)**. *(Ignore the harmless v3.0+ GKI notice inside the app — `FLUX-KSU` is compiled from source for `camellia`.)*
- **Do NOT patch `boot.img` using KernelSU / KernelSU-Next / ReSukiSU Manager apps** — `6.6.30-Flux` is a custom non-GKI kernel (`CONFIG_MODVERSIONS=y`).

**Never combine Sandboxed Google Play with MindTheGapps. Choose one method only.** MindTheGapps must be installed before the first Android boot. The ROM is testkey-signed: keep the bootloader unlocked and never relock it. Verify downloaded files using the release SHA-256 checksums.

### Updates / OTA

Starting with **`v6.4-20261223-1654`**, **OTA updates are supported** via **Settings → System → System updates** (backed by [`ota/camellia.json`](https://raw.githubusercontent.com/sksalapur/voltage_camellia/voltage-17/ota/camellia.json) and GitHub Releases). Existing builds earlier than `1654` need one manual sideload to get the Updater app; every release after that arrives automatically in System updates. *(Note: OTA updates replace `boot.img` with unrooted `FLUX-base`, so `FLUX-KSU` / Magisk / APatch users should re-flash their root zip/boot image after updating.)*

---

## GPLv2 Kernel Sources

- **`FLUX` 6.6 kernel source, branch `camellia-6.6`:** https://github.com/sksalapur/kernel_xiaomi_mt6833/tree/camellia-6.6
- **Exact `FLUX` 6.6 commit used for this release:** https://github.com/sksalapur/kernel_xiaomi_mt6833/commit/d936539dd07cf79d0d6e095a93a668d7be5f4a50 *(atomic Widevine L1 commit: [`e7a5ce910`](https://github.com/sksalapur/kernel_xiaomi_mt6833/commit/e7a5ce910))*
- **`FLUX` 6.6 GPL-2.0 license:** https://github.com/sksalapur/kernel_xiaomi_mt6833/blob/camellia-6.6/COPYING
- **Legacy 4.14 kernel source, branch `voltage-17`:** https://github.com/sksalapur/android_kernel_xiaomi_camellia/tree/voltage-17
- **Connectivity kernel modules (4.14):** https://github.com/sksalapur/android_kernel_modules_xiaomi_camellia/tree/voltage-17

## Credits & Acknowledgments

- **[SantiPT007](https://github.com/SantiPT007)** — Primary author of [`SantiPT007/kernel_xiaomi_mt6833`](https://github.com/SantiPT007/kernel_xiaomi_mt6833) (`camellia-6.6-r2.0`): MT6833 Linux 6.6 GKI bring-up, `SUSFS v2.4.0` integration, `EXTRA_CONFIG`, panel/touch/HBM/battery/audio/BPF fixes, and packaging scripts powering **`FLUX`**.
- **[_aLpHa](https://github.com/aLpHa-Git-69/kernel_xiaomi_mt6833_66)** — USB OTG deferral, `mt6360_pmu_chg` OTG boost, `AW87559` preset loader, `camera_mem`, SD card `mmc1`, `FTS_PATCH_COMERR_PM`, and BPF/config fixes.
- **[ChenXingHai / AstraCore-Kernel](https://github.com/chenggenh01-create/AstraCore-Kernel)** — `sdcardfs` `sdcardfs_create()` unlock/cred fix (`b5232e5a8f`).
- **[tiann & KernelSU contributors](https://github.com/tiann/KernelSU)** — Official upstream KernelSU (`v3.3.2`) powering the optional `FLUX-KSU` zip.
- **[SukiSU-Ultra](https://github.com/SukiSU-Ultra/SukiSU-Ultra)** & **`simonpunk` (`SUSFS v2.4.0`)** — Built-in root & SUSFS powering the optional `FLUX-SukiSU` zip.
- **[osm0sis](https://github.com/osm0sis)** — [AnyKernel3](https://github.com/osm0sis/AnyKernel3) installer framework.
- **[cristidclxvi](https://github.com/cristidclxvi)** — LineageOS 23.2 & 24.0 base device tree, 4.14.357-openela kernel + Linux 5.10 BPF backport, MT6833 connectivity kernel modules, MediaTek IMS fork, platform patches, hardware notes, and upstream fixes ported here (`excluded-input-devices.xml` for Power + Vol Down screenshots, Bluetooth A2DP AAC VBR support, and dead WAP APN proxy removal).
- **[Wmakes](https://github.com/Wmakes)** — `external/wpa_supplicant_8` stale channel-list refresh patch (5 GHz DFS channel 100 fix) and Linux 6.6 SD card compatibility report ([`SantiPT007/kernel_xiaomi_mt6833#1`](https://github.com/SantiPT007/kernel_xiaomi_mt6833/issues/1)).
- **[PawelKowalsky](https://github.com/PawelKowalsky)** — Bug report leading to the Bluetooth A2DP AAC VBR fix.
- **[dm700-devs](https://github.com/dm700-devs/device_xiaomi_camellia)** — `rio004`, `bengris32`, `Zinadin Zidan`, `SahilSonar`, `Matsvei Niaverau`, `Jerry Zhang`, `Arne Coucheron`, and `Arian`.
- **[fieldmar](https://github.com/fieldmar)** — VoLTE IMS fix, `gold` Wi-Fi/BT firmware, Codec2 fence-leak patch, MP3 decoder crash fix (`c2.mtk.mp3.decoder` removal), and Wi-Fi repeater hotspot.
- **[Clément Songis](https://github.com/clement-songis)** — Charging control, fast charge, zram writeback/lmkd tuning, A2DP reconnect fix, and `camellian` NFC testing.
- **[Sushrut1101](https://github.com/Sushrut1101)** & **[PawelKowalsky](https://github.com/PawelKowalsky)** — Firmware selection & testing on POCO M3 Pro 5G (formerly `kasowskipawel-hub`, also verified `fieldmar`'s MP3 decoder fix).
- **[Aryan Sinha (techyminati)](https://github.com/techyminati)** — `android_vendor_mediatek_ims` unified MTK IMS package.
- **[VoltageOS](https://github.com/VoltageOS)** & **[LineageOS](https://github.com/LineageOS)** — ROM sources, recovery, and MediaTek common HALs.
- **Xiaomi / MiCode (`camellian-t-oss`)** — Stock kernel sources, MIUI 14 `V14.0.6.0` blobs, `MiRemote`, and `MiuiCamera`.
- **Google Antigravity** — Development assistance with debugging, scripting, and documentation.
