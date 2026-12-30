# Android 正式签名版 APK 安装、零高危权限审计与校验指南

> **当前公测版本**：`PhotoCullGeRE-v0.9.2-arm64-release.apk`（`versionCode = 12` · `compileSdk / targetSdk = 35` · `41.71 MiB`，内置离线 Bundled ML Kit 人脸/文字视觉模型与 Rust `strict_v2.1` 严选引擎）  
> **包名（Application ID）**：`io.github.hastinmoe.photocull.lite`  
> **支持架构与系统**：`arm64-v8a` · `Android 10+ (API 29–35+)` · **全包 `4/4` 原生 `.so` 库完整通过 `16 KB` ZIP 与 ELF `0x4000` 页大小对齐**（全面兼容 Android 15 / 16 / 17 新一代旗舰手机、大折叠屏与平板）

---

## 一、官方签名证书与安装包 SHA-256 指纹核验

为保障您后续公测与正式版可**直接覆盖安装升级（不丢失选片记录与本机 Keystore 加密密钥）**，所有官方 GitHub Release APK 均使用唯一隔离的 `RSA-4096` 正式发布密钥（APK Signature Scheme V2 + V3）签名。安装前可核对以下公开指纹：

- **APK 文件名**：`PhotoCullGeRE-v0.9.2-arm64-release.apk`
- **APK 文件 SHA-256**：
  ```text
  1319335d8ca3888510a513eb9b866fe9a6c49320d2e423173320a404fab9f95a
  ```
- **官方签名证书 SHA-256 指纹（`CN=PhotoCull GeRE Release, OU=Darkroom Mobile, O=Hastin, C=CN`）**：
  ```text
  7F:66:6C:E6:B9:2A:2D:FB:03:2B:DC:28:B0:68:AD:CD:97:3A:B1:7D:87:09:89:AC:28:4C:7E:34:33:CB:CD:7A
  ```

### 在电脑终端一键核验命令
```bash
# 1. 核对安装包完整性
shasum -a 256 PhotoCullGeRE-v0.9.2-arm64-release.apk

# 2. 核对官方签名证书（如有 Android SDK build-tools）
apksigner verify --print-certs PhotoCullGeRE-v0.9.2-arm64-release.apk
```

---

## 二、零高危权限透明审计单（`aapt2 dump permissions` 实录）

PhotoCull GeRE 针对小米澎湃 OS（HyperOS）、vivo OriginOS、OPPO ColorOS 与三星 OneUI 的安全审计机制做了纯净权限设计：**零申请 `WRITE_EXTERNAL_STORAGE`、零申请 `MANAGE_EXTERNAL_STORAGE`（所有文件访问权）、零申请 `QUERY_ALL_PACKAGES`（读取应用列表）、零广告与统计 SDK**。

```text
package: io.github.hastinmoe.photocull.lite
uses-permission: name='android.permission.INTERNET'                         # 仅在用户主动启用四源官方 AI 细评时直连官方 HTTPS 接口
uses-permission: name='android.permission.READ_MEDIA_IMAGES'                # Android 13+ 读取机内相册图片（支持 Android 14+「仅选定部分照片」）
uses-permission: name='android.permission.READ_MEDIA_VISUAL_USER_SELECTED'  # Android 14+ 部分照片授权检测与补选引导
uses-permission: name='android.permission.READ_EXTERNAL_STORAGE' maxSdkVersion='32' # 仅旧版 Android 10–12 读取机内相册兼容
uses-permission: name='android.permission.FOREGROUND_SERVICE'               # 2000 张外卡长批次扫描防后台冻结保活
uses-permission: name='android.permission.FOREGROUND_SERVICE_DATA_SYNC'
uses-permission: name='android.permission.POST_NOTIFICATIONS'               # 后台扫描进度通知条
uses-permission: name='android.permission.WAKE_LOCK'                        # 扫描与导出期间防息屏断流（30 分钟硬上限自动释放）
```

- **外接 USB-C 读卡器如何实现零权限只读？** 通过 Android 标准 `Storage Access Framework (ACTION_OPEN_DOCUMENT_TREE)` 仅申请只读 URI 令牌，底层由安全 Rust 内核 `pread` 提取预览，物理阻断写卡。
- **没有写权限如何清理手机机内废片？** 走 Android 11+ 系统级 `MediaStore.createTrashRequest`，弹出系统自带缩略图确认框后移入手机系统相册 **30 天回收站**（随时可恢复）。

---

## 三、安装与平板模式提示

1. 从 GitHub Releases 下载 `.apk` 至手机或平板，点击安装即可（因无高危存储/设备隐私权限，主流国产 ROM 均无高危风险拦截）。
2. **Android 平板与大折叠屏（屏幕短边 `≥ 600 dp` / 横屏宽度 `≥ 840 dp`）**：自动激活 `42% / 58%` 常驻暗房双栏审片台、`M3-Tablet` 6 线程自适应温控调度与蓝牙/磁吸键盘快捷键（`1–9/0` 打分、`X` 淘汰、`Space/Z` 100% 人眼验焦、`G` 18% 中灰校色底切换）。
