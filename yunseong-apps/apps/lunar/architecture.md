# 루나 아키텍처

[← 루나 README](README.md) · [기능 상세](features.md) · [릴리스 노트](release-notes.md)

[모듈](#모듈-구성과-경계) · [내비게이션](#화면-소유와-내비게이션) · [앱 셸](#앱-셸-조립-순서) · [스플래시 전환](#스플래시--홈-전환) · [딥링크](#딥링크) · [데이터](#데이터-흐름) · [알림](#알림-파이프라인) · [달 그림](#달-위상-그림) · [빌드·보안](#빌드와-보안-구성) · [의존](#의존-모듈) · [설계 결정](#주요-설계-결정) · [함정](#알려진-함정)

## 모듈 구성과 경계

```mermaid
flowchart LR
    app[":apps:lunar<br/>Application · MainActivity<br/>di/ · navigation/"]
    subgraph tabs["feature: 탭"]
        home[home]
        calendar[calendar]
        explore[explore]
        sky[sky]
        settings[settings]
    end
    splash["feature:splash<br/>앱 NavGraph 가 직접 연결"]
    notification["feature:notification<br/>FCM 핸들러 + 알림함"]
    common["core:common<br/>달 그림 · 포맷 · 모델<br/>알림 설정 · 테마"]
    seed["core:demo-seed<br/>촬영용 데이터 (debug 전용)"]
    shared["shared:*<br/>앱 셸 · 내비게이션 · Paper 디자인 시스템<br/>광고 · Firebase"]
    sdk["공개 SDK<br/>net.plumt.astro · permission · ads"]

    app --> tabs & splash & notification
    app -. debugImplementation .-> seed
    tabs & splash & notification --> common
    common --> shared & sdk
```

- 앱 모듈은 Application·MainActivity 와 `di/`·`navigation/` 패키지만 가진다. 화면 코드가 앱 모듈에 들어오면 빌드 규약 검사(Guard)가 구성 단계에서 빌드를 멈춘다.
- 의존 방향은 `feature -> core:common -> shared` 한쪽뿐이다. `core:common` 은 feature 를 역참조하지 않는다.
- 달 천문 계산은 앱이 아니라 공개 SDK [sdk-kotlin-astro](https://github.com/plumt/sdk-kotlin-astro) 에 있고, Hilt 제공은 `core:common` 이 맡는다.
- 각 feature 는 `convention.feature` 규약 플러그인으로 library·hilt·compose 설정과 공용 presentation·ui·디자인 시스템 의존을 받는다.
- `core:demo-seed` 는 `debugImplementation` 으로만 붙고 코드가 `src/debug` 에만 있어 운영 빌드에 실리지 않는다. 스토어 스크린샷을 같은 데이터로 다시 찍으려고 만들었다.

## 화면 소유와 내비게이션

| 화면 | 그래프 등록 주체 |
|---|---|
| 스플래시 | 앱 `NavGraph` 가 직접 연결하고 시작 목적지로 둔다 |
| 홈, 달력, 달 탐구, 하늘, 설정 | 각 feature 모듈이 `FeatureDestination` 을 `@IntoSet` 으로 자가등록 |
| 알림함 | 앱 `NavGraph` 가 직접 연결, 바텀바 숨김 |

부팅 뒤 어디로 갈지는 앱 정책이라 스플래시만 앱이 소유한다. 나머지는 feature 가 route 상수와 등록 순서를 정하고, 앱은 그 집합을 순서대로 펼 뿐이다. 앱이 아는 것은 route 상수와 탭 라벨·아이콘뿐이다.

## 앱 셸 조립 순서

`MainActivity` 는 공용 셸 호스트(`ShellHostActivity`)를 상속하고 앱 셸 명세만 넘긴다(2026-11-20). 아래 조립은 셸이 명세대로 세운다.

1. 테마 - 공용 `AppThemeHost` 에 Midnight 팔레트와 달 그림 색을 얹는다. Material 색도 이 팔레트에서 파생되어 공용 다이얼로그도 같은 톤이다
2. 딥링크 배선 - 라우터 부착·해제와 큐 소비
3. 종료 확인 - 공용 가드가 뒤로 가기가 앱을 떠날 때만 팝업을 띄운다. 다른 탭의 뒤로 가기는 가로채지 않는다
4. `AppShell` - 바텀 슬롯에 배너 광고와 바텀바를 세로로 얹어 둘이 함께 나타나고 사라진다
5. `NavGraph` - 셸이 계산한 하단 여백만 받는다. 화면 사이 이동은 같은 개발자의 앱들(로픽·큐링 등)과 공통인 전환(탭 방향 밀기, 하위 화면 푸시·뒤로)을 쓰고, 하단 바도 같은 시간으로 미끄러져 나타나고 사라진다
6. 셸 overlay 슬롯 - 맨 위에 스플래시 → 홈 전환 층을 둔다. 하단 바·배너까지 덮는다

## 스플래시 → 홈 전환

스플래시의 달이 홈 카드의 큰 달 자리로 옮겨 가며 카드 면이 펼쳐지고 홈이 드러난다(총 700ms).

> [!NOTE]
> 2026-11 에 넣었고 아직 출시 전이다(다음 버전).

```mermaid
sequenceDiagram
    participant S as 스플래시
    participant L as 셸 전환 층
    participant H as 홈
    S->>L: 달·캡션 위치, 끝 위상 보고
    L->>L: 전환 층을 먼저 켬
    L->>H: 한 프레임 뒤 내비게이션
    H->>L: 첫 값 · 달 비트맵 · 달·카드 위치 보고
    alt 요청 후 500ms 안에 네 조건 충족
        L->>H: 달을 홈 카드 자리로 이동 (700ms), 덮개 → 카드 면 → 달 순서로 걷음
    else 시간 초과
        L->>H: 이동 없이 층 전체 150ms 페이드
    end
```

- 홈이 아래에 다 그려진 뒤에 시작한다. 조건은 넷 모두다: 홈 첫 값이 들어옴, 달 비트맵이 캐시에 있음, 달·카드 위치가 측정됨, 요청 뒤 250ms. 요청부터 500ms 안에 풀리지 않으면 이동 없이 층 전체를 150ms 페이드로 걷는다
- 좌표는 적어 두지 않고 홈·스플래시가 보고한 실측값만 읽는다. 상태바·글자 배율·화면 폭이 높이를 바꾸기 때문이다
- 깜빡임을 막으려고 위층은 아래층이 다 드러난 뒤에만 사라지고(덮개 → 카드 면 → 달), 층의 달은 홈과 같은 그리기 함수·같은 비트맵을 쓴다. 마지막 프레임이 홈과 같아야 층을 걷는다
- 층을 먼저 켜고 한 프레임 뒤 내비게이션한다. 스플래시 퇴장·홈 진입 애니메이션은 끈다
- 최초 실행처럼 홈이 권한 안내에 가려질 예정이면 전환을 켜지 않는다. 줄임 동작 설정이면 그리지 않고, 딥링크·알림으로 홈이 아닌 곳에 가면 켜지 않는다
- 홈의 자동 위치 권한 요청은 권한 안내가 닫히고 전환 층이 끝난 뒤에만 한다. OS 권한 창이 안내·전환 위에 겹치지 않게 하려는 것이다

## 딥링크

host -> route 매핑 하나가 기준이다. 화이트리스트는 이 맵의 키로 만들고 라우터는 이 맵 자체를 받는다. 두 곳을 따로 적던 시절 한쪽만 고쳐 조용히 어긋난 일이 있어 한 곳으로 합쳤다.

- 경로 없는 host 형태만 통과하고 쿼리는 버린다. 탭은 누구나 열 수 있고, 알림함은 자기 앱에서 온 링크만 받는다
- 파싱·화이트리스트·발신자 신뢰 판정은 공개 딥링크 SDK [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) 가 하고, 라우터는 검증이 끝난 host 를 옮기기만 한다
- 콜드 스타트 링크는 내비게이션보다 먼저 도착하므로 큐(최근 1개)에 넣고 배선 이펙트가 소비한다

## 데이터 흐름

```mermaid
flowchart LR
    time["TimeProvider<br/>지금 + 자정마다"] --> vm[ViewModel]
    vm --> sdk["달 계산 SDK<br/>Meeus"]
    sdk --> state[UiState]
    vm -. App Check 토큰으로 호출 .-> proxy["서버 프록시<br/>천문현상 · 단기예보"]
    proxy -. 응답 .-> vm
    state --> ui[Compose]
```

- 홈은 계산 값을 먼저 내보내고, 이어서 관측 지점·월출·월몰과 날씨를 덧붙여 다시 내보낸다
- 시각은 항상 `TimeProvider` 로만 읽어 테스트에서 고정할 수 있고, 날짜 경계는 한국 시간으로 자른다
- 위상 시각과 이름은 홈·달력·하늘이 같은 계산 경로를 쓰고, 앱 모듈 테스트가 세 화면의 값이 같은지 확인한다
- 실패는 1회성 이벤트가 아니라 상태로 알린다. 실패는 그 화면을 보는 동안 계속 참인 사실이라서다
- 천문현상·단기예보는 공공데이터 키가 필요해 서버 프록시를 거친다. 앱은 App Check 토큰만 붙이고 키를 갖지 않는다

## 알림 파이프라인

```mermaid
flowchart LR
    fcm["FCM<br/>data-only"] --> svc[공용 FCM 서비스]
    svc --> router[메시지 라우터]
    router --> handler[달 이벤트 핸들러]
    handler --> toggle{"알림 토글<br/>켜짐?"}
    toggle -- 예 --> shownoti["로컬 알림<br/>+ 알림함 저장"]
    toggle -- 아니오 --> drop[버림]
```

- 서버가 달 이벤트를 data-only 로 보낸다. notification 페이로드를 붙이면 백그라운드에서 핸들러가 불리지 않는다
- 알림은 두 갈래(달의 위상 / 특별한 달)이고 갈래마다 토픽이 따로다. 토글 둘은 독립이며 기본값은 둘 다 꺼짐(opt-in)이다
- 토글은 토픽 구독과 핸들러 쪽에서 두 번 확인한다. 끄기는 저장이 먼저라 구독 해제가 실패해도 핸들러가 막는다
- 켜기는 반대로 토픽 구독이 성공해야 ON 을 저장한다. 실패하면 OFF 를 저장하고 안내를 보낸다
- 안내 문구는 상태 필드가 아니라 일회성 효과로 보낸다. 상태에 두면 회전 시 같은 토스트가 반복된다
- 알림 설정은 DataStore 에 둔다. 이 기능 전용이고 Flow 구독이 필요해서다

## 달 위상 그림

`MoonPhaseImage` 는 달 사진 한 장을 원 안에 그리고 위상 값으로 만든 그림자를 Canvas 로 얹는다. 명암 경계는 타원 호로 만든 경로이고 신월·보름·반달 부근만 별도 모양으로 붙인다. 그림자 경계에는 약한 블러를 준다. 목록·타임라인은 같은 그림의 얇은 래퍼(`MoonPhaseThumb`)를 쓴다. 접근성 설명은 같은 위상 값(또는 호출부가 넘긴 그날 이름)으로 만든다.

달 사진은 스플래시 중에 백그라운드에서 디코딩해 캐시(`MoonBitmapCache`)에 둔다. 홈 첫 프레임에서 디코딩하느라 달이 비어 보이는 것을 막고, 전환 층과 홈이 같은 비트맵을 쓰게 하려는 것이다.

## 빌드와 보안 구성

- **규약 플러그인**: 플레이버·서명·가드는 `convention.android.application` 이 만든다. 앱 `build.gradle.kts` 에서 플레이버·서명을 다시 선언하지 않는다
- **NativeConfig**: 설정 JSON 을 빌드 때 암호화된 C 소스로 만들어 NDK 로 빌드하고 JNI 로 복호화한다. 비밀 값이 소스나 리소스에 평문으로 남지 않는다
- **빌드 전 검증(`preBuildVerify`)**: prodRelease 의 테스트 광고 ID 검사, 딥링크 스킴 선언 검사, release 서명 검사. 소스에 광고 ID 리터럴이 있어도 빌드를 멈춘다
- **크래시 리포트**: crashlytics 모듈을 의존하면 공용 로거에 리포터가 꽂힌다. 릴리스에서 오류 로그가 버려져 딥링크·알림 경로 오류를 볼 수 없던 문제를 풀려고 붙였다
- **API 키**: 공공데이터 키는 앱에 두지 않는다. 서버 프록시가 App Check 로 호출자를 확인한 뒤 키를 붙인다
- **광고 ID**: 빌드 스크립트·소스에 리터럴로 두지 않는다. prodRelease 에 테스트 광고 ID 가 남아 있으면 빌드 전 검증이 막는다
- **서명**: 릴리스 서명 정보는 환경변수나 로컬 설정에서 읽고, 서명 키는 buildType 이 아니라 플레이버로 가른다. 릴리스는 R8 을 켠다
- **Firebase**: 이 앱 전용 프로젝트를 쓰며 다른 앱 설정과 섞지 않는다

### 빌드 명령

```bash
./gradlew :apps:lunar:assembleDevDebug      # 디버그 (dev)
./gradlew :apps:lunar:assembleProdRelease   # 릴리스 (prod)
./gradlew :apps:lunar:installDevDebug
./gradlew :apps:lunar:testDebugUnitTest     # 유닛·스크린샷 테스트
```

### 운영 메모

- 앱 이름은 `src/dev`·`src/prod` 의 문자열 리소스로 갈린다(dev 는 "루나 DEV")
- 테마는 밤하늘(Midnight) 팔레트 고정이며 시스템 라이트/다크 설정을 따르지 않는다
- 자동 백업은 꺼져 있어 새 기기에서는 알림 설정이 기본값(꺼짐)으로 시작한다

## 의존 모듈

<details>
<summary><b>앱 전용 모듈 10개</b></summary>

| 모듈 | 역할 |
|---|---|
| `:apps:lunar` | 앱 조립 (Application, MainActivity, DI, 내비게이션) |
| `core:common` | 달 위상 그림, 포맷, 모델, 알림 설정(DataStore), 테마 |
| `core:demo-seed` | 스토어 스크린샷 촬영용 데이터 (debug 빌드 전용) |
| `feature:home` · `calendar` · `explore` · `sky` · `settings` | 탭 화면 |
| `feature:splash` | 시작 화면 (앱 NavGraph 가 직접 연결) |
| `feature:notification` | 달 이벤트 FCM 핸들러와 알림함 화면 |

</details>

<details>
<summary><b>공유 모듈과 공개 SDK</b></summary>

| 분류 | 모듈 |
|---|---|
| 공개 SDK | `net.plumt.astro:lunar` 0.2.0 (달 계산), `net.plumt.permission` (권한), `net.plumt.ads` (광고), `net.plumt.deeplink` (딥링크 검증, `navigation-base` 가 노출) |
| 앱 셸·화면 | `common:app-shell`, `common:ui-base`, `feature:app-update:splash-base` |
| 광고·결제 | `common:admob`, `common:billing` |
| 외부 데이터 | `common:astro-event`, `weather-kma`, `wikipedia`, `moon-viewing`, `location-provider`, `permission` |
| Firebase | `firebase:messaging`, `crashlytics`, `app-check` |
| 공용 화면 | `feature:app-update`, `notice`, `legal`, `webview`, `permission-notice`, `remove-ads`, `notification-settings`, `oss-licenses`, `notification-inbox:*`, `common:settings-ui` |

</details>

## 주요 설계 결정

| 시기 | 결정 | 이유 |
|---|---|---|
| 2026-12 | 위상 ΔT 보정과 같은 달 두 번 드는 위상 처리를 앱에서 걷어내고 SDK 0.2.0 결과를 바로 씀 | SDK 가 같은 처리를 하게 됐다. 2025~2060 위상 1,781건을 서버와 대조해 종류·날짜 불일치 0, 분 불일치 2건 |
| 2026-11 | 홈 자동 위치 권한 요청을 권한 안내·전환 뒤로 미룸 | OS 권한 창이 권한 안내와 전환 층 위에 먼저 떴다 |
| 2026-11 | 화면 이동에 공통 전환과 하단 바 슬라이드 적용 | 같은 개발자의 다른 앱(로픽·큐링)과 움직임을 맞췄다 |
| 2026-11 | 스플래시 → 홈 "달이 자리로" 전환 추가, 좌표는 실측값만 읽음 | 디자인 시안에서 확정한 "달이 자리로" 안을 구현했다. 상태바·글자 배율·화면 폭이 기기마다 달라 고정 좌표로는 끝 프레임이 홈과 어긋난다 |
| 2026-11 | 위상 사건 시각에 서버 푸시와 같은 ΔT 보정 적용 | 서버 푸시가 쓰는 시각과 화면 표기가 같아야 알림과 화면이 어긋나지 않는다 |
| 2026-11 | 같은 달 두 번 드는 위상을 앱이 모아 씀 | SDK 의 다가오는 사건 목록이 앞의 위상을 빼 홈·달력에서 빠졌다 |
| 2026-11 | 위치를 대략 위치로만 요청 | 스토어 신고와 코드가 어긋났고, 월출·월몰은 수 km 오차에 수십 초뿐이다 |
| 2026-11 | 공용 화면(설정·팝업·권한 안내)의 문구·순서를 당시 7개 앱 공통으로, 모양은 공용 Paper 디자인 시스템으로 통일 | 앱마다 같은 화면이 다르게 보였다. 문구는 공용 모듈이, 색은 앱 테마가 정한다 |
| 2026-11 | 권한 요청을 공개 권한 SDK 로 전환 | 앱마다 쓰던 공용 권한 모듈 묶음을 SDK 하나로 대체했다 |
| 2026-11 | 오프라인 새 실행 차단 | 앱 전체를 온라인 유지 기본으로 맞췄다 |
| 2026-10 | 천문현상·단기예보를 서버 프록시로 호출 | APK 에서 공공데이터 키를 뽑을 수 있었다 |
| 2026-10 | 화면이 실제 상태바 높이만큼 위 여백을 둔다 | 고정 여백만 쓰면 홈 상단 버튼이 상태바와 겹쳐 눌리지 않았다 |
| 2026-09 | 공공데이터 위상 API 경로 제거, Meeus 일원화 | 하루 한 번 월령만 제공되어 삭망 보간 오차가 컸다 |
| 2026-09 | 크래시 리포터를 로거에 연결 | 릴리스에서 오류 로그가 통째로 버려졌다 |
| 2026-08 | 화면 다섯을 feature 모듈로 분리, 탭은 자가등록, 스플래시만 앱 소유 | 앱 직속 코드 비율이 높았고, 스플래시까지 자가등록하면 스플래시가 홈 route 를 알아야 한다 |
| 2026-08 | 딥링크 host 매핑을 하나로 통합 | 화이트리스트와 라우터를 따로 적어 조용히 어긋났다 |
| 2026-08 | dev·prod 플레이버와 앱 셸을 공용으로 이관 | 서명 분기와 Activity·Scaffold 골격이 앱마다 복제되어 있었다 |

## 알려진 함정

> [!WARNING]
> 아래는 고치다 실제로 밟은 문제들이다. 같은 구조를 건드릴 때 먼저 확인한다.

- 조립 전용 의존(FCM 핸들러, 알림함 구현)은 앱 소스가 import 하지 않는다. 빼면 빌드는 통과해도 기능이 사라지거나 Hilt 컴파일이 멈춘다
- 전환 층은 홈이 첫 값을 그린 뒤에야 풀린다. 홈이 준비 신호나 측정 보고를 빼면 매번 500ms 상한에 걸려 대체 페이드로만 넘어간다
- 시스템 바 스타일은 어두운 쪽으로 고정한다. 앱은 늘 밤하늘 테마인데 기본값은 기기 모드를 따라 라이트 모드에서 상태바 아이콘이 묻힌다
