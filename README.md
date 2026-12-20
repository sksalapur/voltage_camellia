# VoltageOS 17 for Xiaomi Redmi Note 10 5G / Redmi Note 10T 5G / POCO M3 Pro 5G (`camellia`)

Manifest repository, build guide, and device-specific change ledger for **Unofficial VoltageOS 6.4** (Android 17 / `cp2a`) on MediaTek MT6833 (`camellia` / `camellian` / `camelliap` / `camellianp`), built on top of [cristidclxvi](https://github.com/cristidclxvi)'s LineageOS 24.0 trees and [VoltageOS](https://github.com/VoltageOS).

**Release:** [v6.4-20261217-0213](https://github.com/sksalapur/voltage_camellia/releases/tag/v6.4-20261217-0213)  
**Build:** `voltage-6.4-camellia-20261217-0213-UNOFFICIAL`  
**Build date:** 17 December 2026 · **Security patch:** 1 December 2026  
**Kernel:** `4.14.357-openela-perf-g485492fa315c`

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
- NFC hardware is absent on `camellia` (China/India) and `camelliap` (India); this is expected, not a ROM bug. Global `camellian` and `camellianp` have NFC hardware, but global NFC is untested on Android 17.
- MIUI Camera is verified on M2103K19I. It has not been independently verified on `camelliap` or `camellianp`.
- FM Radio is untested on VoltageOS 6.4.
- DT2W immediately after DT2S may not register; wait approximately 0.6 seconds after the screen turns off.

## What Works (Tested on `M2103K19I`)

- **Boot & Security:** Enforcing SELinux, VoltageOS recovery with MT6833 DRM guard & Novatek/FocalTech recovery touchscreen support
- **Telephony & 5G:** 5G NR SA/NSA (`mtk_5g_sa` `AT+E5GOPT=7` + `config_telephony5gStandalone=true`, verified live on Jio True5G NR SA Band 78), LTE, VoLTE (`com.mediatek.ims`, `ccmni0` `NrQos`), dual-SIM & `config_hotswapCapable=true`
- **Connectivity:** Wi-Fi 2.4/5 GHz, Wi-Fi hotspot (single-band repeater sharing), Bluetooth + **LHDC V5**, GPS/GNSS
- **Cameras:** Full **MIUI 14 Camera** (`MiuiCamera` from `V14.0.6.0.TKSINXM`: 48 MP main, 8 MP front, macro, portrait, 120 fps slow-motion `HSR_120`) alongside **LineageOS `Aperture`** (macro auxiliary camera unlocked via `ApertureOverlayCamellia`)
- **Hardware & Power:** Side fingerprint sensor, auto-brightness, 90 Hz / 60 Hz display, HBM / LiveDisplay Outdoor mode, 18 W USB-C PD charging, fast charge & bypass charging control, hardware sensors, IR blaster (`consumerir` HAL + prebuilt `MiRemote`)
- **Root-ready Kernel:** Linux `4.14.357-openela` with Linux 5.10 BPF backport, `CONFIG_KALLSYMS_ALL=y`, and APatch/KernelPatch 4.14 compatibility (ROM ships unrooted; APatch patching supported directly on `boot.img`)

### Minor Known Behaviors
- **Double-Tap-to-Wake right after Double-Tap-to-Sleep:** Waiting ~0.6 s after the screen goes off allows DT2W to trigger cleanly; tapping immediately (< ~0.55 s) lands inside Android's 400 ms `ColorFade` screen-off animation + panel `120 ms` sleep + `nvt_ts_tp_suspend()` (`0x13`) transition before touch wakeup gestures arm.

---

## Repository Map

All forked platform, device, kernel, and camera trees live on branch **`voltage-17`** under [`sksalapur`](https://github.com/sksalapur):

| Tree Path | Repository | Summary of Changes |
|---|---|---|
| `device/xiaomi/camellia` | [android_device_xiaomi_camellia](https://github.com/sksalapur/android_device_xiaomi_camellia) | VoltageOS 17 (`cp2a`) bring-up, `mtk_5g_sa` NR SA helper, `config_hotswapCapable`, QS blur/SurfaceFlinger/PowerHAL tuning, prebuilt `MiRemote`, `MiuiCamera` hooks, maintainer `SettingsOverlay` |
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

Use the matching images from the [VoltageOS 6.4 release](https://github.com/sksalapur/voltage_camellia/releases/tag/v6.4-20261217-0213):

```bash
fastboot flash dtbo dtbo.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
fastboot flash vbmeta_vendor vbmeta_vendor.img
fastboot flash boot boot.img
fastboot reboot recovery
```

In VoltageOS Recovery:
1. Select **Factory Reset -> Format data / factory reset**.
2. Select **Apply update -> Apply from ADB** and run:
   ```bash
   adb sideload voltage-6.4-camellia-20261217-0213-UNOFFICIAL.zip
   ```
3. At the post-sideload A/B prompt, select **No** for Vanilla without GApps or the preferred **Sandboxed Google Play** route. Boot Android and install the GrapheneOS App Store; use its Setup Wizard offer to install Sandboxed Google Play.
4. Select **Yes** only if immediately sideloading **MindTheGapps (Android 17, ARM64)** after recovery reboots. Then select Apply update -> Apply from ADB, sideload MindTheGapps, and reboot system.

**Never combine Sandboxed Google Play with MindTheGapps. Choose one method only.** MindTheGapps must be installed before the first Android boot. The ROM is testkey-signed: keep the bootloader unlocked and never relock it. Verify downloaded files using the release SHA-256 checksums. For APatch, patch the matching `boot.img` from this exact build (`4.14.357-openela-perf-g485492fa315c`).

### Updates / OTA

Updates are **manual only**. There is no OTA JSON and no OTA updater support for this release.

---

## GPLv2 Kernel Sources

- **Kernel source, branch `voltage-17`:** https://github.com/sksalapur/android_kernel_xiaomi_camellia/tree/voltage-17
- **Exact kernel commit used for this release:** https://github.com/sksalapur/android_kernel_xiaomi_camellia/commit/485492fa315c311bbe390e7910fcf2b7a884ce3d
- **Kernel GPL-2.0 license:** https://github.com/sksalapur/android_kernel_xiaomi_camellia/blob/voltage-17/COPYING
- **Connectivity kernel modules:** https://github.com/sksalapur/android_kernel_modules_xiaomi_camellia/tree/voltage-17

## Credits & Acknowledgments

- **[cristidclxvi](https://github.com/cristidclxvi)** — LineageOS 23.2 & 24.0 base device tree, 4.14.357-openela kernel + Linux 5.10 BPF backport, MT6833 connectivity kernel modules, MediaTek IMS fork, platform patches, and hardware notes.
- **[dm700-devs](https://github.com/dm700-devs/device_xiaomi_camellia)** — `rio004`, `bengris32`, `Zinadin Zidan`, `SahilSonar`, `Matsvei Niaverau`, `Jerry Zhang`, `Arne Coucheron`, and `Arian`.
- **[fieldmar](https://github.com/fieldmar)** — VoLTE IMS fix, `gold` Wi-Fi/BT firmware, Codec2 fence-leak patch, and Wi-Fi repeater hotspot.
- **[Clément Songis](https://github.com/clement-songis)** — Charging control, fast charge, zram writeback/lmkd tuning, A2DP reconnect fix, and `camellian` NFC testing.
- **[Sushrut1101](https://github.com/Sushrut1101)** & **[kasowskipawel-hub](https://github.com/kasowskipawel-hub)** — Firmware selection & testing on POCO M3 Pro 5G.
- **[Aryan Sinha (techyminati)](https://github.com/techyminati)** — `android_vendor_mediatek_ims` unified MTK IMS package.
- **[VoltageOS](https://github.com/VoltageOS)** & **[LineageOS](https://github.com/LineageOS)** — ROM sources, recovery, and MediaTek common HALs.
- **Xiaomi / MiCode (`camellian-t-oss`)** — Stock kernel sources, MIUI 14 `V14.0.6.0` blobs, `MiRemote`, and `MiuiCamera`.
- **[sksalapur](https://github.com/sksalapur)** — VoltageOS 17 (`cp2a`) port, APatch/`KALLSYMS_ALL`, recovery touch & DRM fix, 5G NR SA helper, SIM hotswap fix, QS blur/SurfaceFlinger/PowerHAL tuning, `SimpleDeviceConfig` fix, `MiRemote` & MIUI 14 Camera Android 17 port.
