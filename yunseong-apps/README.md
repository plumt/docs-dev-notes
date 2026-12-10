<div align="center">

# yunseongApps

**Android 앱 9개와 공용 모듈을 한 저장소에서 관리하는 모노레포의 공개 문서**

![Apps](https://img.shields.io/badge/apps-8%20%2B%201%20sample-7c8cff)
![Modules](https://img.shields.io/badge/Gradle%20modules-214-555)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![AGP](https://img.shields.io/badge/AGP-9.0.1-3ddc84?logo=android&logoColor=white)
![Compose](https://img.shields.io/badge/Compose%20BOM-2025.08.00-4285f4?logo=jetpackcompose&logoColor=white)
![Hilt](https://img.shields.io/badge/Hilt-2.56.2-34a853)
![minSdk](https://img.shields.io/badge/minSdk-29-3ddc84?logo=android&logoColor=white)
![targetSdk](https://img.shields.io/badge/targetSdk-36-3ddc84?logo=android&logoColor=white)

[핵심 특징](#핵심-특징) · [앱 현황](#앱-현황) · [아키텍처](#아키텍처) · [모듈 카탈로그](#모듈-카탈로그) · [디렉터리 구조](#디렉터리-구조) · [문서 길잡이](#문서-길잡이)

</div>

---

소스 저장소는 비공개이며, 이 폴더는 구조·설계 결정·모듈 책임을 설명하는 문서만 담습니다.
앱을 새로 만들 때 기존 모듈을 조립하는 것이 기본이 되도록, 모듈을 "공장"처럼 재사용하는 구조를 설명합니다.

## 핵심 특징

- 앱 9개: 출시 대상 8개(Lottomate, Lunar, QRScanner, Diding, Moduta, Fxrate, AirTalk, Sogon)와 출시하지 않는 견본 앱 Inventory
- Gradle 모듈 214개: shared core 75, shared feature 30, 앱 전용 109
- Clean Architecture + Modular Architecture, 의존 방향은 `apps → shared/feature → shared/core` 단방향
- 계층 규칙, 화면 모듈 규격, 앱 모듈 모양을 문서가 아니라 빌드(Convention Plugin 의 Guard)가 강제
- 의존 추가만으로 화면·푸시 핸들러·분석 로거를 등록하는 Hilt 멀티바인딩
- API 키 등 런타임 값은 BuildConfig 대신 NDK(빌드 때 암호화 + JNI)로 숨김
- 범용 기능은 공개 SDK(`sdk-kotlin-*`, Maven Central `net.plumt.*`)로 옮기는 중
- SDK: minSdk 29, targetSdk 36, compileSdk 36, Java 17

## 앱 현황

| | 앱 | 한 줄 소개 | 상태 | 버전 | 문서 |
|---|----|-----------|------|------|------|
| <img src="screenshots/lottomate/1.webp" width="56" alt="Lottomate 화면"> | **로픽** · Lottomate | 로또 번호 관리, 당첨 확인, 통계, 당첨 푸시 알림 | [Google Play](https://play.google.com/store/apps/details?id=com.plumt.lottomate) | 1.0.8 | [문서](apps/lottomate/README.md) |
| <img src="screenshots/lunar/1.webp" width="56" alt="Lunar 화면"> | **루나** · Lunar | 달 위상 대시보드와 달력, 달 이벤트 알림 | [Google Play](https://play.google.com/store/apps/details?id=com.plumt.lunar) | 1.3.10 | [문서](apps/lunar/README.md) |
| | **큐링** · QRScanner | QR 다중 스캔, 생성, 이력 | Play 내부 테스트 | 1.0.7 | [문서](apps/qrscanner/README.md) |
| | **던잇** · Diding | 알람 기반 TODO·일정 관리 | 개발 중 | 1.0.0 | [문서](apps/diding/README.md) |
| | **모두타** · Moduta | 서울시 버스·지하철 실시간 정보, 막차 알림, 지도 | 개발 중 | 1.0.0 | [문서](apps/moduta/README.md) |
| | **원레이트** · Fxrate | 환율 조회와 임계값 알림, 홈 위젯 | 개발 중 | 1.0.0 | [문서](apps/fxrate/README.md) |
| | **에어톡** · AirTalk | 종단간 암호화 채팅과 게시판 | 개발 중 | 1.0.0 | [문서](apps/airtalk/README.md) |
| | **소곤** · Sogon | 틈틈이 쓰는 감정일기. 기록할수록 자라는 새싹, 타임캡슐, 달력·검색 | 개발 중 | 1.0.0 | [문서](apps/sogon/README.md) |
| | **견본** · Inventory | 아직 채택 앱이 없는 공용 모듈을 한 앱에 엮어 컴파일·DI 그래프를 검증 | 출시하지 않음 | 1.0.0 | [문서](apps/inventory/README.md) |

- 패키지는 모두 `com.plumt.<앱>` 형식입니다(Moduta 만 지역판을 염두에 둔 `com.plumt.moduta.seoul`).
- 모든 앱이 dev/prod 환경 flavor 를 갖습니다. debug·release 빌드 타입과 조합해 4개 변형이며, dev 용 release 변형은 만들지 않습니다.
- 앱 모듈에는 조립 코드(Application, MainActivity, 내비게이션, DI 바인딩)만 두고, 기능은 `apps/<앱>/core`, `apps/<앱>/feature` 하위 모듈에 둡니다.
- 스크린샷은 [screenshots/](screenshots/) 에 앱별로 두며, 각 앱 문서의 "스크린샷" 절에 화면 이름과 함께 모아 보여 줍니다. 원본이 없거나 화면을 개편 중인 앱은 싣지 않습니다.

## 아키텍처

의존은 위에서 아래로만 흐릅니다. 역참조, 앱 간 참조, 계층 역전, feature 간 교차 참조는 빌드의 configure 단계에서 실패합니다.

```mermaid
flowchart TD
    APPS["앱 모듈<br/>조립 전용: Application, 내비게이션, DI 바인딩"]
    APPMOD["앱별 core, feature 모듈<br/>앱 전용 도메인·데이터·화면"]
    SF["shared/feature<br/>앱에 붙이면 동작하는 기능 완성품"]
    SC["shared/core<br/>토대: 인프라·UI 부품·도메인 계산<br/>fundamental / common / firebase"]
    APPS --> APPMOD
    APPS --> SF
    APPMOD --> SF
    APPMOD --> SC
    SF --> SC
```

- 공용 모듈이 앱 전용 구현을 필요로 하면 포트 인터페이스를 두고 각 앱이 구현·바인딩합니다.
- 공용 모듈 배치는 화면 유무가 아니라 성격으로 정합니다. 다른 모듈이 가져다 쓰는 토대는 `shared/core`, 앱에 붙이면 동작하는 기능 완성품은 `shared/feature` 입니다.
- Hilt 멀티바인딩(`@Multibinds` + `@IntoSet`)으로 화면 목적지, FCM 핸들러, 분석 로거, 앱 시작 작업을 의존 추가만으로 등록합니다.
- 화면 모듈은 `convention.feature` 하나로 구성하고 `StateViewModel`/`MviViewModel` 골격을 씁니다.
- 출시 대상 앱 8개는 모두 Firebase App Check 를 붙이고(견본 Inventory 제외), 서버 호출에 App Check 토큰을 헤더로 실어 보냅니다(debug 는 디버그 공급자, 운영은 Play Integrity).
- 범용 기능(음력·천문, 권한, QR, 광고, 소셜 로그인, 시간, 이미지 압축, 앱 잠금, 딥링크, 리뷰 요청·업데이트 판정)은 공개 SDK 로 옮기고 있습니다. 이전된 모듈은 [shared/core](shared/core.md), [shared/feature](shared/feature.md) 에 이전 표기만 둡니다.
- 빌드 전 검증으로 "빌드는 성공하지만 출시 후에야 드러나는" 오류(빈 키, 테스트 광고 ID, 딥링크 스킴 불일치, 서명 누락)를 차단합니다.

자세한 규칙과 패턴은 [ARCHITECTURE.md](ARCHITECTURE.md) 에 있습니다.

## 모듈 카탈로그

Gradle 모듈 214개의 계층별 분포입니다.

| 계층 | 모듈 수 | 역할 | 문서 |
|------|--------|------|------|
| Shared Core - Fundamental | 4 | 필수 인프라 (common, local-notification, alarm, presentation-base) | [fundamental](shared/core/fundamental.md) |
| Shared Core - Common | 58 | network, database, ui, designsystem, admob, billing, navigation-base, app-shell, settings-ui, chart, crypto-e2ee, recurrence, backoff 등 | [common](shared/core/common.md) |
| Shared Core - Firebase | 13 | core, auth, app-check, crashlytics, database, firestore, functions, messaging, remote-config, storage, 동기화용 cloud-sync-firebase·device-session-firebase·sync-heads-firebase | [firebase](shared/core/firebase.md) |
| Shared Feature | 30 | 앱에 붙이면 동작하는 기능 완성품 (약관, 공지, 알림함, 앱 업데이트, 계산기·퀴즈 등. api/impl/ui 분리 포함) | [feature](shared/feature.md) |
| 앱 전용 | 109 | 앱마다 4~21개(조립 모듈 포함) | 아래 표 |

앱 전용 모듈 수:

| 앱 | 합계 | 조립 | core | feature |
|----|-----|------|------|---------|
| Sogon | 21 | 1 | 8 | 12 |
| Lottomate | 18 | 1 | 9 | 8 |
| Moduta | 14 | 1 | 6 | 7 |
| AirTalk | 13 | 1 | 6 | 6 |
| Lunar | 10 | 1 | 2 | 7 |
| Diding | 10 | 1 | 4 | 5 |
| Fxrate | 10 | 1 | 5 | 4 |
| QRScanner | 9 | 1 | 3 | 5 |
| Inventory | 4 | 1 | 2 | 1 |

shared 모듈의 상세는 [shared/core](shared/core.md), [shared/feature](shared/feature.md) 를 참고하세요.

## 디렉터리 구조

비공개 소스 저장소의 최상위 구성입니다.

```
yunseongApps/
├── apps/                  앱 9개 (각 앱은 조립 모듈 + core/feature 하위 모듈)
├── shared/
│   ├── core/              토대: 인프라·UI 부품·도메인 계산 (fundamental, common, firebase)
│   └── feature/           앱에 붙이면 동작하는 기능 완성품
├── build-logic/           Convention Plugin, Guard, NDK 설정 생성기 (별도 Gradle 빌드)
└── scripts/               스캐폴딩, 문서·표준 검사, 출시 원장, 테스트 집계, Appium E2E, 배포 스크립트
```

이 공개 문서 폴더의 구성은 다음과 같습니다.

```
yunseong-apps/
├── README.md              이 문서
├── ARCHITECTURE.md        계층 구조, 의존성 규칙, 아키텍처 패턴
├── docs/                  빌드·도구, 서버·웹 계약
├── shared/                shared core·feature 모듈 문서
├── apps/<앱>/             앱별 README, architecture, features, release-notes
├── templates/             새 앱 문서 양식
└── screenshots/<앱>/      앱 스크린샷(webp)
```

## 문서 길잡이

| 문서 | 내용 |
|------|------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | 계층 구조, 의존성 규칙, 주요 아키텍처 패턴, 보안 구조 |
| [docs/build-and-tooling.md](docs/build-and-tooling.md) | Convention Plugin, Guard, 빌드 커맨드, 테스트 인프라, 문서 계약과 동기화 방식 |
| [docs/backend-and-web.md](docs/backend-and-web.md) | 별도 저장소로 분리한 서버·웹과 앱의 계약 |
| [shared/core](shared/core.md) | Shared Core 모듈 문서 |
| [shared/feature](shared/feature.md) | Shared Feature 모듈 문서 |
| [templates/app-template.md](templates/app-template.md) | 새 앱 문서 양식 |
| `apps/<앱>/README.md` | 앱별 구조와 설계 (위 앱 현황 표의 링크) |

Firebase 서버 코드와 웹은 2026-10 에 별도 저장소로 분리했습니다. 앱과 서버의 계약은 [docs/backend-and-web.md](docs/backend-and-web.md) 를 참고하세요.

## 이 저장소에 대하여

소스 저장소의 `AGENTS.md` 와 `docs/` 를 기준으로 구조 문서를 추려 공개용으로 정리한 것입니다.
키, 서명 정보, 내부 주소 같은 민감 값은 싣지 않습니다.
