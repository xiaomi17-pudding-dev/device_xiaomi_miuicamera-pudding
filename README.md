# Camera device tree for Xiaomi 17 (pudding)

This repository provides the device-specific configurations and patches needed to include miuicamera on aosp roms for `pudding`

## Source firmware

The camera app and supporting blobs are sourced from the official Xiaomi EEA fastboot ROM
**HyperOS OS4.0.4.0.XPCEUXM** (Android 17, 2026-12-03; SHA256
`fda5be342d4093515f952fba9f3a8137838462695e12af9ab702b4af2c248dad`).

## Device specifications

| Camera Sensor | Specification |
| :--- | :--- |
| Main | 50MP (23mm, f/1.67, Light Fusion 950 sensor, OIS) |
| Telephoto | 50MP (60mm floating telephoto, f/2.0, 10cm macro support, OIS) |
| Ultrawide | 50MP (17mm, f/2.4, 102° field of view) |
| Front | 50MP (21mm, f/2.2, autofocus) |

## Usage

To include this camera package in your ROM build, inherit the makefile in your device tree:

```make
$(call inherit-product-if-exists, device/xiaomi/miuicamera-pudding/miuicamera.mk)
```

## Extracting proprietary files

To extract proprietary camera blobs and apply apktool patches from an unpacked firmware image:

```bash
./extract-files.py <path-to-firmware>
```

## OS4 patch compatibility

OS3 APK patches are not assumed to apply to OS4: Xiaomi renamed resources and reorganized
obfuscated classes. The OS4 branch keeps stock behavior where the equivalent path has not been
verified.

| OS3 customization | OS4 handling |
| --- | --- |
| Leica launcher icon | Patched: Marc's Leica Obsidian Lens icon replaces the OS4 `mipmap/fns` WebP assets (patch 0004). |
| Square viewfinder, quick-view stream, parallel square crop, Pro square ratio | Target classes are absent or reorganized; retain stock paths. |
| Leitzphone UI | Target class was renamed; retain stock UI. |
| Live Photos | OS4 has its own implementation; retain it instead of applying the OS3 feature gate. |
| 30-fps HFR and codec slice-height | Video/interpolation classes changed or are absent; retain stock recording. |
| Qualcomm super-buffers | Target capture class is absent; do not invert OS4 device checks without verification. |
| ZoomMap buffer usage/full-aspect restoration | Controller class changed. Keep the OS4 full-aspect guard in patch 0007 pending on-device validation. |
| MIVI thumbnail refresh | Callback class is absent; retain stock thumbnail flow. |
| UltraRAW DNG writer | OS3 callback differs; retain the OS4 writer until generated DNGs can be tested. |
| Fastshot power-button toggle | Intent-handler class is absent and launch behavior changes; retain stock shortcut behavior. |
