# Apple TestFlight 公测加入与使用指南（iPadOS 17+ & iPhone Pro）

> **当前对齐版本**：`PhotoCull GeRE v0.9.2 (Build 22)`（已完成共享安全 Rust `strict_v2` `18/18` C-ABI 同源合流与 `GeREKitTests` `34/34` 全绿预检）  
> **公测进度说明**：**`2027 年 1 月`** 完成实体 `iPhone 17 Pro` / `iPad Pro M4` 最终真机标定后正式开放 Apple TestFlight 公测（Android `v0.9.2` 正式签名测试版现已在 [Releases](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.2) 上线）  
> **首批开放名额**：`50` 席外部摄影师内测名额（按机型覆盖优先确认）

---

## 一、支持机型与推荐配置

1. **iPadOS 大屏暗房模式（`LightTable Studio`，主力推荐）**
   - 系统要求：`iPadOS 17.0` 及以上；
   - 推荐硬件：近 3 年 `≥ 6GB RAM` 的 **iPad Air（M2 / M3）** 与 **iPad Pro（M2 / M4 / M5，8GB 或 16GB 内存）**；
   - 支持特性：USB-C / Thunderbolt SD & CFexpress 读卡器直连只读秒筛、9 档 Apple Silicon 芯片拓扑全自动性能路由、三态 `LightTable Studio`（`1:1` 眼部实时光学切片 + 四层评分透明拆解卡 + 妙控键盘全快捷键 `1–9/0`、`P/X/U`、`G/V/C`、`Space`、`B`）。
2. **iPhone 纯本地单手暗房模式**
   - 系统要求：`iOS 17.0` 及以上；
   - 推荐硬件：`≥ 8GB RAM` 且配备 USB 3 (`10 Gbps`) 接口的 **iPhone 15 Pro / 16 Pro / 17 Pro（及 Pro Max）**；
   - 护卡策略：为防止手机 `4.5W` USB 口带动高速读卡器产生掉盘风险，iPhone 端默认运行在**纯本地闪存保护模式**（支持高速筛选机内 `48MP ProRAW / HEIC` 相册，或先通过系统「文件」App 导入本机文件夹后极速拔卡筛选）。

---

## 二、三步加入 TestFlight 内测

1. 在您的 iPad 或 iPhone 上前往 App Store 免费安装苹果官方测试工具 **[TestFlight](https://apps.apple.com/app/testflight/id899247664)**。
2. 点击本仓库 Releases 页面或公测招募帖公布的 **TestFlight 公开邀请链接**，在 TestFlight 中点击 **「接受 / 安装」**。
3. 首次启动应用将经历约 `2.4 秒` 的光学光圈预热启动幕（后台初始化共享安全 Rust `strict_v2` 核心与 Apple Neural Engine 视觉管线），随后自动弹出 **AI 细评配置向导**：
   - 如需纯离线极速筛片：点击右上角 **「跳过，先用本地初筛」** 即可零流量立刻使用；
   - 如需 AI 图编细评：选择 `Gemini / DeepSeek / Xiaomi MiMo / Qwen` 任一官方控制台创建 API Key，粘贴并点击 **「测试连接并保存」**（密钥仅加密保存在本机 Keychain）。

---

## 三、外场读卡与反馈建议

- **外卡只读与每 16 帧增量断点续接**：插入 USB-C 读卡器后在单屏暗房处方台点击「外接相机存储卡」选定 `DCIM` 或子目录即可开筛（全程零写入原卡）；扫描过程每 `16` 帧增量写入本机 SQLite WAL，即使中途锁屏、拔卡或系统回收后台，重新插卡打开即可自动续接历史进度。
- **双模式导出与单向桌面接力**：在右上角点击 `↗ 导出`，**快速导出**将自动在系统「照片」创建 `YYYYMMDD_精选_K张` 相册；**工作导出**将在「文件」App 指定目录（禁止选回相机卡）生成排序成片、`export-report.html` 离线图文报告与整包 `SHA-256` 幂等的 `Schema 2` 接力包 `cull-handoff.json`，单向无缝接力至桌面 [`PhotoCullRE`](https://github.com/Hastin-moe/PhotoCullRE)（`≤ 140W`）或 [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)（`> 140W`）。
- **提交脱敏运行日志（可选）**：若遇到特殊机身 RAW 方向异常或性能波动，可在暗房处方台**连续点击左上角 `PhotoCull GeRE` 标题 10 次**解锁开发者模式，前往「设置 → 硬件性能与运行日志」导出已自动脱敏路径与密钥的 `.log` 附在反馈中。
