# PhotoCull GeRE · 行動端專業暗房初篩與跨端接力工作台

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**PhotoCull GeRE** 是面向攝影師外場快篩與高畫素多卡工作流的原生行動端暗房選片應用，支援 **iPadOS 17+ / iPhone 15–17 Pro（Apple Universal）** 與 **Android 10+（手機與平板 `arm64-v8a`）**。底層搭載跨端共享的**純安全 Rust 光學內核**，實現 **USB-C 讀卡機 `DCIM` 100% 物理唯讀保護**、`2400 px` 人眼/焦點精準驗焦、與桌面端 [**Photo-cull-RE**](https://github.com/Hastin-moe/Photo-cull-RE) 零偏差的半分制評分、可選四源官方視覺大模型圖編細評，以及一鍵匯出 `cull-handoff.json` 帶回桌面無縫精修。

> **公測上線狀態**：**Android 正式簽名測試版現已上線**（[立即下載 v0.9.1-rc1 APK](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.1-rc1)） · **iPad & iPhone TestFlight 將於 `2026-12-31` 正式上線**（首批 50 席）

- **雙語產品宣傳與實測看板首頁（GitHub Pages）**：[`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **隱私權政策（App Store / TestFlight 官方頁面）**：[PRIVACY.md](PRIVACY.md)
- **Apple TestFlight 內測加入指南（iPadOS & iPhone Pro）**：[TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **Android 簽名版 APK 下載、零高危權限審計與 SHA-256 校驗**：[ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **全生態唯讀總規劃、公開協定與編年史（`M0–M6`）**：[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [總更新日誌 (`CHANGELOG.md`)](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

## 核心特性（`v0.9.1-rc1` 公測首發版）

1. **相機記憶卡（`DCIM`）100% 零寫入鐵律**：外接讀卡機全程唯讀 `pread`（禁用 `mmap`，拔卡不崩潰），絕不向記憶卡寫入任何位元組；機內相簿廢片經系統確認移入 **30 天「最近刪除 / 回收桶」**。
2. **共享安全 Rust 光學核心與 `1:1` 眼部驗焦**：秒級提取主流 RAW 內嵌全尺寸預覽並自動修正直拍方向；iPadOS `LightTable Studio` 配備即時 **`1:1` 眼部光學切片窗**、貼邊**拇指半分棘輪快篩條**與妙控鍵盤快捷鍵。
3. **四源官方 AI 圖編細評（自備官方 Key · 零中間商抽成）**：僅直連 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** 官方端點（Keychain / Keystore 硬體加密）；評前填寫主觀拍攝期待，提供 **5 檔場景篩選張數下拉**（`九宮格 9 / 旅行記錄 10–21 自適應 / 正片 30 / 自訂 3·6·9·18·24·任意 / 審查模式全量`）並嚴守寧缺毋濫（綜合 `≥ 5.5` 且契合 `≥ 4.0`）；內建相機/手機完整 Exif 准入守衛、首頁一級「評價模式 · 已匯出目錄」（支援 GeRE 與獨立專案 `PhotoCullRE` 匯出目錄零淘汰重評）、五語習慣幣種（含 `NT$` + `USD`）資費速覽與獨立匿名 API 記帳週表。
4. **多場次 `0 RAW I/O` 合併、雙模式匯出與桌面接力**：A/B 雙卡秒級去重合併；**⚡ 快速匯出**建立 `日期_精選_張數` 系統相簿；**🗂 工作匯出**同步產出排名無損 `.jpg`、`export-report.html`、`export-report.csv` 與單包/分卡 `cull-handoff.json`，單向接力至桌面 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 或 [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)，並可移交獨立開源光譜膠片暗房 **`GeRE-Film 2.0`** *(GPLv3 · 待雙端驗收後公開，詳見 [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap))* 沖印。
