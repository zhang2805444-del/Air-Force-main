# Air-Force

[English](README.md) | [简体中文](README.zh-CN.md)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

**Air-Force** is an Android gaming optimizer and thermal-telemetry app for BGMI / PUBG Mobile players. It turns a pile of `adb shell` tweaks into a few taps: boost before you play, cut radio noise while you play, watch temperatures and frame jank live, then restore everything afterwards.

It needs **no root**. It runs its commands with ADB-level (shell, UID 2000) permissions through a built-in Wireless ADB client, Shizuku, or optionally root.

> Package: `com.airforce.boost` · Min SDK 26 (Android 8.0) · Built with Kotlin + Jetpack Compose

## Features

### Command Flight Deck (Boost)
- One-tap **BOOST ON**, **BOOST & PLAY** (boost, then launch the game), and **COOL-DOWN & RESTORE** (undo all changes).
- Display locked to 60 Hz; game resolution downscale (0.65x) and FPS cap via `cmd game`.
- Faster touch response and animations; Do Not Disturb to block heads-up notifications.
- Cloudflare `1.1.1.1` Private DNS; Doze whitelist and active standby lock.
- Audio HAL "robotic sound" fix, CPU-hog freezer, RAM trim.
- Optional kernel VM sysctl tweaks (root only).

### RadioOff (Clean Signal Mode)
- Keeps mobile data on while turning off Wi-Fi, NFC, GPS polling, and cell-tower rescanning.
- Detects a connected Bluetooth headset and keeps audio alive while disabling BLE background scanning.

### Live Telemetry and Diagnostics
- CPU, skin, and battery temperature; thermal status level; CPU frequency throttling detection.
- GPU load, RAM/PSS, ping latency, SurfaceFlinger frame jank, top background CPU hogs.
- 5-second live diagnostic watch, followed by an automatic root-cause analysis report.

### Privilege backends

| Backend | Level | Notes |
|---|---|---|
| Direct Wireless ADB | shell (UID 2000) | Built in, no Shizuku needed. Pairing uses Android's Wireless debugging (Android 11+). Boost keeps Wi-Fi on so the connection stays alive. |
| Shizuku | shell (UID 2000) | Via an AIDL `UserService`. |
| Root (`su`) | root | Unlocks kernel VM sysctl tuning. |
| Local fallback | app | Read-only device APIs only. |

## Getting started

1. Install the APK (from CI artifacts or your own build, see below).
2. Pick a backend:
   - **Wireless ADB:** on the phone, enable *Developer options → Wireless debugging*, tap *Pair device with pairing code*, then enter the host, pairing port, pairing code, and connect port in Air-Force's ADB panel.
   - **Shizuku:** start Shizuku and grant Air-Force permission.
   - **Root:** grant `su` access when asked.
3. Open the Flight Deck, choose your game, and tap **BOOST & PLAY**.
4. When you're done, tap **COOL-DOWN & RESTORE** to put settings back.

Supported game packages: BGMI (`com.pubg.imobile`), BGMI Lite (`com.krafton.bgmilite`), PUBG Mobile global (`com.tencent.ig`), KR (`com.pubg.krmobile`), VN (`com.vng.pubgmobile`), and `com.rekoo.pubgm`.

## Build from source

Requirements: **JDK 21**, Android SDK with **platform 37**, internet access for the first Gradle sync (Gradle 9.6.1 is downloaded by the wrapper).

```bash
git clone <your-repo-url>
cd Air-Force
./gradlew :app:assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk
```

Run tests and lint like CI does:

```bash
./gradlew :app:assembleDebug testDebugUnitTest lintDebug --stacktrace
```

If Gradle can't find the SDK, create `local.properties` with `sdk.dir=/path/to/Android/sdk`.

### Build with GitHub Actions

Every push and pull request to `main` runs `.github/workflows/ci.yml`, which tests, lints, builds the debug APK, and uploads it as an artifact named `AirForce-debug-apk` (`AirForce-debug.apk`). You can also start it manually from the **Actions** tab (*Run workflow*).

### Release build

`:app:assembleRelease` enables R8 minification and resource shrinking, but the project ships no release signing config. Add your own keystore and `signingConfigs.release` before distributing.

## Project layout

```
app/       Compose UI, ViewModel, command scripts, shell backends (ADB / Shizuku / root)
libadb/    Vendored, patched libadb-android (Wireless ADB, TLS pairing)
```

### Local `:libadb` module

`app` depends on the local `:libadb` module instead of the upstream AAR. It is vendored from [MuntashirAkon/libadb-android](https://github.com/MuntashirAkon/libadb-android) v3.1.1 and patched to fix stream-closing `IOException`s and reader deadlocks, `AdbInputStream` buffer draining, exception cause preservation, `open()` synchronization, and pairing socket timeouts. See [`libadb/PATCHES.md`](libadb/PATCHES.md).

## Safety notes

- Boost changes system settings (display, DNS, Doze, DND, radios, and more). Always use **COOL-DOWN & RESTORE** when you finish. If something looks wrong, reboot to reset most volatile settings.
- Root-only tweaks modify kernel parameters. Use them at your own risk.
- This is a personal tuning tool. It is not affiliated with Krafton, Tencent, or any game publisher, and it does not modify game files or memory.

## Acknowledgements

- [libadb-android](https://github.com/MuntashirAkon/libadb-android) by Muntashir Al-Islam
- [Shizuku](https://github.com/RikkaApps/Shizuku) by RikkaApps
- Conscrypt and Bouncy Castle for TLS and key handling

## License

Air-Force is licensed under the [Apache License 2.0](LICENSE).

The vendored `libadb/` module keeps its upstream licenses (used here under the Apache-2.0 option of `GPL-3.0-or-later OR Apache-2.0`, plus `BSD-3-Clause`); see `libadb/COPYING` and `libadb/LICENSES/`.
