# PhotoCull GeRE 隐私政策 / Privacy Policy

> **生效日期 / Effective Date**: `2026-12-27` · **最近更新 / Last Updated**: `2027-01-02`  
> **适用产品 / Applicable Apps**: **PhotoCull GeRE** for iPadOS / iOS (`io.github.hastinmoe.photocull.ipad`) & Android (`io.github.hastinmoe.photocull.lite`)

---

## 五语核心隐私承诺摘要 / 5-Language Summary

- **简体中文**：PhotoCull GeRE 采用**纯本机离线优先**架构。开发者**没有运营任何后台服务器**，不要求注册账号，不嵌入任何第三方广告或行为追踪 SDK，绝不收集您的原片、相册元数据、位置或 API 密钥。端侧人脸/眼部与文字光学识别均采用随包内置的纯离线模型在本地运行；仅在您主动开启「AI 细评」并填入您自己的官方 API Key 时，应用才会从您的设备直连对应官方模型接口（Google Gemini / DeepSeek / Xiaomi MiMo / 阿里云通义千问）发送 `1024 px` 压缩预览小图。
- **繁體中文**：PhotoCull GeRE 採用**純本機離線優先**架構。開發者不設任何後台伺服器、免註冊帳號、零廣告與零追蹤 SDK，絕不收集您的原片、相簿中繼資料或 API 金鑰。端側人臉/眼部與文字光學識別均採用隨包內建的純離線模型在本機執行；僅在您主動開啟「AI 細評」並填入個人官方 API Key 時，由您的裝置直連四大官方模型端點傳送 `1024 px` 縮圖。
- **English**: PhotoCull GeRE is strictly **local-first**. We operate **zero backend servers**, require **no user accounts**, embed **zero analytics/tracking/ad SDKs**, and collect **zero personal data, photos, or API keys**. On-device face/eye and optical text analysis execute 100% offline using bundled local models. Only when you explicitly enable optional AI Critique using your own API key does your device send `1024 px` downscaled JPEG previews directly over HTTPS to your chosen official provider (Google Gemini, DeepSeek, Xiaomi MiMo, or Alibaba Qwen).
- **日本語**：PhotoCull GeRE は**完全ローカル優先**で設計されています。開発者側のバックエンドサーバーは一切存在せず、アカウント登録不要・広告および追跡 SDK ゼロであり、写真データや API キーを収集することは一切ありません。端末上の顔・瞳および文字解析はすべてアプリ同梱の完全オフラインモデルで実行され、オプションの「AI 講評」をご自身の公式 API キーで有効化した場合にのみ、選択した公式 API エンドポイントへ `1024 px` 縮小プレビューを直接 HTTPS 送信します。
- **한국어**: PhotoCull GeRE는 **완전 로컬 우선(Local-First)** 아키텍처를 따릅니다. 개발자 백엔드 서버가 없으며, 계정 가입 불필요, 광고 및 추적 SDK 제로 원칙에 따라 사용자의 원본 사진이나 API 키를 일절 수집하지 않습니다. 기기 내 얼굴/눈동자 및 광학 문자 분석은 번들링된 100% 오프라인 모델로 실행되며, 사용자가 본인의 공식 API 키로 'AI 정밀 평가'를 활성화한 경우에만 선택한 공식 API 엔드포인트로 `1024 px` 축소 미리보기 이미지를 직접 HTTPS 전송합니다.

---

## 一、中文完整隐私说明

### 1. 我们收集哪些数据？
**零收集（Zero Data Collection）。**
PhotoCull GeRE 的全部本地光学验焦、RAW 内嵌预览解包、端侧人脸/双目状态检测（iPadOS/iOS 原生 Apple Vision Neural Engine；Android 随包捆绑的 100% 离线 Bundled ML Kit Face & 浅景深门控文字识别 + `YuNet`，**无需通过 Google Play 服务联网下载模型**）、连拍分组与 `strict_v2` 评分均 100% 在您的设备本地处理器上离线完成。开发者不拥有任何接收用户数据的云端服务器，因此不会收集、存储或共享您的任何个人信息、照片内容或使用习惯。

### 2. 相册、文件与外接存储卡访问权限
- **外接 USB-C 相机存储卡（只读零写入）**：仅通过系统文件选择器（iOS `UIDocumentPickerViewController` / Android `Storage Access Framework`）以**只读**方式读取您主动选定的文件夹，绝不向包含 `DCIM` 的相机存储卡写入、修改或删除任何字节。
- **本机系统相册**：仅在您选择筛选本机相册或使用「快速导出至系统相册」时请求相册权限。将淘汰废片移入系统「最近删除 / 回收站（30 天可恢复）」时，每一次操作均交由 iOS / Android 系统原生确认弹窗由您亲自授权执行。

### 3. 可选的云端视觉大模型（AI 细评）与密钥安全
- **自备官方密钥与端到端直连**：如您选择「仅本地快速初筛」，应用全程零网络请求。仅当您主动选择「本地初筛 + AI 细评」时，应用才会使用您自行配置的官方 API Key，通过标准 TLS/HTTPS 从您的设备直接请求您选定的源头官方端点（`generativelanguage.googleapis.com`、`api.deepseek.com`、`api.xiaomimimo.com` 或 `dashscope.aliyuncs.com` / `dashscope-intl.aliyuncs.com`），绝不经过任何第三方中转代理。
- **绝不上传 RAW 原片**：AI 细评仅向官方接口发送候选池照片的 `1024 px` 临时缩小 JPEG 预览与您的主观拍摄期待描述，数十 MB 的 RAW 原片永不离机。该请求的数据处理适用您所选 AI 厂商各自的官方 API 隐私条款。
- **硬件级密钥保护**：您的 API Key 仅通过 **Apple Keychain** 或 **Android Keystore (`AES-256-GCM`)** 硬件级加密保存在您本机系统安全区内，绝不写入选片数据库、`cull-handoff.json` 接力包、CSV 账单或诊断日志。

### 4. 本机缓存、API 记账周表与开发者诊断日志
- 选片场次缓存默认在 **24 小时**（可在设置中调整为 `24h / 48h / 72h` 或随时一键清空）后自动从本机沙盒清除；
- 本机 API 记账查询周表仅在本地 SQLite 中统计匿名的按天调用次数与 Token 数量，不包含任何照片文件名、路径或密钥；
- 运行诊断日志仅保存在本机应用沙盒内（自动脱敏所有路径与令牌），仅当您主动开启开发者模式并点击分享时才会由您本人导出。

---

## II. Full English Privacy Policy

### 1. Data Collection & Tracking
**We collect zero personal data and perform zero tracking (`NSPrivacyTracking = false`, `NSPrivacyCollectedDataTypes = []`).**
All optical focus analysis, RAW embedded preview extraction, on-device face/eye-state & shallow-DoF-gated text analysis (Apple Vision Neural Engine on iPadOS/iOS; 100% offline bundled ML Kit + `YuNet` on Android with zero Google Play Services network model downloads), burst grouping, and `strict_v2` local scoring execute 100% offline on your device. PhotoCull GeRE has no developer backend servers, no user accounts, no crash-reporting cloud uploads, and no third-party analytics or advertising SDKs.

### 2. Photos, Files & External Camera Cards
- **External USB-C Camera Cards (`DCIM` 100% Read-Only)**: Accessed strictly via user-initiated OS folder pickers in read-only mode (`pread`). PhotoCull GeRE never writes, modifies, or deletes a single byte on external camera cards.
- **On-Device Photo Library**: Accessed only when you explicitly pick an on-device album or export picks into a new system album. Moving rejected on-device photos to the OS 30-day "Recently Deleted / Trash" album always requires explicit confirmation via the native iOS PhotoKit / Android MediaStore system dialog.

### 3. Optional First-Party Cloud AI Evaluation & Hardware Key Security
- When running in **Local Fast Cull** mode, the app makes zero network connections.
- When you opt into **Local + AI Critique**, your device connects **directly over HTTPS** using your own API key to one of the four supported official first-party endpoints (`generativelanguage.googleapis.com`, `api.deepseek.com`, `api.xiaomimimo.com`, or `dashscope.aliyuncs.com` / `dashscope-intl.aliyuncs.com`). No third-party relay server is ever used.
- Only `1024 px` downscaled JPEG previews of shortlisted candidates and your shooting expectation prompt are transmitted for inference; full-resolution RAW/original files never leave your device. API requests are governed by the respective official API terms of the provider you select.
- Your API keys are encrypted on-device via **Apple Keychain** or **Android Keystore (`AES-256-GCM`)** and are scrubbed from all logs, handoff JSONs, and reports.

### 4. Apple Required Reason API Declaration (`PrivacyInfo.xcprivacy`)
On iPadOS and iOS, PhotoCull GeRE uses standard system APIs strictly for on-device functionality:
- **File Timestamp (`C617.1`)**: Reading photo capture/modification timestamps inside user-selected folders to group high-speed camera bursts accurately.
- **Disk Space (`E174.1`)**: Checking available local storage headroom (`5GB / 2GB / 1GB` circuit breaker) so temporary export staging never exhausts device storage.
- **System Boot Time (`35F9.1`)**: Measuring monotonic elapsed durations (`SystemClock` / `ProcessInfo.systemUptime`) for local scan progress and ETA display.
- **UserDefaults (`CA92.1`)**: Saving app-only UI preferences (language, `18%` neutral gray toggle, and `24/48/72h` session retention) inside the app sandbox.

### 5. Contact
For privacy questions or public beta inquiries, please refer to the documentation in [`Hastin-moe/PhotoCull-GeRE`](https://github.com/Hastin-moe/PhotoCull-GeRE).
