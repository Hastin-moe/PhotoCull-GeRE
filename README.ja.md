# PhotoCull GeRE · モバイル暗室セレクト＆デスクトップ連携ワークベンチ

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

**PhotoCull GeRE** は、ロケ現場での高速セレクトと高画素マルチカード運用向けに設計されたネイティブモバイル暗室セレクトアプリです。**iPadOS 17+ / iPhone 15–17 Pro（Apple Universal）** および **Android 10+（スマートフォン・折りたたみ端末・タブレット `arm64-v8a`）** に対応しています。

共通の**メモリ安全 Rust `strict_v2` 光学エンジン**と 100% オフライン端末側ビジョン（Apple Vision ANE / Android オフライン同梱 ML Kit）を搭載し、**USB-C カードリーダーの `DCIM` 100% 読み取り専用保護**、`2400 px` 高感度粒子抑制ピント検査、**4 層スコア透明分解表示**、4 大公式視覚 AI による 5 軸講評、そして `SHA-256` べき等な `cull-handoff.json` による片方向デスクトップ引き継ぎを実現します。

> **パブリックベータ配信状況（`2027-01-02` 最新更新）**：**Android `v0.9.2` 署名済みベータ APK 配信中**（[v0.9.2 をダウンロード](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.2)） · **iPad / iPhone Universal `v0.9.2 (Build 22)` は共通 Rust コア統合・`34/34` テスト通過済み**（実機最終確認後に TestFlight 初回 50 枠を公開予定・[TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)）

- **公式ランディングページ＆実測ボード（GitHub Pages）**：[`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **公開技術アーキテクチャ＆ `v0.9.2` 解説**：[TECHNICAL_ARCHITECTURE.md](TECHNICAL_ARCHITECTURE.md)
- **Android 署名済み APK 導入・権限監査・SHA-256 検証**：[ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **Apple TestFlight ベータ参加ガイド**：[TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **プライバシーポリシー（App Store / TestFlight 公式 URL）**：[PRIVACY.md](PRIVACY.md)
- **エコシステム公式ロードマップ＆公開プロトコル**：[`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [総合更新履歴 (`CHANGELOG.md`)](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

## 主な特徴（`v0.9.2` 両OS統合パブリックベータ）

1. **カメラカード（`DCIM`）への書き込みゼロ保証**：外部カードは `pread` のみで読み取り（`mmap` 不使用・抜き差しクラッシュ防止）、カードへ 1 バイトも書き込みません。端末内アルバムの不採用写真は OS 標準確認後に **30 日間復元可能な「最近削除した項目 / ゴミ箱」** へ移動します。
2. **共通 Rust `strict_v2` 光学コア＆ 100% オフライン視覚解析**：主要メーカー RAW の埋め込みプレビューを高速抽出し縦位置 EXIF を無劣化補正。Android は GMS 通信不要のオフライン同梱 ML Kit 顔・目開閉および浅被写界深度ゲート付き文字認識を内蔵し、Apple の `Vision` ANE と同じ Rust `strict_v2` コアへ直結。顔を隠さない **`1:1` 瞳光学スライス**と 0.5 点刻みダイヤルを備えます。
3. **単画面セットアップ・4 大公式 5 軸 AI 講評＆ 4 層スコア透明表示**：両 OS 共通の単画面セットアップ（5 つのシーン別枚数モード＋ `コスプレ / コマーシャル / ロケポートレート / イベント記録` の 4 種ポートレートサブスタイル）を採用。**Gemini / DeepSeek / Xiaomi MiMo / Qwen** 公式 HTTPS エンドポイントにのみ直結し、目つぶり・後ピン候補を事前除外してトークンを節約。**5 軸サブスコア＋厳格ブール `keep`**（明確な誤写は事前除外・光学高評価との乖離は `要確認` として保護）と全経路の後ピン上限保護を適用し、**`有効スコア・AI 原評・ローカル厳選・分類＆XMP 星数`** を並列表示します。実写 EXIF ガード、`PhotoCullGeRE` / `PhotoCullGeRE Studio` 書き出し済みフォルダの再講評モード（手動ロック保護）、日本円（`¥ JPY`）＋ `USD` 併記料金表と独立週次 API 家計簿を内蔵。
4. **`0 RAW I/O` マルチセッション統合・2 モード書き出し＆片方向デスクトップ連携**：複数カードの重複排除統合、システムアルバムへの**クイック書き出し**、HTML/CSV レポート＋ `SHA-256` べき等な `cull-handoff.json` を出力する**ワークフロー書き出し**に対応し、デスクトップ [`PhotoCullRE`](https://github.com/Hastin-moe/PhotoCullRE)（`≤ 140W`）や [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)（`> 140W`）へ片方向引き継ぎ、さらに独立 GPLv3 分光フィルム暗室 **`GeRE-Film 2.0`** *（公開準備中・詳細は [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap)）* へ連携します。
