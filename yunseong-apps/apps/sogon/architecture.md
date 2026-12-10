# 소곤 아키텍처

[← 소곤 README](README.md) · [기능 상세](features.md)

[모듈](#모듈-구성과-경계) · [내비게이션](#화면-소유와-내비게이션) · [시작 흐름](#시작-흐름) · [앱 셸](#앱-셸) · [딥링크](#딥링크) · [데이터](#데이터-구조) · [동기화](#동기화-구조) · [알림](#알림-파이프라인) · [빌드·보안](#빌드와-보안-구성) · [의존](#의존-모듈) · [설계 결정](#주요-설계-결정) · [겪은 문제](#겪은-문제와-해결)

## 모듈 구성과 경계

```mermaid
flowchart LR
    app[":apps:sogon<br/>Application · MainActivity<br/>di/ · navigation/"]
    subgraph features["feature 모듈 12개"]
        fstart["splash · onboarding<br/>시작 흐름"]
        frecord["today · write · calendar<br/>search · capsule"]
        fgrow["sprout · review"]
        fetc["notifications · settings<br/>account"]
    end
    subgraph cores["core 모듈"]
        cdiary["core:diary<br/>기록 모델 · 저장소 포트<br/>route 상수 · 기록 카드"]
        csprout["core:sprout · sprout-history<br/>새싹 규칙 · 그림 · 지난 시점 되짚기"]
        cdb["core:database<br/>암호화 Room · 동기화 장부 어댑터"]
        ccloud["core:cloud-account<br/>로그인 · 동기화 · 기기 세션 · 탈퇴"]
        cpush["core:daily-push<br/>저녁 신호 푸시 → 새싹 안부"]
        cweather["core:weather<br/>대략 위치 + 단기예보"]
    end
    seed["core:demo-seed<br/>시험·촬영용 데이터 (debug 전용)"]
    shared["shared:*<br/>앱 셸 · Paper 디자인 시스템<br/>알림함 · 동기화 엔진 · Firebase"]
    sdk["공개 SDK<br/>소셜 로그인 · 앱 잠금 · 딥링크<br/>광고 · 권한 · 이미지 압축"]

    app --> features
    app -. debugImplementation .-> seed
    features --> cores
    cores --> shared
    cores --> sdk
```

- 앱 모듈은 Application·MainActivity 와 `di/`·`navigation/` 만 가진다. 화면은 feature 모듈에만 둔다.
- 도메인은 core 가, Room 은 `core:database` 가 가둔다. 화면은 `DiaryRepository`·`SproutRepository` 같은 포트만 알고 엔티티·DAO 를 보지 않는다.
- feature 끼리는 서로 참조하지 않는다. 다른 화면은 `core:diary` 의 route 상수로만 가리킨다. 오늘 화면이 알림 쪽에 묻는 것도 core 의 포트를 알림 feature 가 구현하는 방식이다.
- 다른 앱도 쓸 만한 규칙은 처음부터 공용 모듈로 냈다(성장 계산, 스플래시 성장 연출, 타임캡슐, 하루 리마인드, 문장 다듬기, 동기화 엔진 등). 앱에는 규칙 상수와 문구, 스키마만 남긴다.

## 화면 소유와 내비게이션

| 화면 | 그래프 등록 주체 |
|---|---|
| 스플래시, 시작, 잠금 | 앱 `SogonNavGraph` 가 직접 그리고 이동도 앱이 정한다 |
| 오늘·쓰기·새싹·달력·찾기·캡슐·돌아보기·이달의 나·알림·설정·계정 | 각 feature 모듈이 목적지를 자가등록하고 앱은 그 집합을 붙인다 |

하단 탭이 없다. 스토어 검사기는 셸의 하단 탭 목록을 필수 스크린샷 목록으로 읽기 때문에 목록에는 오늘 하나만 두고, 하위 화면은 딥링크 host 로만 잇는다.

## 시작 흐름

```mermaid
flowchart LR
    osplash["플랫폼 스플래시<br/>바탕색만"] --> splash["splash<br/>버전 확인 (온라인 필수)"]
    splash -->|"확인 실패"| blocked["차단"]
    splash -->|"첫 실행"| onboard["start<br/>시작 화면"]
    splash -->|"잠금 켜짐"| lockscr["lock<br/>잠금 해제"]
    splash -->|"그 밖"| today["today<br/>성장 연출"]
```

- 분기 규칙은 splash 모듈 한 곳에 있고, 목적지 route 는 앱이 받아 정한다. 스플래시는 다른 화면의 route 를 모른다.
- 세 시작 route 는 한 집합(`launchFlowRoutes`)으로 관리한다. 이 집합이 하단 여백 0, 딥링크 보류, 복귀 잠금 제외의 단일 출처다.
- 앱 잠금은 공개 잠금 SDK [sdk-kotlin-lock](https://github.com/plumt/sdk-kotlin-lock) 를 쓴다. SDK 는 해제 여부를 메모리에만 두므로 콜드 스타트는 늘 잠긴 채로 시작하고, Application 이 잠금 상태를 읽고 30초 복귀 잠금을 건다.
- 스플래시 그림은 갈 곳에 따라 고른다. 잠금·시작으로 가면 기본 씨앗만 보여 잠금 뒤 새싹 상태를 드러내지 않는다.

> [!WARNING]
> 시작 route 집합을 한쪽만 고치면 잠금 화면에서 딥링크가 오늘로 새거나 시작 화면에 빈 띠가 생긴다. Application 의 잠금 초기화·자동 잠금 설치가 빠지면 복귀 잠금이 걸리지 않는다.

## 앱 셸

`MainActivity` 는 공용 `ShellHostActivity` 를 상속하고, 셸은 앱 명세 하나(`sogonShellSpec`)로 선언한다.

- **테마**: 설정의 보기 값(시스템·밝게·어둡게, 글씨 단계, 내용 가리기)을 셸 테마 래퍼가 받아 적용한다. 앱 테마는 공용 모듈 `theme-stem`(Stem, 한 줄기 일기)을 쓰고 브랜드 팔레트는 `BrandTheme.kt` 한 곳에 있고 화면 코드에 색 리터럴을 두지 않는다. 글씨 배율은 대화상자·시트 창에도 내려 준다.
- **광고**: 하단 배너는 오늘 화면에만 있다(오늘이 바텀바를 열고 하위 화면이 닫는다). 종료 팝업은 공용 `HomeExitGuard` 가 오늘에서 앱을 떠날 때만 띄운다. 쓰기·잠금·스플래시·시작에는 광고가 없다.
- **복귀 잠금**: 백그라운드에 30초 이상 있다 돌아오면 지금 화면 위에 해제 화면(잠금 SDK 의 `LockGate`)을 덮는다. 풀면 떠나기 전 화면이 그대로고, 덮인 동안 배너는 갱신만 멈춘다.
- **오버레이**: 성장 연출·시작 흐름 중에는 공지 팝업을 막고, 첫 실행 권한 안내(알림·위치)는 시작 화면에도 띄운다.

## 딥링크

host -> route 매핑 하나가 기준이다. 파싱·화이트리스트·신뢰 수준 검증은 공개 딥링크 SDK [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) 가 하고, 앱 라우터는 검증이 끝난 host 를 옮기기만 한다.

- 시작 route(splash·start·lock)는 host 에 넣지 않는다. 외부에서 시작·잠금을 건너뛰는 경로를 만들지 않기 위해서다
- 시작 흐름 route 에 있는 동안 들어온 링크(알림 탭 포함)는 큐에 두고 관문을 지난 뒤 소비한다

## 데이터 구조

기록·사진 썸네일·물 사건·새싹 상태·정원·해금·타임캡슐을 한 암호화 Room 에 둔다. 키는 공용 `database` 팩토리가 Keystore 로 관리한다.

```mermaid
flowchart LR
    sheet["쓰기 시트"] --> save["DiaryRepository.save<br/>한 트랜잭션"]
    save --> entry["기록"]
    save --> thumb["사진 썸네일"]
    save --> water["물 사건"]
    save --> sprout["새싹 상태<br/>SproutRules.applyWater"]
    entry & thumb & water & sprout --> db[("암호화 Room")]
```

- 기록 쓰기와 물 주기는 한 호출이다. 비·옮겨 심기·꾸미기는 새싹 저장소 한 곳이 쓴다. 물 사건은 기록과 따로 남아 기록을 고치거나 지워도 물·점수·연속 일수는 그대로다.
- 점수는 쉬어도 줄지 않는다. 쉬는 날은 저장하지 않고 마지막 물 날로 매번 세며, 시든 새싹을 되살리는 진행(남은 물 수)만 새싹 상태에 저장해 앱을 다시 켜도 잇는다. 지난 달 단계는 저장 점수가 아니라 사건 전체를 되짚어 구한다(이달의 나).
- 사진은 원본을 복사하지 않는다. 원본 경로와 10KB 이하 WebP 썸네일만 저장한다.
- 스키마는 첫 출시 버전 1 로 접었다. 파괴적 폴백은 dev 빌드에만 켜고, 운영은 버전을 올리면 Migration 이 필수다.

## 동기화 구조

로그인은 선택이다. 로그인하지 않아도 기기 안 기록은 그대로 열린다.

```mermaid
sequenceDiagram
    participant u as 사용자
    participant acc as 계정 모듈
    participant job as 동기화 작업
    participant led as 장부 어댑터
    participant eng as 동기화 엔진
    participant srv as 서버
    u->>acc: 소셜 로그인
    acc->>srv: Firebase 세션 열기, 기기 세션 시작
    acc->>job: 동기화 요청 (WorkManager)
    job->>led: 로컬을 훑어 본문 해시로 바뀐 줄 찾기
    led->>eng: 바뀐 줄
    eng->>srv: Firestore · Storage 와 주고받기
```

- 로컬 쓰기 길에는 동기화 표시를 넣지 않는다. 동기화 때마다 장부와 로컬을 견줘 바뀐 줄을 찾으므로 대기열 표가 따로 없고, 앱이 죽어도 변경이 남는다.
- 병합은 마지막 수정 시각이 이긴다. 다만 새싹 한 줄은 처음 맞출 때만 더 자란 쪽(점수 -> 준 물 -> 먼저 심은 쪽)을 남긴다. 새 기기에서 비로그인으로 쓰다 로그인해도 오래 키운 새싹이 지워지지 않게 하려는 규칙이다.
- 사진 썸네일은 내용 해시를 id 로 써서 같은 사진을 한 번만 올린다. 원본 경로는 기기 안에만 있다.
- 한 번에 한 기기만 활성이다(`device-session`). 다른 기기가 쓰는 중이면 '이 기기로 옮길까요' 를 묻는다. 오프라인에서는 막지 않는다.
- 합치기 질문이 남은 채 새 기기로 로그인하면 세션을 열지 않고 다른 기기만 조회한다. 다른 기기가 쓰는 중이면 합치기보다 '이 기기에서 계속' 확인을 먼저 묻고, 취소하면 합치기·업로드 없이 로그아웃한다.
- 다른 계정 기록이 남은 기기에서는 사용자가 합치기·지우기를 고를 때까지 동기화하지 않는다. 다른 계정에 기록이 올라가는 사고를 막기 위해서다.
- 탈퇴는 서버 삭제가 끝난 뒤에만 기기 쪽 키·장부·계정 표시를 지운다. 기기 기록은 남는다.

> [!NOTE]
> 기록은 데이터 키로 암호화해 올리지만 그 키도 서버에 보관한다. 종단간 암호화가 아니며, 로그인 화면이 이 사실을 밝힌다.

## 알림 파이프라인

| 갈래 | 흐름 |
|---|---|
| 기록 리마인드 | 공용 하루 리마인드 알람(기본 21:00) -> 그날 기록이 없을 때만 알림 |
| 1년 전 오늘 | 오늘 화면이 보일 때 판정 -> 하루 한 번 알림함 항목만 |
| 이어 쓰기 기념 | 앱 시작 작업이 연속 일수를 지켜 10·30·100·365 에 새로 닿을 때 항목만 |
| 타임캡슐 열림 | 가장 가까운 한 건만 알람으로 예약, 부팅·시각 변경 뒤 재예약 |
| 새싹 안부 | 서버가 매일 저녁 본문 없는 신호 푸시 -> 기기 안 새싹 상태로 목마름·시듦 판정(서버 데이터를 읽지 않고 로그인과 무관) |

- 시스템 알림을 보내는 갈래도 알림함 항목을 먼저 남긴다. 알림 권한이 없으면 항목만 남는다.
- 앱은 정확 알람 권한을 빼고 낸다. 권한이 없으면 공용 알람 호환 계층이 Doze 에서도 울리는 비정확 알람으로 내려간다.

## 빌드와 보안 구성

- **규약 플러그인**: 플레이버·서명은 `convention.android.application` 이 만든다. 앱에서 다시 선언하면 Gradle 설정이 실패한다
- **NativeConfig**: 비밀 설정값은 소스에 적지 않는다. 설정 JSON 을 빌드 때 암호화된 C 소스로 만들어 NDK 로 빌드하고 런타임에 JNI 로 복호화한다
- **매니페스트 자리표시자**: 매니페스트에 들어가야 하는 값(광고 앱 ID, 카카오 로그인 리다이렉트 스킴)만 빌드 때 플레이버별로 넣는다
- **API 키**: 공공데이터 키는 앱에 두지 않는다. 서버 프록시가 App Check 로 호출자를 확인한 뒤 키를 붙인다
- **빌드 전 검증**: release 의 필수 설정 키 누락(약관·처리방침 주소 포함), 운영 광고 ID 자리의 테스트 ID, 딥링크 스킴 불일치를 막는다
- **창 보호**: 앱 잠금이 켜져 있거나 내용 가리기(기본 켜짐)를 켜면 창을 FLAG_SECURE 로 둔다
- **권한 최소화**: 정확한 위치·정확 알람은 매니페스트에서 제거하고, 위경도는 기기 안에서 예보 격자 번호로 바꾼 뒤 저장·로그하지 않는다
- **릴리스**: R8 을 켠다
- **Firebase**: 이 앱 전용 프로젝트를 쓰며 다른 앱 설정과 섞지 않는다. 서버 함수·보안 규칙·계약 기준은 별도 저장소에서 관리하고, 앱은 계약 사본으로 호출 모양을 대조한다

### 빌드 명령

```bash
./gradlew :apps:sogon:assembleDevDebug      # 디버그 (dev)
./gradlew :apps:sogon:assembleProdRelease   # 릴리스 (prod)
./gradlew :apps:sogon:installDevDebug
```

### 운영 메모

- 앱 이름은 `src/dev`·`src/prod` 의 문자열 리소스로 갈린다(dev 는 "소곤 DEV"). 기획상 Play 제목은 "소곤 - 틈틈이 쓰는 감정일기"다
- 런처 아이콘은 세이지 바탕에 영문 워드마크 SOGON 과 잎 한 장이다
- 테마는 시스템·밝게·어둡게 중 고른다. Paper 디자인 시스템 위에 공용 Stem 테마(브랜드 색은 선·작은 글자로만, 주 동작은 먹색)를 얹는다
- 위치는 대략적 위치만 쓴다

## 의존 모듈

<details>
<summary><b>앱 전용 모듈 21개</b></summary>

| 모듈 | 역할 |
|---|---|
| `:apps:sogon` | 앱 조립 (Application, MainActivity, DI, 내비게이션, 시작 흐름) |
| `core:diary` | 기록 모델·저장소 포트·오늘/달력/찾기 규칙·공용 기록 카드·route 상수 |
| `core:sprout` | 새싹 규칙 상수·그림·물 주기 연출 |
| `core:sprout-history` | 사건을 처음부터 되짚어 지난 시점 점수를 구하는 규칙 (읽기 전용) |
| `core:database` | 암호화 Room 구현과 동기화 장부 어댑터 |
| `core:cloud-account` | 로그인·동기화·기기 세션·탈퇴 조정 |
| `core:daily-push` | 매일 저녁 신호 푸시를 받아 새싹 안부를 기기 안에서 판정 |
| `core:weather` | 대략적 위치와 기상청 단기예보로 날씨 자동 기록 |
| `core:demo-seed` | 시험·스토어 촬영용 데이터 (debug 빌드 전용) |
| `feature:splash` · `onboarding` | 스플래시와 시작 화면 |
| `feature:today` · `write` · `sprout` · `calendar` · `search` · `capsule` · `review` | 기록·새싹·돌아보기 화면 |
| `feature:notifications` · `settings` · `account` | 알림함, 설정, 계정 화면 |

</details>

<details>
<summary><b>공유 모듈과 공개 SDK</b></summary>

| 분류 | 모듈 |
|---|---|
| 공개 SDK | 소셜 로그인 [sdk-kotlin-social-login](https://github.com/plumt/sdk-kotlin-social-login) (`net.plumt.sociallogin`), 앱 잠금 `net.plumt.lock` (`lock` 상태·시도 제한·생체, `lock-compose` 해제 화면·PIN 패드·패턴), 딥링크 `net.plumt.deeplink`, 사진 썸네일 압축 `net.plumt.image`, 광고 `net.plumt.ads` (공용 admob 어댑터 경유), 권한 `net.plumt.permission` |
| 셸·화면 기반 | `common:app-shell`, `navigation-base`, `designsystem`, `theme-stem`, `ui`, `theme-mode`, `fundamental:common` |
| 저장소 | `common:database` (Keystore 키로 여는 암호화 Room 팩토리) |
| 계정·동기화 | `common:cloud-sync`, `device-session`, `account-deletion-core`, `social-account` |
| 계정·동기화 Firebase 구현 | `firebase:auth`, `functions`, `firestore`, `database`, `cloud-sync-firebase`, `device-session-firebase`, `sync-heads-firebase` (사진 썸네일용 `storage` 는 `cloud-sync-firebase` 가 끌어온다) |
| 기록 규칙 | `common:growth`, `growth-splash`, `period-stats`, `mood-stats`, `calendar`, `search`, `time-capsule`, `daily-reminder`, `text-proofread` |
| 외부 데이터·기기 | `common:weather-kma`, `location-provider`, `permission`, `image-thumbnail`, `admob` |
| 알림·알람 | `fundamental:local-notification`, `alarm` (부팅 뒤 알람 재예약) |
| Firebase 공통 | `firebase:core`, `crashlytics`, `app-check`, `remote-config`, `messaging` |
| 공용 화면 | `feature:notification-inbox:*`, `app-update` (+ `splash-base`), `notice`, `permission-notice`, `remove-ads`, `legal`, `webview`, `oss-licenses`, `account-deletion`, `common:image-picker`, `image-saver`, `chart`, `settings-ui` |

</details>

외부 서비스는 Firebase(이 앱 전용 프로젝트), AdMob, Google·카카오·네이버 로그인, 기상청 단기예보(서버 프록시 경유)다.

## 주요 설계 결정

| 시기 | 결정 | 이유 |
|---|---|---|
| 2026-12 | 새싹 시듦 규칙 변경: 쉬어도 점수·단계는 줄지 않고, 쉰 날에 따라 물 1·2·3번을 줘야 되살아난다(3~6일 목마름, 7~13일 시듦, 14일 이상 많이 시듦). 성장 인정은 되살아나는 물에서 받는다 | 2026-12-06 사용자 결정. 하루 -1 씩 깎이던 점수를 걷고 시들면 성장이 멈출 뿐으로 바꿨다 |
| 2026-12 | 최근 앱 화면 내용 가리기의 기본값을 켜짐으로 | 일기 앱이라 처음부터 가리는 편이 안전하다 |
| 2026-12 | 앱 잠금을 공용 잠금 모듈 3개에서 공개 SDK `net.plumt.lock` 으로 이전 | 해제 화면·복귀 잠금을 SDK 관문 하나로 바꾸고 공용 모듈을 지웠다 |
| 2026-12 | 알림 허용을 공용 권한 안내의 확인 한 번으로 잇고 시작 화면의 별도 알림 안내 창을 없앴다 | 확인을 두 번 눌러야 시스템 창이 떠 번거로웠다. 다른 앱도 공용 안내 뒤 바로 묻는다 |
| 2026-12 | 잠금을 켜면 내용 가리기 설정과 무관하게 최근 앱 화면을 가린다 | 잠금을 켜도 최근 앱 화면에 일기가 비쳤다 |
| 2026-12 | 광고 자리를 오늘 하단 배너·종료 팝업까지 넓히고 쓰기·잠금·시작에는 두지 않는다. 광고 등급을 전체이용가로 고정 | 기획과 구현이 달랐다. 등급을 정하지 않으면 앱 등급보다 높은 광고가 나갈 수 있다 |
| 2026-12 | 쓰기 시트를 열 때 날씨를 미리 조회 | 서버 프록시 콜드 스타트 때문에 저장 시점 조회가 날씨를 놓쳤다 |
| 2026-11 | 첫 기획에 없던 로그인·동기화·기기 세션을 선택 기능으로 추가(시작 화면에 소셜 버튼 셋과 '로그인 없이 시작하기') | 사용자 결정으로 범위를 넓혔다. 로그인 없이도 기기 안 기록은 그대로 열리게 하고, 막는 것은 계정 화면 게이트뿐이다 |
| 2026-11 | 로그인 상태의 모든 기록 지우기는 서버까지 지우고, '잊어버렸어요' 는 이 기기만 비운다 | 지운 줄이 다음 로그인 때 다시 내려오거나 삭제 표지로 올라가는 일을 막는다 |
| 2026-11 | 새싹 성장 인정을 하루 1번으로, 단계 문턱을 성장 인정 일수(1년 365일이 최종)로 바꿨다 | 2026-11-29 사용자 결정. 물은 몇 번이든 주되 매일 한 번씩 1년을 쓰면 다 자라도록 맞췄다 |
| 2026-11 | 시작 흐름 세 화면만 앱이 소유하고 나머지는 자가등록 | 시작 분기와 잠금·딥링크 보류는 앱 정책이다 |

## 겪은 문제와 해결

> [!WARNING]
> 아래는 개발하며 실제로 밟은 문제들이다. 같은 구조를 건드릴 때 먼저 확인한다.

| 문제 | 원인 | 해결 |
|---|---|---|
| 스플래시 성장 연출이 돌지 않음 | 암호화 DB 첫 열기가 1초 가까이 걸려 새싹 모양이 오기 전에 오늘로 넘어갔다 | 최대 1.5초까지 모양을 기다리고, 끝내 모르면 연출 없이 간다 |
| 움직임 줄이기에서 빈 오늘 화면이 비침 | 연출을 건너뛰면 첫 데이터 전 빈 화면이 보였다 | 같은 그림을 제자리에 덮어 두다 새싹 카드가 그려지면 한 프레임에 걷는다 |
| 시작 화면 크래시 | 런처 아이콘 배경을 `<shape>` 로 바꾸자 아이콘을 다시 그리는 시작 화면이 읽지 못했다 | 배경을 색 자원으로 되돌렸다 |
| 자정 넘어 저장한 물이 어제로 감 | 물 날짜를 기록 날짜로 정했다 | 저장 버튼을 누른 순간의 현지 날짜로 정한다 |
| 계정 전환 뒤 동기화 정지·썸네일 미업로드 | 새싹 장부만 남은 기기가 소유 확인에서 멈췄고, 사진 업로드 표시가 계정별이 아니었다 | 데이터 없는 기기는 묻지 않고 정리하고, 합치기도 장부를 비운다 |
| 프로세스 종료 뒤 쓰던 글 유실 | 관문이 복원된 백스택을 버려 쓰기 시트가 사라졌다 | 관문을 지난 뒤 앱이 보관본으로 쓰기 시트를 다시 연다. 시스템이 죽였다 되살린 실행만 보던 화면을 잇고, 회전·폴드 재생성은 복원하지 않는다 |
| `FlowRow` 런타임 오류 | 설치된 foundation 버전과 맞지 않아 `NoSuchMethodError` 가 났다 | 칩 줄은 가로 스크롤 한 줄로 그린다 |
