# Z-GOD GSF Pro

<p align="center">
  <b>Lightweight 64-bit Google Services Framework (GSF) ID Extractor & System Identifier Utility for Android</b><br/>
  <i>Pure Java 1.8 • Zero Gradle/AndroidX Bloat • Shizuku (No-Root) & Root (SU) Support</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-3.3--Made%20by%20rittik-0284C7?style=flat-square" alt="Version"/>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-059669?style=flat-square" alt="Android"/>
  <img src="https://img.shields.io/badge/Language-Pure%20Java%201.8-F97316?style=flat-square" alt="Java"/>
  <img src="https://img.shields.io/badge/Build-Termux%20CLI-0F172A?style=flat-square" alt="Termux"/>
</p>

---

## Overview

**Z-GOD GSF Pro** is built for Custom ROM, China ROM, and Android 14/15+ users who need to extract their exact **64-bit GSF Device ID** and register uncertified devices with Google Play Protect—without heavy dependencies or unnecessary permissions.

Unlike standard apps that fail on newer Android versions due to restricted `READ_GSERVICES` access, Z-GOD GSF Pro uses a **multi-layer Shizuku Shell scanner** for non-root devices and an **SELinux-safe Root (SU) engine** for rooted devices.

---

## Key Features

- **Dual Extraction Engines**
  - **Shizuku (No-Root Shell):** 5-layer fallback scanner (`content query`, `GservicesProvider`, `GcmService`, `CheckinService`, and `dumpsys checkin`) using native Shizuku v13 Binder IPC.
  - **Root (SU):** Direct content query, provider dumps, SharedPrefs scan, and SELinux-safe SQLite database reading (`gservices.db`).
- **Exact 64-bit Converter:** Extracts full Decimal GSF ID and converts it to a 16-character uppercase Hexadecimal ID using `BigInteger`.
- **Quick GMS & Certification Tools**
  - **Force Check-In:** Dispatches GMS check-in broadcasts and services to refresh GSF registration.
  - **Fix Play Store Error:** Auto-clears Play Store data via Shizuku/Root or jumps directly to Play Store / GMS App Info and Play Protect certification settings.
  - **Play Protect Certify:** Copies your GSF Decimal ID and opens Google's official device registration portal (`google.com/android/uncertified`).
- **System Identifiers & History Tab**
  - Tap-to-copy **GSF Device ID (Decimal & Hex)**, **Original Hardware Serial**, **Widevine DRM Device ID**, **True `ANDROID_ID` (SSAID)**, and **ROM Build Fingerprint**.
  - Displays Device & Codename, GMS version, Verified Boot state, and detects common integrity modules (`PlayIntegrityFix`, `TrickyStore`, `Shamiko`, `Zygisk`, `pif.json`).
  - Automatic local **GSF ID History** log across ROM flashes.
- **Frosted & Liquid Glass UI**
  - Ships with **Frosted Light** as default plus 4 dark **HyperOS Liquid Glass** presets (`HyperOS Glass`, `Aurora Liquid`, `Sunset Smoke`, `Midnight Frost`).
  - Edge-to-edge layout with `WindowInsets` handling so the floating pill navigation dock stays clear of both 3-button and gesture bars.
  - Built-in APK sharing from the **About** tab.

---

## How to Use (No-Root via Shizuku)

1. Install and open **[Shizuku](https://shizuku.rikka.app/download/)**.
2. Enable **Developer Options → Wireless Debugging**, pair Shizuku, and tap **Start**.
3. Open **Z-GOD GSF Pro**, select **Shizuku**, and grant permission when prompted.
4. Tap **EXTRACT GSF ID NOW** to retrieve your Decimal & Hex GSF IDs.
5. Tap **REGISTER** under *Play Protect Certify* to copy your ID and register it on Google's portal, then use **Fix Play Store Error** and reboot.

> **Compatibility Note:** Root (SU) mode generally works across Android 8–16+. Non-root Shizuku extraction works on most Android 14/15 builds, though availability on newer Android 16/17 ROMs or updated GMS builds may vary depending on vendor and SELinux restrictions.

---

## Build from Source (Directly in Termux)

This project uses **no Gradle, no AndroidX, and no external AARs**. You can compile and sign the APK directly on an Android device in Termux:

```bash
# 1. Install CLI build tools
pkg update -y
pkg install aapt aapt2 d8 apksigner openjdk-17 zip -y

# 2. Place android.jar (API 34) at ~/android.jar
# 3. Clone and compile
git clone [https://github.com/rittik55/Z-GOD-GSF-Pro.git](https://github.com/rittik55/Z-GOD-GSF-Pro.git) ~/zgod_gsf_glass
cd ~/zgod_gsf_glass
chmod +x compile.sh
./compile.sh
```

The signed APK will be generated at `/sdcard/Download/ZGOD_GSF_Pro_v3_Glass.apk`.

---

## Project Structure

```text
├── AndroidManifest.xml
├── compile.sh
├── res/
│   ├── drawable/
│   │   ├── ic_launcher_background.xml
│   │   └── ic_launcher_foreground.xml
│   └── mipmap-anydpi-v26/
│       └── ic_launcher.xml
└── src/
    ├── com/zgod/gsf/
    │   ├── MainActivity.java       # Programmatic Glass UI & Navigation
    │   ├── GlassTheme.java         # Specular Liquid Glass & Theme Presets
    │   ├── GsfEngine.java          # Shizuku 5-Layer & SELinux-Safe Root Engine
    │   └── ApkShareProvider.java   # In-app APK Sharing Provider
    ├── rikka/shizuku/              # Lightweight Native Shizuku Client
    └── moe/shizuku/                # Binder AIDL Interfaces
```

---

## Developer

**Rittik Roshan (Z-GOD RITTIK)**
- **YouTube:** [@ZGODRITTIK](https://www.youtube.com/@ZGODRITTIK)
- **GitHub:** [github.com/rittik55](https://github.com/rittik55)
- 
