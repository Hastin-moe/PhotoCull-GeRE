# PhotoCull GeRE · 行動端專業暗房初篩與跨端接力工作台

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**PhotoCull GeRE** 是面向攝影師外場快篩與高畫素多卡工作流的原生行動端暗房選片應用，支援 **iPadOS 17+ / iPhone 15–17 Pro（Apple Universal）** 與 **Android 10+（手機、摺疊機與平板 `arm64-v8a`）**。底層搭載跨端同源的**純安全 Rust `strict_v2` 光學嚴選內核**與端側 100% 離線視覺引擎（Apple Vision ANE / Android 離線 Bundled ML Kit），實現 **USB-C 讀卡機 `DCIM` 100% 物理唯讀保護**、`2400 px` 抗高感顆粒人眼/焦點驗焦、**四層光學評分透明拆解**、可選四源官方視覺大模型 5 維圖編細評，以及一鍵匯出 `SHA-256` 冪等的 `cull-handoff.json` 單向接力至桌面暗房。

> **公測上線狀態（`2027-01-02` 最新更新）**：**Android `v0.9.2` 正式簽名測試版現已上線**（[立即下載 v0.9.2 APK](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.2)） · **iPad & iPhone Universal `v0.9.2 (Build 22)` 已完成同源合流與 `34/34` 預檢**（實機終驗後開放 TestFlight 首批 50 席，詳見 [TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)）

- **雙語產品宣傳與實測看板首頁（GitHub Pages）**：[`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **公開技術架構與 `v0.9.2` 更新總覽**：[TECHNICAL_ARCHITECTURE.md](TECHNICAL_ARCHITECTURE.md)
- **Android 簽名版 APK 下載、零高危權限審計與 SHA-256 校驗**：[ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **Apple TestFlight 內測加入指南（iPadOS & iPhone Pro）**：[TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **隱私權政策（App Store / TestFlight 官方頁面）**：[PRIVACY.md](PRIVACY.md)
- **全生態唯讀總規劃、公開協定與編年史**：[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [總更新日誌 (`CHANGELOG.md`)](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

## 核心特性（`v0.9.2` 雙端合流公測版）

1. **相機記憶卡（`DCIM`）100% 零寫入鐵律**：外接讀卡機全程唯讀 `pread`（禁用 `mmap`，拔卡不崩潰），絕不向記憶卡寫入任何位元組；機內相簿廢片經系統確認移入 **30 天「最近刪除 / 回收桶」**。
2. **共享安全 Rust `strict_v2` 光學核心 + 100% 離線端側生物語義先驗**：秒級提取主流 RAW 內嵌全尺寸預覽並修正直拍方向；Android 內建純離線 Bundled ML Kit 人臉/睜閉眼與淺景深門控文字識別（零 GMS 下載依賴），Apple 端直調原生 `Vision` ANE，並配備不擋臉的即時 **`1:1` 眼部光學切片窗**與半分制刻度撥盤。
3. **A+C 單屏暗房處方台、四源官方 5 維 AI 細評與四層評分透明拆解**：雙端開局統一為單屏處方台（**5 檔場景篩選張數** + `Cosplay / 商業人像 / 外景人像 / 活動紀實` **4 類人像子風格**）；僅直連 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen** 官方端點（Keychain / Keystore 硬體加密），主候選池優先過濾閉眼/錯焦軟瑕疵省 Token，統一輸出 **5 維子分 + 嚴格布林去留 `keep`**（明確誤拍前置判廢可救回，本機高光學分分歧自動保留並標 `分歧待複核`）及後景錯焦軟焦封頂；看片台並列展示 **`有效分 · AI 原評 · 本機嚴選 · 分類與 XMP 星級`**，內建相機/手機完整 Exif 准入守衛、首頁一級「評價模式 · 已匯出目錄」（收納 `PhotoCullGeRE` 與 `PhotoCullGeRE Studio` 成片零淘汰複評並保護手動鎖分）、五語雙幣（含 `NT$` + `USD`）資費速覽與獨立匿名 API 記帳週表。
4. **多場次 `0 RAW I/O` 合併、雙模式匯出與單向桌面接力**：A/B 雙卡秒級去重合併；**⚡ 快速匯出**建立 `日期_精選_張數` 系統相簿；**🗂 工作匯出**同步產出排名無損 `.jpg`、`export-report.html`、`export-report.csv` 與整包 `SHA-256` 冪等的單包/分卡 `cull-handoff.json`，單向接力至桌面 [`PhotoCullRE`](https://github.com/Hastin-moe/PhotoCullRE)（`≤ 140W`）或 [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)（`> 140W`），並可移交獨立開源光譜膠片暗房 **`GeRE-Film 2.0`** *(GPLv3 · 待雙端驗收後公開，詳見 [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap))* 沖印。
