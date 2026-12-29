# PhotoCull GeRE · モバイル暗室セレクト＆デスクトップ連携ワークベンチ

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

**PhotoCull GeRE** は、ロケ現場での高速セレクトと高画素マルチカード運用向けに設計されたネイティブモバイル暗室セレクトアプリです。**iPadOS 17+ / iPhone 15–17 Pro（Apple Universal）** および **Android 10+（スマートフォン＆タブレット `arm64-v8a`）** に対応しています。

共通の**メモリ安全 Rust 光学コア**を搭載し、**USB-C カードリーダーの `DCIM` 100% 読み取り専用保護**、`2400 px` 瞳・ピント精度検査、デスクトップ版 [**Photo-cull-RE**](https://github.com/Hastin-moe/Photo-cull-RE) と完全一致する 0.5 点刻みスコア、4 大公式視覚 AI による編集者レベルの講評、そして `cull-handoff.json` によるデスクトップ引き継ぎを実現します。

> **パブリックベータ配信状況**：**Android 署名済みベータ APK 配信開始**（[v0.9.1-rc1 をダウンロード](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.1-rc1)） · **iPad / iPhone TestFlight は `2026-12-31` 公開予定**（初回 50 枠）

- **公式ランディングページ＆実測ボード（GitHub Pages）**：[`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **プライバシーポリシー（App Store / TestFlight 公式 URL）**：[PRIVACY.md](PRIVACY.md)
- **Apple TestFlight ベータ参加ガイド**：[TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **Android 署名済み APK 導入・権限監査・SHA-256 検証**：[ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **エコシステム公式ロードマップ・公開プロトコル＆編年史（`M0–M6`）**：[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [総合更新履歴 (`CHANGELOG.md`)](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

## 主な特徴（`v0.9.1-rc1` パブリックベータ）

1. **カメラカード（`DCIM`）への書き込みゼロ保証**：外部カードは `pread` のみで読み取り（`mmap` 不使用・抜き差しクラッシュ防止）、カードへ 1 バイトも書き込みません。端末内アルバムの不採用写真は OS 標準確認後に **30 日間復元可能な「最近削除した項目 / ゴミ箱」** へ移動します。
2. **共通 Rust 光学コア＆リアルタイム `1:1` 瞳スライス**：主要メーカー RAW の埋め込みプレビューを高速抽出し縦位置 EXIF を無劣化補正。iPadOS `LightTable Studio` では **`1:1` 瞳光学スライス**・親指ラチェットダイヤル・Magic Keyboard ショートカットを備えます。
3. **4 大公式 AI 講評（ご自身の公式 API キー直結・仲介手数料ゼロ）**：**Gemini / DeepSeek / Xiaomi MiMo / Qwen** 公式 HTTPS エンドポイントにのみ直結（Keychain / Keystore 暗号化）。撮影意図を事前入力し、5 つのシーン別セレクトモード（`9枚グリッド / 旅行記録 10–21 自動 / 本編 30 / カスタム 3·6·9·18·24·任意 / 全数レビュー`）で妥協のない基準（総合 `≥ 5.5`・合致度 `≥ 4.0`）を堅持。カメラ/スマホ実写 EXIF ガード、GeRE・`PhotoCullRE` 書き出し済みフォルダの再講評モード、日本円（`¥ JPY`）＋ `USD` 併記の公式料金カードと独立した週次 API 家計簿を内蔵。
4. **`0 RAW I/O` マルチセッション統合・2 モード書き出し＆デスクトップ連携**：複数カードの重複排除統合、システムアルバムへの**クイック書き出し**、HTML/CSV レポート＋ `cull-handoff.json` を出力する**ワークフロー書き出し**に対応し、デスクトップ [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) や [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio) へ片方向引き継ぎ、さらに独立 GPLv3 分光フィルム暗室 **`GeRE-Film 2.0`** *（公開準備中・詳細は [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap)）* へ連携します。
