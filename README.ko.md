# PhotoCull GeRE · 모바일 암실 셀렉트 & 데스크톱 연동 워크벤치

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

**PhotoCull GeRE**는 현장 고속 사진 셀렉트와 고화소 멀티 카드 워크플로를 위해 설계된 네이티브 모바일 암실 선별 앱으로, **iPadOS 17+ / iPhone 15–17 Pro(Apple Universal)** 및 **Android 10+(스마트폰 · 폴더블 · 태블릿 `arm64-v8a`)** 를 지원합니다.

플랫폼 공통 **메모리 안전 Rust `strict_v2` 광학 엔진**과 100% 오프라인 온디바이스 비전(Apple Vision ANE / Android 오프라인 번들 ML Kit)을 탑재하여 **USB-C 카드 리더기 `DCIM` 100% 읽기 전용 보호**, `2400 px` 고감도 노이즈 억제 눈동자/초점 검사, **4계층 투명 점수 분해 표시**, 4대 공식 비전 AI 5차원 에디토리얼 코멘트, 그리고 `SHA-256` 멱등 `cull-handoff.json` 단방향 데스크톱 인계를 제공합니다.

> **퍼블릭 베타 출시 현황 (`2027-01-02` 최신 업데이트)**: **Android `v0.9.2` 정식 서명 베타 APK 지금 바로 이용 가능** ([v0.9.2 다운로드](https://github.com/Hastin-moe/PhotoCull-GeRE/releases/tag/v0.9.2)) · **iPad / iPhone Universal `v0.9.2 (Build 22)` 공통 Rust 코어 통합 및 `34/34` 테스트 통과 완료** (실기 최종 검수 후 TestFlight 선착순 50명 오픈 예정 · [TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md))

- **공식 소개 및 실측 벤치마크 페이지 (GitHub Pages)**: [`https://hastin-moe.github.io/PhotoCull-GeRE/`](https://hastin-moe.github.io/PhotoCull-GeRE/)
- **공개 기술 아키텍처 & `v0.9.2` 레퍼런스**: [TECHNICAL_ARCHITECTURE.md](TECHNICAL_ARCHITECTURE.md)
- **Android 정식 서명 APK 설치 · 권한 감사 · SHA-256 검증**: [ANDROID_INSTALL_AND_VERIFY.md](ANDROID_INSTALL_AND_VERIFY.md)
- **Apple TestFlight 베타 참여 가이드**: [TESTFLIGHT_GUIDE.md](TESTFLIGHT_GUIDE.md)
- **개인정보 처리방침 (App Store / TestFlight 공식 URL)**: [PRIVACY.md](PRIVACY.md)
- **생태계 공식 읽기 전용 로드맵 · 공개 프로토콜**: [`Hastin-moe/PhotoCull-Roadmap`](https://github.com/Hastin-moe/PhotoCull-Roadmap) · [통합 변경 로그 (`CHANGELOG.md`)](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/changelog/CHANGELOG.md)

## 핵심 기능 (`v0.9.2` 양대 플랫폼 통합 베타)

1. **카메라 메모리카드(`DCIM`) 100% 제로 쓰기 원칙**: 외장 카드는 `pread` 전용으로만 읽으며(`mmap` 미사용으로 탈착 크래시 방지) 카드에 단 1바이트도 기록하지 않습니다. 기기 내부 앨범의 탈락 컷은 OS 기본 확인 창을 거쳐 **30일 복원 가능한 '최근 삭제된 항목 / 휴지통'** 으로만 이동합니다.
2. **공유 안전 Rust `strict_v2` 광학 엔진 & 100% 오프라인 비전**: 주요 카메라 RAW 내장 미리보기를 밀리초 단위로 추출하고 세로 촬영 EXIF 방향을 무손실 보정합니다. Android는 GMS 다운로드가 필요 없는 100% 오프라인 번들 ML Kit 얼굴/눈 개폐 및 얕은 심도 게이트 문자 인식을 내장해 Apple `Vision` ANE와 동일한 Rust `strict_v2` 코어로 직결되며, 얼굴을 가리지 않는 **`1:1` 눈동자 광학 슬라이스**와 0.5점 스케일 다이얼을 제공합니다.
3. **단일 화면 셋업 · 4대 공식 5차원 AI 평론 & 4계층 점수 투명 분해**: 양대 플랫폼 공통 단일 화면 처방 데크(5가지 장면별 선별 모드 + `코스프레 / 상업 인물 / 야외 인물 / 행사 기록` 4종 인물 서브 스타일)를 적용했습니다. **Gemini / DeepSeek / Xiaomi MiMo / Qwen** 공식 HTTPS 엔드포인트에만 직결되며 눈감김·배경초점 컷을 사전 제외해 토큰을 절약합니다. **5차원 세부 점수 + 엄격한 불리언 `keep`**(명백한 오촬영은 사전 탈락, 높은 광학 점수와 충돌 시 `검토 필요`로 보호)과 후핀 상한 보호를 적용하고 **`유효 점수 · AI 원평 · 로컬 엄선 · 분류 & XMP 별점`** 을 나란히 표시합니다. 카메라/스마트폰 EXIF 가드, `PhotoCullGeRE` 및 `PhotoCullGeRE Studio` 내보내기 폴더 재평가 모드(수동 잠금 보호), 원화(`₩ KRW`) + `USD` 병기 요금표와 독립 주간 API 가계부를 내장했습니다.
4. **`0 RAW I/O` 다중 세션 병합 · 듀얼 모드 내보내기 & 단방향 데스크톱 인계**: A/B 멀티 카드 즉시 중복 제거 병합, 시스템 앨범 **빠른 내보내기**, 오프라인 HTML/CSV 리포트와 `SHA-256` 멱등 `cull-handoff.json`을 생성하는 **작업 내보내기**를 통해 데스크톱 [`PhotoCullRE`](https://github.com/Hastin-moe/PhotoCullRE)(`≤ 140W`) 또는 [`PhotoCullGeRE Studio`](https://github.com/Hastin-moe/PhotoCullGeRE-Studio)(`> 140W`)로 단방향 인계하며 독립 GPLv3 분광 필름 암실 **`GeRE-Film 2.0`** *(공개 예정 · [PhotoCull-Roadmap](https://github.com/Hastin-moe/PhotoCull-Roadmap) 참고)* 과 연동됩니다.
