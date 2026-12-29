# PhotoCull GeRE · 移动端专业暗房初筛与跨端接力工作台

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**PhotoCull GeRE** 是面向摄影师外场快筛与高像素多卡工作流的原生移动端暗房选片应用，支持 **iPadOS 17+ / iPhone 15–17 Pro（Apple Universal）** 与 **Android 10+（手机与平板 `arm64-v8a`）**。

底层搭载跨端共享的**纯安全 Rust 光学内核**，在移动设备上实现 **USB-C 读卡器 `DCIM` 100% 物理只读保护**、`2400 px` 人眼/焦点精准验焦、与桌面端 [**Photo-cull-RE**](https://github.com/Hastin-moe/Photo-cull-RE) 零偏差的 `101` 档半分制评分、可选四源官方视觉大模型图编细评，以及一键导出 `cull-handoff.json` 带回桌面无缝精修。

> **公测上线状态**：**Android 正式签名测试版现已上线**（[立即下载 v0.9.1-rc1 APK](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.1-rc1)） · **iPad & iPhone TestFlight 将于 `2026-12-31` 正式上线**（首批 50 席，详见 [TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)）

- **双语产品宣传与实测看板主页（GitHub Pages）**：[`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **隐私政策（App Store / TestFlight 官方页面）**：[PRIVACY.md](PRIVACY.md)
- **Apple TestFlight 内测加入指南（iPadOS & iPhone Pro）**：[TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **Android 签名版 APK 下载、零高危权限审计与 SHA-256 校验**：[ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **全生态只读总规划、公开协议与编年史（`M0–M6`）**：[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [总更新日志 (`CHANGELOG.md`)](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

---

## 核心特性（`v0.9.1-rc1` 公测首发版）

1. **相机存储卡（`DCIM`）100% 零写入铁律**：
   - 外接 USB-C / Thunderbolt SD / CFexpress 读卡器全程只读单句柄 `pread`（禁用 `mmap`，意外拔卡不崩溃），**绝不向相机卡写入 1 个字节**（无 `.xmp`、无缩略图缓存、无隐藏文件）；
   - 筛选机内系统相册时，淘汰废片仅在系统原生确认弹窗授权后移入 **30 天「最近删除 / 回收站」**，随时可恢复。
2. **共享安全 Rust 光学核心与 `1:1` 眼部验焦**：
   - 秒级提取索尼 `.ARW`、佳能 `.CR3/.CR2`、尼康 `.NEF`、富士 `.RAF`、徕卡/苹果 `.DNG`、松下 `.RW2`、奥林巴斯 `.ORF` 内嵌全尺寸预览并自动修正竖拍 EXIF 方向；
   - `2400 px` 焦点清晰度测量 + `YuNet` 人脸/双眼单独测焦，精准揪出「背景合焦但人脸微糊」的伪清晰片；iPadOS `LightTable Studio` 配备实时 **`1:1` 眼部光学切片窗**与贴边**拇指半分棘轮快筛条**。
3. **社论级四源官方 AI 图编细评（自备官方 Key · 零中间商抽成）**：
   - 仅直连 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen（通义千问）** 四家官方 HTTPS 接口，密钥经本机 **Keychain / Android Keystore 硬件加密**；
   - 评前由摄影师填写**主观拍摄期待**，提供 **5 档场景筛选张数下拉**（`九宫格 9 / 旅行记录 10–21 自适应 / 正片 30 / 自定义 3·6·9·18·24·任意 / 审查模式全量`）并严守**宁缺毋滥**（综合分 `≥ 5.5` 且期待契合度 `≥ 4.0`，不达标绝不硬凑废片）；内置**相机/手机完整 Exif 准入守卫**与首页一级**「评价模式 · 已导出目录」**（统一收纳 GeRE 与独立项目 `PhotoCullRE` 导出目录零淘汰重评）；
   - 每张入围成片直接展示**完整可读的图编级评语**，内置四厂商公开资费速览（五语习惯币种 + 统一 USD 换算）与**独立匿名 API 记账周表**。
4. **多场次 `0 RAW I/O` 合并、双模式导出与桌面接力**：
   - **多卡秒级合并**：A/B 双卡或多机位场次基于 64 位位置无关 `content_id` 秒级去重融合，无需重读原卡；
   - **⚡ 快速导出**：一键在系统相册自动创建 `【日期】+【精选】+【张数】` 专属专辑，或经 8 渠道二级分享直发微信/小红书/抖音/Instagram/TikTok/AirDrop；
   - **🗂 工作导出与桌面接力**：向「文件」App 或指定目录（严禁写回相机卡）同步输出排名无损 `.jpg`、离线暗房图文报告 `export-report.html`、Excel 评分表 `export-report.csv` 与 `cull-handoff.json`，单向接力至桌面低功耗 [**Photo-cull-RE**](https://github.com/Hastin-moe/Photo-cull-RE) 或高功耗 [**PhotoCullGeRE Studio**](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) 一对一承接全部星级与人工打分，亦可将精选卷移交独立开源光谱胶片暗房 **`GeRE-Film 2.0`** *(GPLv3 · 待双端验收后公开，详见 [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap))* 冲印。

---

## 支持设备矩阵

| 平台 | 推荐机型与系统要求 | 分发渠道 |
| :--- | :--- | :--- |
| **iPadOS** | `iPadOS 17.0+` · 近 3 年 `≥ 6GB RAM` 的 iPad Air（M2/M3）与 iPad Pro（M2/M4/M5），支持 USB-C 读卡器直连、妙控键盘快捷键与 `8GB / 16GB` 双工作模式 | **Apple TestFlight** |
| **iPhone（纯本地模式）** | `iOS 17.0+` · `≥ 8GB RAM` 且配备 USB 3 (`10 Gbps`) USB-C 接口的 `iPhone 15 Pro / 16 Pro / 17 Pro` 系列（采用纯本地闪存保护模式，支持 48MP ProRAW 硬解） | **Apple TestFlight** |
| **Android（手机 + 平板）** | `Android 10+ (API 29+)` · `arm64-v8a`（推荐 `≥ 8GB RAM`，完整适配 `16 KB` 内核页大小新旗舰与 `≥ 840 dp` 安卓平板双栏/键盘） | **GitHub Releases 签名 APK** |

## 许可证与版权说明

本仓库仅作为公开产品文档、隐私政策与公测安装包发布门户（文档采用 CC BY 4.0）。PhotoCull GeRE 客户端软件为专有软件（Copyright © 2026 Hastin-moe）；独立桌面物理光谱胶片暗房 **`GeRE-Film`** *(待验收后公开)* 以 `GPL-3.0-or-later` 完全独立开源发布，二者进程与源码严格物理隔离（详见 [PhotoCull-Roadmap / LICENSE.md](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/LICENSE.md)）。
