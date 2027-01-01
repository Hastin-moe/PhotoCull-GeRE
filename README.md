# PhotoCull GeRE · 移动端专业暗房初筛与跨端接力工作台

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**PhotoCull GeRE** 是面向摄影师外场快筛与高像素多卡工作流的原生移动端暗房选片应用，支持 **iPadOS 17+ / iPhone 15–17 Pro（Apple Universal）** 与 **Android 10+（手机、折叠屏与平板 `arm64-v8a`）**。

底层搭载跨端同源的**纯安全 Rust `strict_v2` 光学严选内核**与端侧 100% 离线视觉引擎（Apple Neural Engine / Android 离线 Bundled ML Kit），在移动设备上实现 **USB-C 读卡器 `DCIM` 100% 物理只读保护**、`2400 px` 抗高感颗粒人眼/焦点验焦、与桌面端零偏差的 `101` 档半分制展示、**四层光学评分透明拆解**、可选四源官方视觉大模型 5 维图编细评，以及一键导出 `SHA-256` 真幂等的 `cull-handoff.json` 单向接力至桌面暗房。

> **公测上线状态（`2027-01-02` 最新更新）**：**Android `v0.9.2` 正式签名测试版现已上线**（[立即下载 v0.9.2 APK](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.2)） · **iPad & iPhone Universal `v0.9.2 (Build 22)` 已完成同源合流与 `34/34` 预检**（真机终验后开放 TestFlight 首批 50 席，详见 [TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)）

- **双语产品宣传与实测看板主页（GitHub Pages）**：[`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **公开技术架构与 `v0.9.2` 更新总览**：[TECHNICAL_ARCHITECTURE.md](TECHNICAL_ARCHITECTURE.md)
- **Android 签名版 APK 下载、零高危权限审计与 SHA-256 校验**：[ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **Apple TestFlight 内测加入指南（iPadOS & iPhone Pro）**：[TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **隐私政策（App Store / TestFlight 官方页面）**：[PRIVACY.md](PRIVACY.md)
- **全生态只读总规划、公开协议与编年史**：[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [总更新日志 (`CHANGELOG.md`)](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

---

## 核心特性（`v0.9.2` 双端合流公测版）

1. **相机存储卡（`DCIM`）100% 零写入铁律**：
   - 外接 USB-C / Thunderbolt SD / CFexpress 读卡器全程只读单句柄 `pread`（禁用 `mmap`，意外拔卡不崩溃），**绝不向相机卡写入 1 个字节**（无 `.xmp`、无缩略图缓存、无隐藏文件）；
   - 筛选机内系统相册时，淘汰废片仅在系统原生确认弹窗授权后移入 **30 天「最近删除 / 回收站」**，随时可恢复。
2. **共享安全 Rust `strict_v2` 光学核心 + 100% 离线端侧生物语义先验**：
   - 秒级提取索尼 `.ARW`、佳能 `.CR3/.CR2`、尼康 `.NEF`、富士 `.RAF`、徕卡/苹果 `.DNG`、松下 `.RW2`、奥林巴斯 `.ORF` 内嵌全尺寸预览并自动修正竖拍 EXIF 方向；
   - Android 内置 **100% 离线 Bundled ML Kit** 人脸/睁闭眼与浅景深门控中英文字识别（零 GMS 联网下载依赖），Apple 端直调原生 `Vision` ANE，共同馈入共享 Rust `strict_v2` 内核完成抗高 ISO 颗粒测焦、多人脸共主眼部验焦与连拍清洁帧优选；iPadOS `LightTable Studio` 与手机审片页均配备不挡脸的 **`1:1` 眼部光学切片窗**与半分制刻度拨盘。
3. **A+C 单屏暗房处方台、四源官方 5 维 AI 细评与四层评分透明拆解**：
   - 双端开局统一为**单屏综合处方台**：提供 **5 档场景筛选张数下拉**（`九宫格 9 / 旅行记录自适应 / 正片 30 / 自定义 / 审查模式全量`）与 **4 类人像子风格芯片**（`Cosplay / 商业人像 / 外景人像 / 活动纪实`）；
   - 仅直连 **Google Gemini / DeepSeek / Xiaomi MiMo / Qwen（通义千问）** 四家官方 HTTPS 接口（自备官方 Key 硬件加密、零中间商），主候选池自动优先过滤闭眼/错焦软瑕疵省 Token；单模型统一输出 **5 维子分 + 严格布尔去留 `keep`**（明确误拍前置淘汰可救回，本地高光学分审美分歧自动保留并标 `分歧待复核`）及全路径后景错焦软焦封顶；
   - 看片台并列展示 **`有效分 · AI 原评 · 本地严选 · 分类与导出 XMP 星级` 四层透明拆解卡**；内置**相机/手机完整 Exif 准入守卫**、首页一级**「评价模式 · 已导出目录」**（收纳 `PhotoCullGeRE` 与同家族桌面 `PhotoCullGeRE Studio` 成片零淘汰复评并严格保护手动锁分）、五语双币资费速览与**独立匿名 API 记账周表**。
4. **多场次 `0 RAW I/O` 合并、双模式导出与单向桌面接力**：
   - **多卡秒级合并**：A/B 双卡或多机位场次基于 64 位位置无关 `content_id` 秒级去重融合，无需重读原卡；
   - **⚡ 快速导出**：一键在系统相册自动创建 `【日期】+【精选】+【张数】` 专属专辑，或经 8 渠道二级分享直发微信/小红书/抖音/Instagram/TikTok/AirDrop；
   - **🗂 工作导出与单向桌面接力**：向指定目录（严禁写回相机卡）同步输出排名无损 `.jpg`、离线图文报告 `export-report.html`、`export-report.csv` 与整包 `SHA-256` 恒定幂等的 `cull-handoff.json`，单向接力至桌面低功耗 [**PhotoCullRE**](https://github.com/Hastin-moe/PhotoCullRE)（`≤ 140W`）或高功耗 [**PhotoCullGeRE Studio**](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)（`> 140W`）一对一承接全部星级与人工打分，亦可将精选卷移交独立开源光谱胶片暗房 **`GeRE-Film 2.0`** *(GPLv3 · 待双端验收后公开，详见 [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap))* 冲印。

---

## 支持设备矩阵

| 平台 | 推荐机型与系统要求 | 分发渠道 |
| :--- | :--- | :--- |
| **Android（手机 / 折叠屏 / 平板）** | `Android 10+ (API 29–35+)` · `arm64-v8a`（推荐 `≥ 8GB RAM`，全包 `4/4` `.so` 完整通过 `16 KB` `0x4000` 页对齐，原生支持大折叠铰链折痕避让与 `≥ 840 dp` 平板双栏/键盘） | **[GitHub Releases 签名 APK（现已上线）](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.2)** |
| **iPadOS** | `iPadOS 17.0+` · 近 3 年 `≥ 6GB RAM` 的 iPad Air（M2/M3）与 iPad Pro（M2/M4/M5），支持 USB-C 读卡器直连、9 档自动性能路由与妙控键盘全快捷键 | **Apple TestFlight（`v0.9.2 Build 22` 终验上线中）** |
| **iPhone（纯本地模式）** | `iOS 17.0+` · `≥ 8GB RAM` 且配备 USB 3 (`10 Gbps`) USB-C 接口的 `iPhone 15 Pro / 16 Pro / 17 Pro` 系列（采用纯本地闪存保护模式，支持 48MP ProRAW 硬解） | **Apple TestFlight（`v0.9.2 Build 22` 终验上线中）** |

## 许可证与版权说明

本仓库仅作为公开产品技术文档、隐私政策与公测安装包发布门户（文档采用 CC BY 4.0）。PhotoCull GeRE 客户端软件为专有软件（Copyright © 2026–2027 Hastin-moe）；独立桌面物理光谱胶片暗房 **`GeRE-Film`** *(待验收后公开)* 以 `GPL-3.0-or-later` 完全独立开源发布，二者进程与源码严格物理隔离（详见 [PhotoCull-Roadmap / LICENSE.md](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/LICENSE.md)）。
