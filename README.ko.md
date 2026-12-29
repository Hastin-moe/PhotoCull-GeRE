# PhotoCull GeRE · 모바일 암실 셀렉트 & 데스크톱 연동 워크벤치

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

**PhotoCull GeRE**는 현장 고속 사진 셀렉트와 고화소 멀티 카드 워크플로를 위해 설계된 네이티브 모바일 암실 선별 앱으로, **iPadOS 17+ / iPhone 15–17 Pro(Apple Universal)** 및 **Android 10+(스마트폰 & 태블릿 `arm64-v8a`)** 를 지원합니다.

플랫폼 공통 **메모리 안전 Rust 광학 코어**를 탑재하여 **USB-C 카드 리더기 `DCIM` 100% 읽기 전용 보호**, `2400 px` 눈동자/초점 정밀 검사, 데스크톱 [**Photo-cull-RE**](https://github.com/Hastin-moe/Photo-cull-RE)와 오차 없는 0.5점 단위 평가, 4대 공식 비전 AI 에디토리얼 코멘트, 그리고 `cull-handoff.json` 데스크톱 인계를 제공합니다.

> **퍼블릭 베타 출시 일정**: **Android 정식 서명 베타 APK 지금 바로 이용 가능** ([v0.9.1-rc1 다운로드](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.1-rc1)) · **iPad / iPhone TestFlight `2026-12-31` 출시 예정** (선착순 50명)

- **공식 소개 및 실측 벤치마크 페이지 (GitHub Pages)**: [`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **개인정보 처리방침 (App Store / TestFlight 공식 URL)**: [PRIVACY.md](PRIVACY.md)
- **Apple TestFlight 베타 참여 가이드**: [TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **Android 정식 서명 APK 설치 · 권한 감사 · SHA-256 검증**: [ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **생태계 공식 읽기 전용 로드맵 · 공개 프로토콜 및 연대기 (`M0–M6`)**: [`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [통합 변경 로그 (`CHANGELOG.md`)](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

## 핵심 기능 (`v0.9.1-rc1` 퍼블릭 베타)

1. **카메라 메모리카드(`DCIM`) 100% 제로 쓰기 원칙**: 외장 카드는 `pread` 전용으로만 읽으며(`mmap` 미사용으로 탈착 크래시 방지) 카드에 단 1바이트도 기록하지 않습니다. 기기 내부 앨범의 탈락 컷은 OS 기본 확인 창을 거쳐 **30일 복원 가능한 '최근 삭제된 항목 / 휴지통'** 으로만 이동합니다.
2. **공유 안전 Rust 광학 엔진 & 실시간 `1:1` 눈동자 슬라이스**: 주요 카메라 RAW 내장 미리보기를 밀리초 단위로 추출하고 세로 촬영 EXIF 방향을 무손실 보정합니다. iPadOS `LightTable Studio`는 실시간 **`1:1` 눈동자 광학 슬라이스**, 베젤 엄지 래칫 다이얼, Magic Keyboard 단축키를 지원합니다.
3. **4대 공식 AI 정밀 평론 (본인 공식 API 키 직결 · 중개 수수료 제로)**: **Gemini / DeepSeek / Xiaomi MiMo / Qwen** 공식 HTTPS 엔드포인트에만 직결되며(Keychain / Keystore 하드웨어 암호화), 촬영 기대치를 먼저 입력받아 5가지 장면별 선별 모드(`9그리드 / 여행 기록 10–21 자동 / 정편 30 / 사용자 지정 3·6·9·18·24·임의 / 전체 심사`) 내에서 기준 미달 컷을 억지로 채우지 않습니다(`≥ 5.5` 및 기대 부합도 `≥ 4.0`). 카메라/스마트폰 EXIF 가드, GeRE·`PhotoCullRE` 내보내기 폴더 재평가 모드, 원화(`₩ KRW`) + `USD` 병기 요금표와 독립 주간 API 가계부를 내장했습니다.
4. **`0 RAW I/O` 다중 세션 병합 · 듀얼 모드 내보내기 & 데스크톱 인계**: A/B 멀티 카드 즉시 중복 제거 병합, 시스템 앨범 **빠른 내보내기**, 오프라인 HTML/CSV 리포트와 `cull-handoff.json`을 생성하는 **작업 내보내기**를 통해 데스크톱 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 또는 [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)로 단방향 인계하며 독립 GPLv3 분광 필름 암실 **`GeRE-Film 2.0`** *(공개 예정 · [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap) 참고)* 과 연동됩니다.
