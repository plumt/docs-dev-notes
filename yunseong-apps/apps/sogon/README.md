# Sogon (소곤)

하루 중 틈날 때 짧게 여러 번 쓰는 나만의 감정일기다. 기록할 때마다 새싹에 물을 주고, 꾸준히 쓰면 자라고 오래 쉬면 시든다. 기록은 기기 안 암호화 DB 에 저장하고, 로그인은 선택이다. 로그인하면 기록을 암호화해 서버에 올리고 기기 사이에 맞춘다. 2026-11-28 에 만들기 시작했고 아직 출시하지 않았다.

상세 문서: [architecture.md](architecture.md) (구조·설계 결정) · [features.md](features.md) (화면·기능별 동작)

## Basic Information

- **App Name**: 소곤 (기획상 Play 제목 "소곤 - 틈틈이 쓰는 감정일기", dev 플레이버는 "소곤 DEV")
- **Package ID**: `com.plumt.sogon` (dev 플레이버는 `.dev` 접미사)
- **Version**: 1.0.0 (1) — 출시 전 초기값
- **Min SDK / Target SDK**: 29 / 36
- **Status**: 미출시 (개발 중)
- **Gradle 경로**: `:apps:sogon`
- **플레이버**: `dev` · `prod` (규약 플러그인이 생성)

## Description

하단 탭이 없는 앱이다. 오늘 화면 하나가 홈이고, 상단 아이콘 넷(달력·돌아보기·알림·설정)과 새싹 카드, '지금 마음 적기' 버튼으로 나머지 화면에 들어간다. 공유 기능은 없고 톤은 차분하게, 화면마다 기능 하나로 잡았다.

시작은 스플래시 관문이 정한다. 버전 확인(온라인 필수)을 마치면 첫 실행은 시작 화면, 잠금이 켜져 있으면 잠금 해제, 그 밖에는 오늘로 보낸다. 오늘로 가는 콜드 스타트에서는 스플래시의 씨앗이 지금 단계까지 자라며 오늘 화면 새싹 카드 자리로 옮겨 간다.

앱 모듈은 진입점·셸·내비게이션·DI 배선만 갖는다. 화면은 feature 모듈 12개가, 기록·새싹·동기화·날씨 같은 도메인은 core 모듈 8개가 소유한다.

## Features

- **오늘**: 오늘 날짜, 새싹 카드, 오늘 기록 타임라인, 1년 전 오늘 카드, 기록 상세(별표·고치기·지우기)
- **쓰기**: 바텀 시트로 기분 5단계·시각·날씨·글(2000자)·사진 3장을 적는다. 온디바이스 문장 다듬기, 저장 뒤 물 주기 연출
- **새싹**: 성장 인정 일수로 11단계까지 자라는 새싹, 정원, 새 씨앗 고르기(8종), 보상형 광고로 비 오는 날·화분/씨앗 꾸미기 해금
- **달력·기록 찾기**: 날짜별 대표 기분 점, 기기 안 낱말 검색과 필터(별표·기분·사진·기간)
- **타임캡슐**: '미래의 나에게' 글을 여는 날까지 봉인, 여는 날 아침 알림
- **돌아보기·이달의 나**: 월별 마음 분포·시간대·요일·날씨별 기분, 이어 쓰기 일수, 한 달 요약 카드를 기기에 그림으로 저장
- **알림**: 기록 리마인드(하루 한 번), 1년 전 오늘, 이어 쓰기 기념, 타임캡슐 열림, 새싹 목마름·시듦 안부. 모두 알림함에 남는다
- **설정**: 앱 잠금(PIN·패턴·생체)과 복귀 잠금, 최근 앱 화면 가리기, 기록 알림 시각, 날씨 자동 기록, 글씨 크기·테마, 모든 기록 지우기, 계정, 공지·약관·처리방침·오픈소스 라이선스
- **계정(선택)**: Google·카카오·네이버 로그인, 기기 사이 동기화, 한 번에 한 기기만 활성, 로그아웃·탈퇴
- **광고**: AdMob 배너(오늘 화면), 네이티브(돌아보기 목록 맨 아래 한 자리), 보상형(새싹 꾸미기 해금), 종료 팝업. 쓰기·잠금·시작 흐름에는 광고가 없다

## Dependencies

### 앱 전용 모듈 (21개 = 앱 1 + core 8 + feature 12)
- `:apps:sogon:core:diary` / `sprout` / `sprout-history` - 기록 도메인, 새싹 규칙과 그림, 지난 시점 새싹 되짚기
- `:apps:sogon:core:database` - 암호화 Room 저장소와 동기화 장부 어댑터
- `:apps:sogon:core:cloud-account` - 로그인·동기화·기기 세션·탈퇴 조정
- `:apps:sogon:core:daily-push` - 매일 저녁 신호 푸시를 받아 새싹 안부를 기기 안에서 판정
- `:apps:sogon:core:weather` - 대략적 위치와 기상청 단기예보로 날씨 자동 기록
- `:apps:sogon:core:demo-seed` - 시험·스토어 촬영용 데이터(debug 빌드 전용)
- `:apps:sogon:feature:splash` / `onboarding` / `today` / `write` / `sprout` / `calendar` / `search` / `capsule` / `review` / `notifications` / `settings` / `account` - 화면

### 공유 모듈
- 공개 SDK: 소셜 로그인 [sdk-kotlin-social-login](https://github.com/plumt/sdk-kotlin-social-login)(`net.plumt.sociallogin`), 사진 썸네일 압축 `net.plumt.image`, 광고 `net.plumt.ads`(공용 admob 어댑터 경유), 권한 `net.plumt.permission`
- `:shared:core:common:app-shell`, `deeplink`, `navigation-base`, `designsystem`, `ui`, `theme-mode` - 셸·딥링크·내비게이션·Paper 디자인 시스템·테마와 글씨 크기
- `:shared:core:common:database` - Keystore 키로 여는 암호화 Room 팩토리
- `:shared:core:common:cloud-sync`, `device-session`, `account-deletion-core`, `social-account` - 동기화 엔진, 단일 기기 세션, 탈퇴 순서, 소셜 연결 해제
- `:shared:core:firebase:auth`, `functions`, `firestore`, `database`, `cloud-sync-firebase`, `device-session-firebase`, `sync-heads-firebase` - 위 포트의 Firebase 구현(사진 썸네일용 `storage` 는 `cloud-sync-firebase` 가 끌어온다)
- `:shared:core:common:growth`, `growth-splash`, `period-stats`, `mood-stats`, `calendar`, `search`, `time-capsule`, `daily-reminder`, `text-proofread` - 성장 계산, 스플래시 성장 연출, 이어 쓰기·기념, 기분 집계, 월 이동, 낱말 검색, 타임캡슐, 하루 리마인드, 문장 다듬기
- `:shared:core:common:weather-kma`, `location-provider`, `permission`, `image-thumbnail`, `admob` - 단기예보, 현재 위치 1회, 권한 연결, 사진 방향 보정, 광고
- `:shared:core:fundamental:local-notification`, `alarm` - 시스템 알림, 부팅 뒤 알람 재예약
- `:shared:core:firebase:core`, `crashlytics`, `app-check`, `remote-config`, `messaging` - 초기화, 크래시 리포트, 호출 검증, 원격 설정, FCM
- `:shared:feature:lock:*`, `notification-inbox:*`, `app-update`(+ `splash-base`), `notice`, `permission-notice`, `remove-ads`, `image-picker`, `image-saver`, `chart`, `settings-ui`, `legal`, `webview`, `oss-licenses`, `account-deletion`

### 주요 라이브러리
Hilt, Jetpack Compose + Material 3, Navigation Compose, Kotlin Coroutines/Flow, Room, WorkManager(Hilt Worker), ML Kit GenAI Proofreading, Firebase Auth / Firestore / Storage / Realtime Database / Functions / FCM / Crashlytics / App Check / Remote Config

### 외부 서비스
- Firebase: 이 앱 전용 프로젝트. dev·prod 가 한 프로젝트를 나눠 쓰고 FCM 토픽은 dev 에 접미사를 붙여 가른다
- AdMob, Google·카카오·네이버 로그인, 기상청 단기예보(서버 프록시 경유)
- 서버 함수·보안 규칙·계약 정본은 별도 저장소에서 관리하고, 앱은 계약 사본으로 호출 모양을 대조한다

## 설정값과 키 관리

- 비밀 설정값은 소스에 적지 않는다. 빌드 때 암호화해 NDK 네이티브 라이브러리에 넣고 런타임에 JNI 로 복호화한다
- 공공데이터 API 키는 앱에 두지 않는다. 서버 프록시가 App Check 로 호출자를 확인한 뒤 키를 붙인다
- 약관·처리방침 주소는 release 빌드 전 검증이 비었는지 막는다. 운영 광고 ID 자리에 테스트 ID 가 남아도 막는다
- 매니페스트에 들어가야 하는 값(광고 앱 ID, 카카오 리다이렉트 스킴)만 빌드 때 플레이버별 자리표시자로 넣는다

## Build Configuration

```bash
./gradlew :apps:sogon:assembleDevDebug      # 디버그 (dev)
./gradlew :apps:sogon:assembleProdRelease   # 릴리스 (prod)
./gradlew :apps:sogon:installDevDebug
```

앱 모듈 Robolectric 테스트(시작 흐름 분기를 실제 Room 으로, 스플래시 그림을 Compose 트리로 확인), 모듈별 ViewModel·규칙·화면 테스트, 서버 계약 사본 대조 테스트, Appium E2E(debug 전용 시험 데이터·시험용 시계)로 검증한다.

## Notes

- 앱 이름은 `src/dev`·`src/prod` 의 문자열 리소스로 갈린다. 런처 아이콘은 세이지 바탕에 영문 워드마크 SOGON 과 잎 한 장이다
- 테마는 시스템·밝게·어둡게 중 고른다. Paper 디자인 시스템(크림 바탕, 그림자 없음)에 강조색 세이지를 얹는다
- 정확한 위치와 정확 알람 권한은 매니페스트에서 뺀다. 위치는 대략적 위치만 쓴다
- 릴리스는 R8 을 켠다
