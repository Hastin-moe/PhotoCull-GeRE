# PhotoCull GeRE 技术架构与 `v0.9.2` 双端合流说明 / Technical Architecture & `v0.9.2` Reference

> **基线版本 / Baseline Version**: `v0.9.2`（Android `versionCode = 12, SDK 35` 已上线 · Apple Universal `Build 22` 已同源合流待真机提审）  
> **最后更新 / Last Updated**: `2027-01-02` · 文档许可 / Docs License: `CC BY 4.0`  
> **导航 / Links**: [返回主页 (`README.md`)](README.md) · [Android 安装与校验 (`ANDROID_INSTALL_AND_VERIFY.md`)](ANDROID_INSTALL_AND_VERIFY.md) · [TestFlight 指南 (`TESTFLIGHT_GUIDE.md`)](TESTFLIGHT_GUIDE.md) · [隐私政策 (`PRIVACY.md`)](PRIVACY.md) · [全生态总路线图 (`PhotoCull-Roadmap`)](https://github.com/Hastin-moe/PhotoCull-Roadmap)

---

## 一、设计目标与物理边界

**PhotoCull GeRE** 定位为摄影生态中的 **`3W – 15W` 随身移动暗房初筛与现场交付工作台**，在手机与平板的有限内存墙、电池预算及外接读卡器物理约束下同时达成四项硬指标：

1. **相机存储卡（`DCIM`）100% 零写入（`H2` 护卡红线）**：外接 SD / CFexpress 读卡器全程走单文件描述符只读 `pread`，彻底禁用 `mmap`（规避意外拔卡触发 `SIGBUS` 闪退），任何入口均不在存储卡内创建 `.xmp`、缩略图缓存、报告或隐藏目录。
2. **双端同一套纯安全 Rust 光学与严选内核**：Android（`arm64-v8a` JNI）与 iPadOS / iPhone Pro（Universal `GeRECore.xcframework` C-ABI）共用同一套内存安全 Rust 引擎（`strict_v2`），配合端侧纯离线神经视觉先验（Apple Neural Engine `Vision` / Android 100% 离线 Bundled ML Kit），实现零联网、零漂移的确定性高像素初筛。
3. **透明可解释的「本地光学门禁 + 自备官方 Key 云端审美细评」融合**：先在端侧 `2400 px` 分辨率排查闭眼、后景错焦与运动模糊，再按需将清洁候选池的 `1024 px` 轻量预览直连四大源头官方模型接口（Google Gemini / DeepSeek / Xiaomi MiMo / 阿里云通义千问），并在看片台拆解展示四层评分来源。
4. **单向零耦合桌面接力**：通过公开 `Schema 2` 接力协议导出整包 `SHA-256` 恒定幂等的 `cull-handoff.json`（多卡合并场次自动按来源卡拆分），单向分流至低功耗双端桌面 [**PhotoCullRE**](https://github.com/Hastin-moe/PhotoCullRE)（`≤ 140W` Windows + macOS 笔记本）或高功耗工作站 [**PhotoCullGeRE Studio**](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)（`> 140W` Windows 11 NVIDIA RTX 工作站）。

---

## 二、端到端四层流水线架构

```mermaid
flowchart LR
    S0["1. 图源准入与只读 I/O\n外接 DCIM 只读 pread\n机内相册 Exif 准入守卫\nGeRE / Studio 导出复评"]
    S1["2. 本地 2400px 离线严选\n16 行环形条带旋转缩放\n离线人脸/眼态/门控文字提取\n共享安全 Rust strict_v2 批决算"]
    S2["3. 可选 1024px 四源 AI 细评\n软瑕疵二级候选池预筛\n5 维子分 + 严格布尔 keep\n后景错焦与微糊上限保护"]
    S3["4. 四层透明审片与单向接力\nL0 单屏处方台 · L3 四层读数卡\n快速相册 / HTML·CSV 离线报告\n幂等 Schema 2 cull-handoff.json"]

    S0 --> S1 --> S2 --> S3
```

### 1. 图源准入与存储安全层
- **相机/手机实拍完整 Exif 准入守卫**：常规选片在零全幅像素解码阶段自动过滤屏幕截图、录屏、聊天压缩表情包、AI 生成图及已导出成片目录；完整放行各品牌专有 RAW（`.ARW / .CR3 / .CR2 / .NEF / .RAF / .DNG / .RW2 / .ORF`），并兼容徕卡 M 等无电子触点手动镜头（`FNumber = 0`）、夜景长曝光负快门值及携带完整拍摄 Exif 的手机原图。
- **跨机身配对与云端防阻塞**：自动配对同目录及 Google Pixel `DCIM/Camera/RAW/` 跨子目录的 `RAW + JPEG`（共享单一 64 位流式位置无关 `content_id`）；iOS / iPadOS 对仅存 iCloud 未下载的照片采用独立双并发轻量衍生图拉取与超时兜底，并提供一键「跳过仅在 iCloud 未下载的照片」离线开关。
- **首页一级「评价模式 · 已导出目录」**：专职收纳 `PhotoCullGeRE` 与同家族桌面 `PhotoCullGeRE Studio` 的已导出成片目录，支持 100% 零淘汰切换模型或修改拍摄期待词重评，且严格保护会话内的手动锁分记录。

### 2. Stage 1 本地 `2400 px` 离线严选层（`0` 网络 · `0` Token）
- **流式条带内存削峰**：内置 `16` 行环形滚动条带旋转缩放管线（8 种 EXIF 方向逐字节无损），将 61MP 高像素竖拍单核解码内存峰值压降 `57%`，在 Android `256 MB` ART 堆上限与 8GB 移动设备上稳态运行，并在可用内存吃紧时动态收缩并发线程。
- **100% 离线端侧生物语义提取**：
  - **Android**：内置离线捆绑版 `ML Kit Face Detection`（禁用帧间追踪以保证跨轮次确定性零漂移）与大光圈浅景深门控离线中英文字识别，**零 Google Play 服务联网下载依赖**；
  - **iPadOS / iPhone Pro**：调用 Apple Neural Engine 原生视觉管线完成单次解码人脸/双目状态与显著性提取。
- **共享 Rust `strict_v2` 确定性批决算**：融合高 ISO 传感器颗粒自适应抑制、多人脸共主眼部锐度与净背景对比、浅景深散景防误判、宠物眼测焦、有界连拍分组（清洁帧优先晋级）及多样性排序，输出与桌面端 `101/101` 黄金向量一致的半分制视觉读数。

### 3. Stage 2 可选四源官方 VLM 细评与融合契约（BYOK）
- **四源官方 HTTPS 直连与硬件密钥保护**：仅直连 Google Gemini、DeepSeek、Xiaomi MiMo、阿里云通义千问（国内/国际官方端点），API Key 由 Apple Keychain / Android Keystore (`AES-256-GCM`) 硬件级加密保存，内置五语双币官方价目与删场留存的**独立匿名 API 记账周表**。
- **单屏处方输入与 4 类人像子风格**：在单屏处方台支持 **5 档场景筛选张数**（九宫格 / 旅行记录动态推导 / 正片 / 自定义 / 审查模式全量），并在「人像」题材下提供 **4 类子风格芯片**（`Cosplay / 商业人像 / 外景人像 / 活动纪实`，最多选 2 项，带独立提示词哈希缓存隔离）。
- **零增费单模型安全融合机制**：
  - **二级候选池预筛**：发往云端前优先在主候选池剔除闭眼、后景错焦与眼/脸微糊帧，把 Token 花在真正焦实清晰的照片上；
  - **5 维子分 + 严格布尔 `keep`**：单次请求同时返回综合分、期待契合度、`构图 / 光影 / 主体 / 瞬间 / 技术` 5 维子分、完整图编评语及严格布尔去留标记 `"keep"`。明确误拍的低分废片自动前置归入淘汰（全库随时可救回）；若 AI 不建议保留但本地光学评分优异，系统**绝不自动误杀**，而是保留在可用池并标示 `分歧待复核`；
  - **全路径软焦与后景错焦上限保护**：凡本地 `2400 px` 检出微糊或后景错焦（背景锐利但人物脱焦），即使 `1024 px` 云端预览获得高审美评价，有效分亦自动执行软焦封顶，严防错焦片混入精选。

### 4. `L3` 四层评分透明拆解与真幂等桌面接力
- **四层光学评分拆解卡**：看片台与单张审片页并列展示：
  1. **有效分**：实际决定排序与入围的精确分值（配 `.0 / .5` 半分制速览与 `人工锁定 / 软焦封顶` 徽章）；
  2. **AI 原评**：未封顶原始模型评分、期待契合度、5 维子分与去留建议；
  3. **本地严选**：`2400 px` 离线光学严选分与跨端契约兼容技术分；
  4. **分类与 XMP 星级**：组内分类（`精选 / 连拍瞬间 / 可用 / 淘汰`）及导出至桌面后期软件的真实 XMP 星级。
- **整包 `SHA-256` 幂等的 `Schema 2` 接力包**：工作导出生成的 `cull-handoff.json` 绑定会话最后一次实际状态变更时间与纯静态扩展元数据（零动态时钟漂移），并为人工改分项按需附带流式计算的逐成员 `member_sha256`，确保桌面端重复导入 100% 幂等去重、零同名换卡串分。

---

## 三、平台原生适配与安全合规摘要

| 维度 | Android `v0.9.2 (versionCode 12)` | Apple Universal `v0.9.2 (Build 22)` |
| :--- | :--- | :--- |
| **系统与架构基线** | `Android 10+` (`minSdk 29`, `compileSdk / targetSdk = 35`), `arm64-v8a` | `iPadOS 17.0+` (M2–M5 Air/Pro) & `iOS 17.0+` (`iPhone 15–17 Pro` 纯本地闪存模式) |
| **`16 KB` 页内核与二进制合规** | 全包 **`4/4` 个 `.so`** 均未压缩 `16384 B` 对齐且 ELF `PT_LOAD >= 0x4000` | 双切片 `GeRECore.xcframework` (`18` C-ABI 符号) + `PrivacyInfo.xcprivacy` |
| **多形态交互与返回栈** | 五档自适应窗口 + Jetpack `FoldingFeature` 折痕避让 + 7 层 LIFO 曲面返回栈 | 9 档芯片拓扑自动路由 + iPad 三态 `LightTable Studio` (`1:1` 眼部切片 + 妙控键盘) + iPhone 单手暗房 |
| **本地持久化与防丢保护** | SQLite `v7` WAL + `24/48/72h` 自动清理 + `MediaStore` 30 天回收站确认 | SQLite WAL（每 `16` 帧增量落盘防拔卡中断）+ `5GB / 2GB / 1GB` 四级容量熔断 |
| **多语言覆盖** | 五语完整对齐（`简体中文 / 繁體中文 / English / 日本語 / 한국어`，`714 × 5` 词条） | 五语完整对齐（含五语 `InfoPlist.strings` 系统权限说明，`714 × 5` 词条） |

---

## IV. English Architecture Overview (`v0.9.2`)

1. **Zero-Write Camera Card Safety (`H2`)**: External USB-C SD/CFexpress cards are accessed strictly read-only via `pread` (zero `mmap`, zero `.xmp` or hidden cache writes on `DCIM` media). On-device gallery cleanup always uses native OS confirmation dialogs into the 30-day Recently Deleted / Trash bin.
2. **Unified Safe Rust `strict_v2` Core + 100% Offline Neural Priors**: Both Android (`libgere_poc_core.so`, `16` JNI symbols + 100% offline Bundled ML Kit Face & shallow-DoF-gated OCR) and Apple Universal (`GeRECore.xcframework`, `18` C-ABI symbols + Apple Neural Engine `Vision`) execute the exact same memory-safe Rust `strict_v2` batch clustering, high-ISO grain-suppressed eye-focus evaluation, and diversity ranking pipeline.
3. **Single-Screen Darkroom Prescription & Transparent 4-Layer Scoring**: Both platforms converge on an **A+C Single-Screen Setup Deck** (5 scene picking modes + 4 portrait sub-styles `Cosplay / Commercial / Outdoor / Event`), a **5-dimension + strict boolean `keep` BYOK VLM fusion contract** (pre-rejecting clear misfires while protecting high-local-score aesthetic disputes as `ai_disputed` and enforcing full-path `back_focus` soft-focus capping), and a **4-Layer Transparent Score Card** (`Effective Score · Raw AI · Local Strict · Category & XMP Stars`).
4. **Idempotent One-Way `Schema 2` Desktop Handoff & `16 KB` Native Compliance**: Workflow exports produce deterministic, `SHA-256`-idempotent `cull-handoff.json` packets for one-way handoff to low-power dual-OS desktop [`PhotoCullRE`](https://github.com/Hastin-moe/PhotoCullRE) (`≤ 140W`) and high-power Windows 11 [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) (`> 140W`), while all `4/4` packaged Android `.so` libraries pass strict `16 KB` (`0x4000`) ZIP + ELF `PT_LOAD` page alignment with `0` dangerous storage permissions.
