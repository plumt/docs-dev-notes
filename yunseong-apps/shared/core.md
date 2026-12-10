# shared/core 개요

`shared/core` 는 모든 앱과 shared feature 가 공통으로 기대는 인프라 계층입니다. 총 75개 Gradle 모듈이 3개 그룹으로 나뉩니다. 달 천문 계산, 권한, 광고, 소셜 로그인, 서버 시각, 이미지 압축, 딥링크, 리뷰 요청 같은 범용 기능은 공개 SDK(`net.plumt.*`)로 옮겼고, 이 계층에는 필요한 곳에만 얇은 연결 모듈이 남았습니다. 이 계층은 다른 모듈이 가져다 쓰는 토대(계약, 순수 규칙, 얇은 SDK 래퍼, 공통 UI 부품·골격, 가족 앱이 고르는 공용 테마)를 두고, 앱이 꽂으면 그 기능이 동작하는 완성품은 `shared/feature` 가, 앱 전용 코드는 `apps/*` 가 맡습니다.

배치 기준은 화면 유무가 아니라 토대 성격입니다. 그래서 Compose 화면 부품도 여러 모듈이 재사용하는 부품이면 이 계층에 둡니다. 2026-12 에 이 기준으로 `chart`, `coachmark`, `image-picker`, `image-saver`, `settings-ui`, `share` 6개를 `shared/feature` 에서 `common` 으로 옮겼습니다.

## 그룹별 모듈 표

| 그룹 | 모듈 수 | 역할 | 상세 |
|---|---|---|---|
| common | 58 | 네트워크, DB, 디자인 시스템과 화면 부품, 광고, 공공 API 클라이언트, 동기화·탈퇴 엔진, 기능별 계약과 순수 규칙 | [core/common.md](core/common.md) |
| firebase | 13 | Firebase SDK 를 Hilt 와 코루틴에 맞게 감싼 래퍼와, common 포트의 Firebase 구현 | [core/firebase.md](core/firebase.md) |
| fundamental | 4 | 최하위 기반(시각, 로깅, 설정), 상태홀더 계약, 알람, 로컬 알림 | [core/fundamental.md](core/fundamental.md) |

예전에 있던 `lunar` 그룹(달 계산)과 `common/time-sync`, `common/deeplink`, `common/review-prompt` 는 공개 SDK 로 옮기면서 모듈이 없어졌습니다. 아래 "공개 SDK 로 옮긴 기능"을 봅니다.

### common (58)
account-deletion-core, admob, admob-testing, air-quality, analytics, app-shell, astro-event, backoff, backup, billing, calendar, chart, clipboard, cloud-sync, coachmark, connectivity, crypto-e2ee, daily-reminder, database, delta-sync, demo-seed, designsystem, device-session, favorites, growth, growth-splash, image-picker, image-saver, image-thumbnail, location-provider, mood-stats, moon-viewing, navigation-base, network, outbox, paging, period-stats, permission, recurrence, search, service-day, settings-ui, share, social-account, text-proofread, theme-meadow, theme-mode, theme-stem, threshold-alert, time-capsule, transaction, ttl-cache, ui, ui-base, weather-kma, widget-base, wikipedia, write-coalescer

### firebase (13)
core, auth, app-check, crashlytics, database, firestore, functions, messaging, remote-config, storage, cloud-sync-firebase, device-session-firebase, sync-heads-firebase

### fundamental (4)
common, presentation-base, alarm, local-notification

## 공개 SDK 로 옮긴 기능

| SDK (Maven 그룹) | 이 계층의 연결 |
|---|---|
| 광고 `net.plumt.ads` ([sdk-kotlin-ads](https://github.com/plumt/sdk-kotlin-ads)) | `common/admob` 이 앱이 쓰던 API 를 유지하는 어댑터로 감쌉니다 |
| 권한 `net.plumt.permission` ([sdk-kotlin-permission](https://github.com/plumt/sdk-kotlin-permission)) | `common/permission` 이 Hilt 에 바인딩하고, `common/location-provider` 가 `api` 로 노출합니다. 옛 `shared/core/permissions` 11개 모듈과 `fundamental/permission` 은 2026-11 에 삭제했습니다 |
| 달 계산 `net.plumt.astro:lunar` ([sdk-kotlin-astro](https://github.com/plumt/sdk-kotlin-astro)) | `common/moon-viewing` 이 `api` 로 의존합니다. 2026-11 에 SDK 의존으로 전환을 마쳐 옛 `:shared:core:lunar:calculator` 모듈은 없어졌고, Lunar 앱도 SDK 를 직접 의존합니다 |
| 소셜 로그인 `net.plumt.sociallogin` ([sdk-kotlin-social-login](https://github.com/plumt/sdk-kotlin-social-login)) | `common/social-account` 가 core 를 `api` 로 노출합니다. 수단별(Google·카카오·네이버) 모듈은 앱이 조립합니다 |
| 서버 시각 `net.plumt.time` ([sdk-kotlin-time](https://github.com/plumt/sdk-kotlin-time)) | 연결 모듈 없음. `common/time-sync` 는 2026-12 에 삭제했고, Lottomate 가 SDK 를 직접 의존해 `TimeCorrection` 어댑터로 감쌉니다 |
| 이미지 압축 `net.plumt.image` ([sdk-kotlin-image](https://github.com/plumt/sdk-kotlin-image)) | 연결 모듈 없음. 앱(AirTalk, Sogon)이 직접 씁니다. `common/image-thumbnail` 은 EXIF 방향 처리만 맡습니다 |
| 딥링크 `net.plumt.deeplink` ([sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink)) | `common/navigation-base` 가 `api` 로 노출하고 Compose 쪽 라우터를 구현합니다. `common/app-shell` 의 호스트 Activity 가 SDK 대기열로 링크를 넘깁니다. 옛 `common/deeplink` 는 2026-12 에 앱 9개를 SDK 로 옮긴 뒤 삭제했습니다 |
| 성장 `net.plumt.growth` ([sdk-kotlin-growth](https://github.com/plumt/sdk-kotlin-growth)) | 이 계층에는 연결 모듈 없음. 업데이트 판정(`update`)은 `shared/feature/app-update` 가 쓰고, 리뷰 요청(`review`)은 견본 Inventory 가 직접 씁니다. 옛 `common/review-prompt` 는 2026-12 에 삭제했습니다 |

## 의존 방향

```
fundamental/common (최하위, project 의존 0)
   ▲
   ├── fundamental/* · common/* · firebase/* 대부분
   │
common/*  ──►  fundamental/*
   └── social-account ──► firebase/core·auth·functions (common 에서 firebase 로 가는 유일한 경로)
firebase/* ──► firebase/core
   └── *-firebase ──► common/cloud-sync · common/device-session (포트를 Firebase 로 구현)
공개 SDK (net.plumt.*) ◄── admob · permission · location-provider · moon-viewing · social-account · navigation-base
```

- `fundamental/common` 은 다른 project 를 전혀 의존하지 않는 최하위 모듈이며, 저장소에서 직접 의존하는 모듈 수가 가장 많습니다.
- 계약만 필요한 모듈(analytics, favorites, theme-mode, search, threshold-alert, backup, connectivity, account-deletion-core 등)은 project 의존이 0개입니다. 무거운 그래프를 소비자에게 끌고 가지 않기 위해서입니다.
- 공개 시그니처에 노출되는 타입의 의존은 `api`, 내부 구현용은 `implementation` 으로 구분합니다.

## 공통 설계 원칙

1. **포트(계약)와 구현의 분리**: 저장이 필요한 기능(favorites, theme-mode, search, coachmark 의 완료 여부)은 인터페이스(포트)만 두고 구현은 앱이 Hilt 로 바인딩합니다. Room 처럼 제네릭 구현이 불가능하거나 앱마다 저장소가 다르기 때문입니다. 서버가 필요한 엔진(cloud-sync, device-session)도 포트와 규칙만 common 에 두고, Firebase 구현은 firebase 그룹의 `*-firebase` 모듈로 나눕니다.
2. **플러그인식 확장은 Hilt Multibindings**: analytics 로거, FCM 핸들러, 알람 재예약자(`AlarmRescheduler`)는 `@IntoSet` 으로 기여하고, 모듈이 `@Multibinds` 로 빈 집합을 선언해 아무도 등록하지 않아도 빌드가 깨지지 않게 합니다.
3. **앱별 값은 주입, 모듈에는 박지 않음**: API 서비스 키, base URL, DB 이름, 광고 단위 ID, 분석 SDK 는 모두 한정자(qualifier)나 파라미터로 받습니다. 키는 NativeConfig 에서 앱이 읽어 제공합니다.
4. **빌드 시점 가드**: `FirebaseConfigGuard`(google-services 적용 확인), `ConsumerRulesGuard`(직렬화 DTO 의 keep 규칙 확인), `HiltWorkerGuard`(WorkManager 워커 팩토리 생성기 누락 확인)가 규칙 위반을 빌드에서 막습니다.
5. **실패는 값으로, 취소는 전파**: 외부 호출 실패는 `null` / `false` / `Result` / `Failure` 값으로 접어 호출부로 예외가 새지 않게 하되, 넓은 `catch` 첫 줄에서 `rethrowIfCancellation()` 을 불러 코루틴 취소는 삼키지 않습니다.
6. **시각 주입**: 시각은 `TimeProvider` 로만 읽어 서버 시간 보정을 받게 하고, 테스트에서 고정할 수 있게 합니다.
7. **UI 문구와 도메인 분리**: 판정 모듈(moon-viewing, threshold-alert, location-provider, mood-stats, text-proofread 등)은 문구를 만들지 않고 값만 돌려줍니다. 표시는 소비 화면이 합니다.
8. **규약 플러그인과 Version Catalog**: 모든 모듈이 `convention.android.library` 를 기본으로, 필요에 따라 `convention.android.hilt`, `convention.android.compose`, `convention.buildconfig`, `convention.screenshot` 을 얹고, 라이브러리 버전은 Version Catalog 로만 참조합니다. minSdk 는 29 입니다.
9. **R8/keep 은 consumer-rules.pro**: 소비 앱에 전파해야 할 keep 규칙은 각 모듈의 `consumer-rules.pro` 에만 둡니다.
10. **모듈 문서의 2층 구조**: 모듈마다 짧은 `AGENTS.md`(지켜야 할 것, 의존)와 `docs/`(API, DESIGN, CAVEATS, DECISIONS, ERRORS, TROUBLESHOOTING 등)로 문서가 나뉩니다. 이 레포의 그룹별 문서는 그 요약입니다.
