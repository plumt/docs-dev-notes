# Sogon (소곤)

틈틈이 마음을 적는 감정일기 앱이다. 기분을 5단계로 고르고 2,000자까지 글을 쓰며, 시간·날씨와 사진 3장을 함께 남긴다. 글은 기기 안에서 암호화해 저장하고, 로그인하면 암호화한 글을 서버에 보관해 다른 기기에서 이어 쓸 수 있다. 개발 중이며 아직 출시하지 않았다.

## Basic Information

- **App Name**: 소곤
- **Package ID**: `com.plumt.sogon` (dev 플레이버는 `.dev` 접미사, 코드 namespace 는 `com.yunseong.sogon`)
- **Min SDK**: 29
- **Target SDK**: 36
- **Status**: In Development
- **Gradle 경로**: `:apps:sogon`
- **플레이버**: `dev` · `prod` (규약 플러그인의 allowlist 가 생성). 환경마다 Firebase 프로젝트를 따로 쓴다
- **딥링크 스킴**: `yunseong-sogon`

## Description

하단 탭이 없는 앱이다. 오늘 화면이 홈이고, 오늘 화면 상단 아이콘 4개(달력·돌아보기·알림·설정)와 카드·버튼으로 다른 화면에 들어간다. 앱 모듈은 앱 셸·딥링크·시작 흐름(스플래시·시작·잠금) 배선만 하고, 화면은 전부 feature 모듈이 소유한다.

앱의 모토는 "새싹 키우기"다. 글을 저장하면 새싹에 물을 주고, 꾸준히 쓰면 자란다. 다 자란 나무는 정원에 옮겨 심고 다음 나무를 고른다.

## Features

- **기분과 기록**: 기분 5단계, 2,000자 글, 시간·날씨(기상청 단기예보, 대략적 위치)와 사진 3장
- **새싹과 정원**: 글을 저장하면 새싹에 물을 주고, 다 자란 나무는 정원에 옮겨 심는다. 두 번째 나무부터는 8종 중 하나를 고른다
- **타임캡슐**: 글을 봉인하고 여는 날을 정해, 그날 알림을 받는다
- **달력과 돌아보기**: 날짜별 대표 기분, 월별 기분 분포·시간대·요일·날씨 통계, 한 달 요약 카드
- **기록 찾기**: 기기 안 낱말 검색과 별표·기분·사진·기간 필터
- **앱 잠금**: PIN·패턴·생체 인증 중 하나로 잠금
- **알림**: 1년 전 오늘, 기록 리마인드, 타임캡슐 열림 알림과 알림함
- **로그인과 동기화**: Google·카카오·네이버 로그인, 로그인 없이 시작하기도 가능. 암호화한 글을 서버에 보관해 기기 간 이어 쓰기
- **광고**: AdMob 배너(오늘 화면)·네이티브(돌아보기 목록)·보상형·종료 팝업 네이티브

## 구조

```
:apps:sogon                   조립 (앱 셸, 딥링크, 내비 그래프, 플레이버)
 ├─ core:{database, diary, sprout, sprout-history, cloud-account, daily-push, weather}
 │    + demo-seed             촬영용 데이터 진입점, debug 빌드에만 포함
 └─ feature:{splash, onboarding, today, write, sprout, calendar, search,
             capsule, review, notifications, settings, account}
```

화면은 `feature` 모듈, 데이터·규칙은 `core` 모듈에 둔다. 공용 부품은 `shared` 에서 가져온다.

### 쓰는 공용 모듈

- `core:common`: `app-shell`, `navigation-base`, `deeplink`, `database`, `period-stats`, `daily-reminder`, `time-capsule`, `theme-mode`, `growth-splash`, `weather-kma`, `location-provider`, `social-account`, `admob`
- `core:firebase`: `core`, `crashlytics`, `app-check`, `remote-config`
- `feature`: `lock`(앱 잠금), `image-picker`, `notification-inbox`, `app-update`, `remove-ads`
- 소셜 로그인은 공개 SDK [sdk-kotlin-social-login](https://github.com/plumt/sdk-kotlin-social-login) 의 Google·카카오·네이버 모듈을 쓴다

## 데이터와 보안

- 로컬: 기기 안 암호화 Room. 기록·타임캡슐·새싹·정원·알림함을 저장한다
- 서버: 로그인한 경우 암호화한 글만 서버에 보관한다
- 키·클라이언트 ID 는 `clients/sogon/config.json` 으로만 관리하고 NDK 로 숨겨 구워 넣는다. 값은 저장소에 싣지 않는다
- 정확 알람·정확한 위치 권한은 매니페스트에서 뺀다. 날씨는 대략적 위치만 쓴다
- 앱은 온라인 상태를 전제로 한다

## Build Configuration

```bash
./gradlew :apps:sogon:assembleDevDebug
./gradlew :apps:sogon:assembleProdRelease
./gradlew :apps:sogon:installDevDebug
```

운영 릴리스는 `preBuildVerify` 가 필수 설정 키(약관·처리방침 URL)가 비었거나 테스트용 광고 ID 가 들어 있거나 딥링크 스킴이 매니페스트와 다르면 빌드 전에 멈춘다.

## Notes

- 시작 흐름(스플래시·시작·잠금)에는 하단 배너와 종료 팝업을 붙이지 않는다. 배너는 오늘 화면에만 표시한다
- 촬영용 데이터 진입점(`demo-seed`)은 debug 빌드에만 포함되며 release 에는 코드도 매니페스트도 없다
