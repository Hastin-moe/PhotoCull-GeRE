# PhotoCull GeRE — Mobile Darkroom Culling & Desktop Handoff Workbench

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)

**PhotoCull GeRE** is a native mobile darkroom culling application built for field photographers and high-megapixel multi-card shoots, supporting **iPadOS 17+ / iPhone 15–17 Pro (Apple Universal)** and **Android 10+ (phones & tablets, `arm64-v8a`)**.

Powered by a shared **memory-safe Rust optical core**, it delivers **100% read-only USB-C camera card protection (`DCIM` zero-write)**, `2400 px` `YuNet` eye/focus sharpness inspection, bit-exact half-point scoring shared with desktop [**Photo-cull-RE**](https://github.com/Hastin-moe/Photo-cull-RE), optional first-party VLM editorial critique, and 1-tap `cull-handoff.json` handoff back to your desktop darkroom.

> **Public Beta Rollout**: **Android Signed Beta APK is LIVE NOW** ([Download v0.9.1-rc1 APK](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.1-rc1)) · **iPad & iPhone TestFlight launches `2026-12-31`** (first 50 slots, see [TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md))

- **Official Product & Benchmark Landing Page (GitHub Pages)**: [`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **Privacy Policy (Official App Store / TestFlight URL)**: [PRIVACY.md](PRIVACY.md)
- **Apple TestFlight Beta Guide (iPadOS & iPhone Pro)**: [TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **Android Signed APK Download, Permission Audit & SHA-256 Verification**: [ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **Ecosystem Read-Only Master Roadmap, Protocol & Chronicle (`M0–M6`)**: [`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [Master Changelog](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

## Key Capabilities (`v0.9.1-rc1` Public Beta)

1. **100% Read-Only Camera Card Protection (`H2`)**: External SD / CFexpress cards are read strictly via `pread` (zero `mmap`, safe against hot-unplug `SIGBUS`), never writing `.xmp`, caches, or hidden files onto your card. On-device gallery rejects move safely to the OS **30-day Recently Deleted / Trash** only after native OS confirmation.
2. **Shared Safe Rust Optical Engine & Live `1:1` Eye Slice**: Millisecond embedded JPEG extraction across `.ARW / .CR3 / .CR2 / .NEF / .RAF / .DNG / .RW2 / .ORF` with lossless portrait EXIF orientation merging. iPadOS `LightTable Studio` features a live **`1:1` Eye/Focus Optical Slice**, bezel-docked **half-point ratchet scrub bar**, and full Magic Keyboard shortcuts.
3. **4-Source Official AI Editorial Critique (BYOK · Zero Relay Markup)**: Connects directly to **Google Gemini, DeepSeek, Xiaomi MiMo, and Alibaba Qwen** official HTTPS endpoints (keys encrypted via Apple Keychain / Android Keystore). Captures your subjective shooting expectation upfront, offers 5 scene-based picking modes (`9 Grid / Travel 10–21 Auto / Feature 30 / Custom 3·6·9·18·24 / Review All`; score `≥ 5.5` & match `≥ 4.0`), includes a **Camera/Phone EXIF Provenance Guard** and homepage **Exported Directory Evaluation Mode** (zero-elimination AI re-critique for GeRE & `PhotoCullRE` exports), renders untruncated editorial critiques, and includes an anonymized **Weekly API Billing Ledger**.
4. **`0 RAW I/O` Multi-Session Merge, Dual-Mode Export & Desktop Handoff**: Merge A/B cards instantly via 64-bit `content_id` deduplication; **Quick Export** creates a `YYYYMMDD_Picks_K` system album; **Workflow Export** writes ranked lossless JPEGs, an offline `export-report.html`, `export-report.csv`, and single/per-card Schema 2 `cull-handoff.json` packets for one-way handoff to desktop [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) or [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio), and standalone GPLv3 **`GeRE-Film 2.0`** *(upcoming public release — see [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap))*.
