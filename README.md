# VoltageOS 17 for Xiaomi Redmi Note 10 5G / Redmi Note 10T 5G / POCO M3 Pro 5G (`camellia`)

Manifest repository, build guide, and device-specific change ledger for **Unofficial VoltageOS 17** (`voltage-6.4`, Android 17 / `cp2a`) on MediaTek MT6833 (`camellia` / `camellian` / `camelliap` / `camellianp`), built on top of [cristidclxvi](https://github.com/cristidclxvi)'s LineageOS 24.0 trees and [VoltageOS](https://github.com/VoltageOS).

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

## What Works (Tested on `M2103K19I`)

- **Boot & Security:** Enforcing SELinux, VoltageOS recovery with MT6833 DRM guard & Novatek/FocalTech recovery touchscreen support
- **Telephony & 5G:** 5G NR SA/NSA (`mtk_5g_sa` `AT+E5GOPT=7` + `config_telephony5gStandalone=true`, verified live on Jio True5G NR SA Band 78), LTE, VoLTE (`com.mediatek.ims`, `ccmni0` `NrQos`), dual-SIM & `config_hotswapCapable=true`
- **Connectivity:** Wi-Fi 2.4/5 GHz, Wi-Fi hotspot (single-band repeater sharing), Bluetooth + **LHDC V5**, GPS/GNSS
- **Cameras:** Full **MIUI 14 Camera** (`MiuiCamera` from `V14.0.6.0.TKSINXM`: 48 MP main, 8 MP front, macro, portrait, 120 fps slow-motion `HSR_120`) alongside **LineageOS `Aperture`** (macro auxiliary camera unlocked via `ApertureOverlayCamellia`)
- **Hardware & Power:** Side fingerprint sensor, auto-brightness, 90 Hz / 60 Hz display, HBM / LiveDisplay Outdoor mode, 18 W USB-C PD charging, fast charge & bypass charging control, hardware sensors, IR blaster (`consumerir` HAL + prebuilt `MiRemote`)
- **Root-ready Kernel:** Linux `4.14.357-openela` with Linux 5.10 BPF backport, `CONFIG_KALLSYMS_ALL=y`, and APatch/KernelPatch 4.14 compatibility (ROM ships unrooted; APatch patching supported directly on `boot.img`)

### Minor Known Behaviors
- **Double-Tap-to-Wake right after Double-Tap-to-Sleep:** Waiting ~0.6 s after the screen goes off allows DT2W to trigger cleanly; tapping immediately (< ~0.55 s) lands inside Android's 400 ms `ColorFade` screen-off animation + panel `120 ms` sleep + `nvt_ts_tp_suspend()` (`0x13`) transition before touch wakeup gestures arm.
- **QS Pulldown Live Blur:** VoltageOS enables live cross-window/shade blur (`TARGET_ENABLE_BLUR=true`) on the 2-core Mali-G57 MC2 at 90 Hz (`debug.sf.enable_gl_backpressure=1`), which can cause occasional frame drops on rapid shade swipes.

---

## Repository Map

All forked platform, device, kernel, and camera trees live on branch **`voltage-17`** under [`sksalapur`](https://github.com/sksalapur):

| Tree Path | Repository | Summary of Changes |
|---|---|---|
| `device/xiaomi/camellia` | [android_device_xiaomi_camellia](https://github.com/sksalapur/android_device_xiaomi_camellia) | VoltageOS 17 (`cp2a`) bring-up, `mtk_5g_sa` NR SA helper, `config_hotswapCapable`, prebuilt `MiRemote`, `MiuiCamera` hooks, maintainer `SettingsOverlay` |
| `device/xiaomi/miuicamera-camellia` | [android_device_xiaomi_miuicamera-camellia](https://github.com/sksalapur/android_device_xiaomi_miuicamera-camellia) | MIUI 14 Camera Android 17 integration, `Surface::connect` vtable analysis, `classes4.dex` stubs, SELinux `platform_app` policy, `ApertureOverlayCamellia` |
| `kernel/xiaomi/camellia` | [android_kernel_xiaomi_camellia](https://github.com/sksalapur/android_kernel_xiaomi_camellia) | `4.14.357-openela` + Linux 5.10 BPF + `CONFIG_KALLSYMS_ALL=y`, APatch compat, LLVM incremental fix, NT36672C/FT8722 recovery touch |
| `kernel/xiaomi/vendor` | [android_kernel_modules_xiaomi_camellia](https://github.com/sksalapur/android_kernel_modules_xiaomi_camellia) | Out-of-tree MT6833 Wi-Fi/BT/GPS/FM/WMT/FEM connectivity kernel modules |
| `vendor/mediatek/ims` | [android_vendor_mediatek_ims](https://github.com/sksalapur/android_vendor_mediatek_ims) | Unified prebuilt MediaTek IMS (`com.mediatek.ims`) for VoLTE |
| `device/mediatek/sepolicy_vndr` | [android_device_mediatek_sepolicy_vndr](https://github.com/sksalapur/android_device_mediatek_sepolicy_vndr) | Switch `libperfmgr` sepolicy include path from Lineage to Voltage |
| `vendor/voltage` | [vendor_voltage](https://github.com/sksalapur/vendor_voltage) | Drop obsolete `privacy/discrete_history_ops_cslist` from `SimpleDeviceConfig` (`AppOpHistoricalRegistry` boot warning fix) |
| `bootable/recovery` | [bootable_recovery](https://github.com/sksalapur/bootable_recovery) | `minui`: guard null connector/CRTC and free connectors in `DisableNonMainCrtcs` |
| `frameworks/av` | [frameworks_av](https://github.com/sksalapur/frameworks_av) | MediaTek Codec2 `dequeueBuffer` release-fence FD leak fix |
| `hardware/interfaces` | [hardware_interfaces](https://github.com/sksalapur/hardware_interfaces) | Allow Xiaomi MultiHAL vendor sensor type `75` without aborting |
| `hardware/voltage/interfaces` | [hardware_voltage_interfaces](https://github.com/sksalapur/hardware_voltage_interfaces) | Configurable sysfs HBM enable value (`2`/`3`) for LiveDisplay `SunlightEnhancement` |
| `packages/apps/FMRadio` | [packages_apps_FMRadio](https://github.com/sksalapur/packages_apps_FMRadio) | Fix LP64 `RDSData_Struct` size mismatch for FM RDS |
| `packages/modules/Bluetooth` | [packages_modules_Bluetooth](https://github.com/sksalapur/packages_modules_Bluetooth) | MTK sniff-subrating guard, stray HCI event filter, multipoint A2DP reconnect |
| `packages/modules/Wifi` | [packages_modules_Wifi](https://github.com/sksalapur/packages_modules_Wifi) | MTK `configureChip` quirk, country-code HAL fallback, SoftAP/STA channel sharing |
| `hardware/mediatek` | [LineageOS/android_hardware_mediatek](https://github.com/LineageOS/android_hardware_mediatek) | Unmodified `lineage-24.0` upstream MediaTek HAL interfaces |

> **Private Proprietary Repos:** `vendor/xiaomi/camellia` ([proprietary_vendor_xiaomi_camellia](https://github.com/sksalapur/proprietary_vendor_xiaomi_camellia)) and `vendor/xiaomi/miuicamera-camellia` ([proprietary_vendor_xiaomi_miuicamera-camellia](https://github.com/sksalapur/proprietary_vendor_xiaomi_miuicamera-camellia)) are private. Public builders should comment out those two entries in `camellia.xml` and run `./extract-files.py` against stock MIUI 14 (`V14.0.6.0.TKSMIXM` and `V14.0.6.0.TKSINXM`).

---

## Build Instructions

1. **Initialize VoltageOS 17:**
   ```bash
   mkdir voltage-17 && cd voltage-17
   repo init -u https://github.com/VoltageOS/manifest.git -b 17 --git-lfs
   ```
2. **Add the local manifest and clone Clang `r383902` (required for the 4.14 kernel):**
   ```bash
   mkdir -p .repo/local_manifests
   cp /path/to/local_manifests/camellia.xml .repo/local_manifests/camellia.xml
   repo sync -c --no-clone-bundle --no-tags -j$(nproc)

   git clone --depth=1 -b android-12.1.0_r27 \
     https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86 \
     prebuilts/clang/host/linux-x86-r383902
   touch prebuilts/clang/host/linux-x86-r383902/.find-ignore
   ```
3. **Provide proprietary blobs** (if you don't have access to the two private vendor repos, extract them with `extract-files.py` in `device/xiaomi/camellia` and `device/xiaomi/miuicamera-camellia`).
4. **Build:**
   ```bash
   source build/envsetup.sh
   lunch voltage_camellia-cp2a-userdebug
   mka bacon
   ```
5. **Flashing (Clean Flash / Sideload):**
   ```bash
   fastboot flash boot boot.img
   fastboot reboot recovery
   # In recovery: Factory reset -> Format data / factory reset, then Apply update -> Apply from ADB:
   adb sideload voltage-6.4-camellia-*.zip
   ```

---

## Credits & Acknowledgments

- **[cristidclxvi](https://github.com/cristidclxvi)** — LineageOS 23.2 & 24.0 base device tree, 4.14.357-openela kernel + Linux 5.10 BPF backport, MT6833 connectivity kernel modules, MediaTek IMS fork, platform patches, and hardware notes.
- **[dm700-devs](https://github.com/dm700-devs/device_xiaomi_camellia)** — `rio004`, `bengris32`, `Zinadin Zidan`, `SahilSonar`, `Matsvei Niaverau`, `Jerry Zhang`, `Arne Coucheron`, and `Arian`.
- **[fieldmar](https://github.com/fieldmar)** — VoLTE IMS fix, `gold` Wi-Fi/BT firmware, Codec2 fence-leak patch, and Wi-Fi repeater hotspot.
- **[Clément Songis](https://github.com/clement-songis)** — Charging control, fast charge, zram writeback/lmkd tuning, A2DP reconnect fix, and `camellian` NFC testing.
- **[Sushrut1101](https://github.com/Sushrut1101)** & **[kasowskipawel-hub](https://github.com/kasowskipawel-hub)** — Firmware selection & testing on POCO M3 Pro 5G.
- **[Aryan Sinha (techyminati)](https://github.com/techyminati)** — `android_vendor_mediatek_ims` unified MTK IMS package.
- **[VoltageOS](https://github.com/VoltageOS)** & **[LineageOS](https://github.com/LineageOS)** — ROM sources, recovery, and MediaTek common HALs.
- **Xiaomi / MiCode (`camellian-t-oss`)** — Stock kernel sources, MIUI 14 `V14.0.6.0` blobs, `MiRemote`, and `MiuiCamera`.
- **[sksalapur](https://github.com/sksalapur)** — VoltageOS 17 (`cp2a`) port, APatch/`KALLSYMS_ALL`, recovery touch & DRM fix, 5G NR SA helper, SIM hotswap fix, `SimpleDeviceConfig` fix, `MiRemote` & MIUI 14 Camera Android 17 port.
