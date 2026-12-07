# 로픽 아키텍처

[← 로픽 README](README.md) · [모듈 구성](modules.md) · [릴리스 노트](release-notes.md)

[모듈 계층](#모듈-계층) · [시작 순서](#시작-순서) · [스플래시 전환](#스플래시--홈-전환) · [내비게이션](#내비게이션) · [딥링크](#딥링크) · [데이터](#데이터-흐름) · [UI 패턴](#ui-패턴) · [설정·시크릿](#설정과-시크릿) · [빌드·테스트](#빌드와-테스트) · [의존](#의존-모듈) · [설계 결정](#주요-설계-결정) · [겪은 문제](#겪은-문제와-해결) · [유의사항](#알려진-유의사항)

앱 모듈(`:apps:lottomate`)은 조립만 하고, 데이터·도메인은 `core`, 화면은 `feature` 모듈이 갖는다. 빌드 규약 검사(Guard)인 `AppModuleShapeGuard` 가 앱 모듈에 허용 밖 파일·디렉터리·컴포넌트 선언이 생기면 구성 단계에서 빌드를 멈춘다. 이 규칙은 앱 직속에 쌓였던 코드 약 1만 줄을 feature 모듈로 분해한 뒤 지키고 있다.

## 모듈 계층

```mermaid
flowchart LR
    app[":apps:lottomate<br/>Application · MainActivity<br/>DI · 내비게이션 배선"]
    subgraph features["feature: 화면 + 상태홀더"]
        splash[splash]
        tabs["home · my-numbers-overview<br/>statistics · more"]
        mynumbers["my-numbers<br/>입력 · 불러오기 시트"]
        inbox["notifications<br/>알림함"]
        messaging["messaging<br/>FCM 핸들러"]
    end
    subgraph cores["core: 데이터 · 도메인"]
        domain["winning-numbers · winning-checker<br/>countdown · my-numbers<br/>statistics · receipt-import"]
        common["common<br/>회차 모델 · 등수 판정 · 테마"]
        database["database<br/>SQLCipher Room"]
    end
    seed["core:demo-seed<br/>촬영 · E2E 데이터 (debug 전용)"]
    shared["shared:*<br/>앱 셸 · Paper 디자인 시스템<br/>광고 · Firebase · 공용 순수 로직"]
    sdk["공개 SDK<br/>net.plumt.qr · permission · ads · time"]

    app --> features
    app -. debugImplementation .-> seed
    features --> cores
    cores --> shared
    features --> sdk
    cores --> sdk
```

- feature 는 core 를 의존하고, core 는 feature 를 의존하지 않는다. 한때 화면 모듈끼리 서로 참조해 data·domain 을 core 로 옮겼고, 화면 부품 재사용 몇 건만 계층 검사 예외로 남았다.
- `core/common` 은 회차 모델, 등수 판정, 번호 계산, 번호 UI, 테마, 토픽 구독을 모은 앱 공용 모듈이다.
- 다른 앱에도 있던 순수 로직(반복 시각 계산, 수명 있는 캐시, 트랜잭션 포트, 기간 집계)은 공용 모듈로 올리고 앱 쪽 중복 구현을 지웠다. 교체할 때는 원래 구현과 같은 답을 내는지 패리티 테스트로 확인했다.
- 모듈별 책임과 경계는 [modules.md](modules.md) 에 있다.

## 시작 순서

1. `Application` 이 모듈들이 기여한 시작 작업(오류 보고 설치, Crashlytics, 광고 SDK)을 돌린다.
2. 서로 기다리지 않는 IO 코루틴 둘이 Remote Config 초기화와 알림 토픽 갱신을 한다.
3. `MainActivity` 가 공용 셸 호스트에 앱 명세를 넘기면 셸이 테마·딥링크 배선·바텀바·정책 변경 팝업을 세운다.
4. 내비게이션은 스플래시에서 출발한다. 스플래시가 버전 관문을 통과하면 당첨번호를 동기화하고 홈으로 간다.
5. 스플래시 → 홈은 "글자가 공으로" 전환이다([아래](#스플래시--홈-전환)).

초기화 코루틴 스코프는 `SupervisorJob` 기반이고 예외 처리기를 문맥에 가진다. 빠져나온 예외는 Crashlytics 로 보고되고 프로세스는 살아 있다. 과거에 이 처리기가 없어 초기화 예외가 콜드 스타트를 끝내는 문제가 있었다.

## 스플래시 → 홈 전환

스플래시의 LOPICK 글자 여섯 개가 홈 티켓의 당첨번호 공 자리로 날아가 공이 되고, 티켓 면이 펼쳐지며 홈이 드러난다(총 700ms).

> [!NOTE]
> 2026-11 에 넣었고 아직 출시 전이다(다음 버전).

```mermaid
sequenceDiagram
    participant s as 스플래시
    participant l as 셸 전환 층
    participant h as 홈
    s->>l: LOPICK 글자 6개 위치 보고
    l->>l: 전환 층을 먼저 켬
    l->>h: 한 프레임 뒤 내비게이션
    h->>l: 첫 적재 완료, 공 6개와 티켓 위치 보고
    alt 요청 후 500ms 안에 조건 충족
        l->>h: 글자가 공 자리로 이동하며 공이 됨 (700ms)
    else 시간 초과
        l->>h: 번호 없는 자리표시 공으로 내려앉음, 번호가 오면 제자리에서 채움
    end
```

- 홈이 아래에 다 그려지고 공 위치가 측정된 뒤에 시작한다. 번호가 늦으면 상한(500ms) 뒤 번호 없는 자리표시 공으로 내려앉았다가 번호가 오면 제자리에서 채운다
- 홈 공 지름은 화면 폭·글자 배율로 바뀌므로 상수 대신 공 6개의 실측 위치를 읽는다
- 깜빡임을 막으려고 위층은 아래층이 다 드러난 뒤에만 사라지고, 층의 공은 홈과 같은 공 컴포넌트로 그린다
- 글자 이미지는 스플래시 시작 때 백그라운드에서 한 번 디코딩해 두고 스플래시와 전환 층이 같은 비트맵을 쓴다
- 줄임 동작 설정이면 층을 그리지 않고, 딥링크·알림으로 홈이 아닌 곳에 가거나 최초 실행처럼 홈이 권한 안내에 가려질 예정이면 전환을 켜지 않는다
- 에뮬레이터 콜드 스타트 27회에서 모두 정상 이동했다

## 내비게이션

- 탭 4개(홈·내 번호·통계·더보기)와 바텀바를 숨기는 보조 목적지(알림함·공지사항·약관 웹뷰)로 나뉜다. 스플래시는 홈으로 갈 때 백스택에서 빠진다.
- 바텀바는 공용 `AppBottomNavigationBar` 에 탭 목록만 넘기는 래퍼다. 표시 여부는 각 목적지가 직접 켜고 끈다.
- 탭 이동·푸시·뒤로 전환과 바텀바 슬라이드는 같은 개발자의 다른 앱들과 공통인 규칙을 따른다.
- 배너 광고가 바텀바 슬롯 안에 있어 바텀바가 숨는 화면에서는 광고도 함께 숨는다. 종료 확인 팝업은 뒤로 가기가 앱을 떠날 때만 뜬다.

## 딥링크

host 와 route 를 잇는 맵 하나에서 허용 목록과 라우터 매핑이 함께 파생된다. 두 곳에 따로 적으면 한쪽만 고쳤을 때 링크가 조용히 거부되거나 이동하지 않기 때문이다. 파싱·허용 목록·발신자 신뢰 판정은 공개 딥링크 SDK [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) 가 하고, 라우터는 매핑만 한다.

외부 앱이 열면 안 되는 목적지(알림함)는 자기 발신만 허용한다. 알림함 항목을 누르면 앱이 SDK 의 자기 발신 경로로 디스패치해 그 경로를 통과한다. 이전에는 모든 항목이 공개 등급으로 만들어져 외부 앱이 알림함을 열 수 있었고 이를 고쳤다. 스플래시 관문을 지나기 전에 들어온 링크는 보류했다가 관문 통과 뒤 전달한다.

## 데이터 흐름

```mermaid
flowchart LR
    fs["Firestore<br/>최신 · 회차 · 전 회차"] --> wn["core:winning-numbers"]
    wn --> db["core:database<br/>SQLCipher Room"]
    fmy["feature:my-numbers*"] --> cmy["core:my-numbers"]
    cmy --> db
    fst["feature:statistics"] --> cst["core:statistics"]
    cst --> db
    fcm["FCM 데이터 메시지"] --> msg["feature:messaging"]
    msg --> wc["core:winning-checker"]
    wc --> noti["로컬 알림"]
```

- **당첨번호**: 앱은 Firestore 만 읽는다. 외부 로또 사이트 수집은 별도 저장소의 서버가 맡는다. 최신 회차는 공용 TTL 캐시를 거친다. 서버 응답에서 비어 있는 금액·당첨자 수는 같은 회차의 기존 행 값으로 채워, 부분 응답이 기존 데이터를 지우지 않게 한다.
- **로컬 DB**: SQLCipher 로 암호화한 Room DB 다. 키는 Android Keystore 로 보호한 passphrase 를 공용 모듈에서 만든다. 파괴적 마이그레이션을 켜지 않고 명시적 `Migration` 으로만 올린다. 사용자가 저장한 번호를 스키마 변경으로 조용히 지우지 않기 위해서다.
- **당첨 확인**: 단말이 주기적으로 깨어나 확인하지 않는다. 발표 시각을 아는 쪽이 서버라서 서버가 FCM 데이터 메시지를 보내면 `feature/messaging` 의 핸들러가 `core/winning-checker` 를 부른다. 푸시에 담긴 당첨번호로 대조해 DB 동기화를 기다리지 않는다.
- **카운트다운**: `core/countdown` 은 시각을 인자로만 받는 순수 판정이고, 반복 시각 계산은 공용 `recurrence` 모듈에 맡긴다. 갱신 상태홀더는 `feature/home` 에 둔다. 서버 시각 보정은 공개 시각 SDK `net.plumt.time` 을 앱의 어댑터가 `TimeProvider` 보정 계약으로 감싸 준다. 조회는 네트워크를 기다리지 않고 보관한 값만 읽으며, 값이 없거나 오래되면 기기 시각으로 떨어지고 백그라운드 동기화를 하나만 예약한다.
- **번호 불러오기**: `core/receipt-import` 가 QR 우선, 아니면 글자 인식으로 넘어가는 판별과 파싱·회차 검증을 갖고 화면은 `feature/my-numbers` 에 있다. QR·ML Kit 타입은 data 계층 밖으로 내보내지 않고 domain 은 포트만 안다. 인식 결과는 사용자가 확인한 줄만 저장한다.
- **시각 처리**: 엔티티와 도메인 모델의 생성·수정 시각에 기본값을 두지 않고 호출부가 `TimeProvider` 로 채운다.

## UI 패턴

- 상태는 `state` 로 읽고 사용자 액션은 `onIntent(Intent)` 로만 보내는 MVI 스타일이다. 토스트·URL 열기 같은 1회성 이벤트는 별도 채널로 보낸다.
- 화면은 공용 Paper 컴포넌트(티켓 스텁 디자인)로 분해돼 있다. 각 탭 화면 파일이 1천 줄을 넘던 것을 수백 줄 단위로 줄였다.
- 테마는 공용 Paper 디자인 시스템 위의 라이트 고정 브랜드 테마다.
- 스플래시·설정 화면 뼈대는 공용 `SplashScaffold`, `SettingsScaffold` 에 위임해 앱마다 문구와 모양이 갈라지지 않게 한다.
- 통계 ViewModel 은 UseCase 호출마다 예외를 따로 받아 한 섹션의 실패가 다른 섹션을 비우지 않는다.

## 설정과 시크릿

- API 키와 URL 같은 설정 값은 앱별 설정 파일(내용 비공개)에서 빌드 때 읽고 소스 리터럴로 두지 않는다. 환경(dev·prod)에 따라 일부 값을 바꾼다.
- 빌드 시 설정 생성 단계가 암호화한 C 소스를 만들고 NDK 로 빌드해 JNI 로 복호화한다. 소스 리터럴과 달리 dex 에 평문이 남지 않는다. 키마다 접근자가 생성되므로 키를 지우면 그것을 부르는 코드가 컴파일되지 않는다.
- 광고 단위 id 는 공용 모듈이 운영 값으로 담고 개발 빌드의 시험 광고 전환은 광고 모듈이 한다. 운영 광고 키가 비었거나 테스트 id 면 운영 릴리스 빌드가 검증에서 멈춘다.
- 환경 판정의 근원은 플레이버다. 빌드 타입이나 applicationId 로 추론하지 않는다.
- Firebase 설정 파일과 서명 키는 공개하지 않는다.

## 빌드와 테스트

플레이버(`dev`, `prod`)·서명·빌드 타입은 Convention Plugin(`convention.android.application`)이 만들고 앱 모듈은 값만 더한다. 릴리스 빌드 전에는 `preBuildVerify` 가 필수 설정 값 누락, 운영 광고 키에 테스트 id 가 섞였는지, 딥링크 스킴과 매니페스트의 일치를 검사한다.

### 빌드 명령

```bash
./gradlew :apps:lottomate:assembleDevDebug     # dev 디버그
./gradlew :apps:lottomate:assembleProdRelease  # 운영 릴리스
./gradlew :apps:lottomate:testDebugUnitTest    # 유닛·스크린샷 테스트
```

### 테스트

- 화면 스크린샷 테스트(Roborazzi)는 기준 이미지를 저장소에 커밋하고 차이를 실패로 잡는다.
- testTag 기반 E2E 스모크 시나리오, 로또 번호·카운트다운 속성 테스트가 있다.
- Kover 커버리지 래칫 게이트: 앱 합산 커버리지가 기준선보다 0.5%p 넘게 떨어지면 실패한다.
- 스토어 스크린샷과 E2E 는 debug 빌드에만 들어가는 `core:demo-seed` 로 "몇 주 쓴 사용자" 데이터와 알림함 항목을 심어 찍는다.

## 의존 모듈

자세한 책임과 경계는 [modules.md](modules.md) 에 있다.

<details>
<summary><b>앱 전용 모듈 18개</b></summary>

| 모듈 | 역할 |
|---|---|
| `:apps:lottomate` | 앱 조립 (Application, MainActivity, DI, 내비게이션) |
| `core:common` · `database` | 앱 공용 모델·등수 판정·테마, SQLCipher Room DB |
| `core:winning-numbers` · `winning-checker` · `countdown` | 당첨번호 동기화, 당첨 대조와 알림, 추첨 카운트다운 |
| `core:my-numbers` · `statistics` · `receipt-import` | 내 번호, 통계 집계, 번호 불러오기 |
| `core:demo-seed` | 스토어 스크린샷·E2E 용 데이터 (debug 빌드 전용) |
| `feature:splash` · `home` · `my-numbers-overview` · `statistics` · `more` | 스플래시와 탭 화면 |
| `feature:my-numbers` | 번호 입력·불러오기 시트 |
| `feature:notifications` · `messaging` | 알림함, FCM 메시지 핸들러 |

</details>

<details>
<summary><b>공유 모듈과 공개 SDK</b></summary>

| 분류 | 모듈 |
|---|---|
| 공용 화면 | `feature:notification-inbox`(api/impl/ui), `notification-settings`, `app-update`, `notice`, `permission-notice`, `remove-ads`, `oss-licenses`, `webview`, `common:chart`, `settings-ui`, `image-picker` |
| 앱 셸·기반 | `common:app-shell`, `common:ui-base`, `common:designsystem`, `common:database`, `common:permission`, `fundamental:common` |
| 광고·결제 | `common:admob`, `common:billing` |
| Firebase | `firebase:firestore`, `crashlytics`, `remote-config`, `messaging`, `app-check` |
| 공용 순수 로직 | `recurrence`(카운트다운), `ttl-cache`(최신 회차 캐시), `transaction`(여러 건 저장), `period-stats`(구매 연속·월별 집계) |
| 공개 SDK | `net.plumt.qr`(카메라·사진 QR 인식), `net.plumt.permission`(카메라·알림 권한 요청), `net.plumt.ads`(공용 `admob` 모듈이 감싸는 광고 SDK), `net.plumt.time`(서버 시각 보정, 앱 어댑터가 `TimeProvider` 보정 계약으로 감쌈. 2026-12 공용 `time-sync` 모듈 대체), `net.plumt.deeplink`(딥링크 검증, `navigation-base` 가 노출) |
| 외부 서비스 | Firebase(Crashlytics, Cloud Messaging, Remote Config, Firestore, App Check), AdMob(배너·네이티브 광고), ML Kit(구매내역 한국어 글자 인식). 당첨번호 수집과 푸시 발송은 별도 저장소의 서버가 맡는다 |

</details>

## 주요 설계 결정

| 날짜 | 결정 | 이유 |
|---|---|---|
| 2026-12 | 서버 시각 보정을 공용 `time-sync` 모듈에서 공개 SDK `net.plumt.time` 으로 교체 | 앱마다 같은 시각 동기화 사본을 들고 있었다. 계약은 그대로 두고 어댑터만 앱에 남겼다 |
| 2026-12 | 정수 서식 문자열을 숫자 로캘과 무관하게 ASCII 로 표시 | 비라틴 숫자를 쓰는 로캘에서 회차·금액에 다른 숫자 체계가 섞였다. 재발 방지 검사 스크립트를 더했다 |
| 2026-11 | 루나·큐링과 같은 공통 화면 전환·바텀바 슬라이드 적용 | 같은 개발자의 다른 앱들이 같은 움직임 규칙을 쓴다 |
| 2026-11 | 스플래시 → 홈 "글자가 공으로" 전환 | 스플래시와 홈의 당첨번호 공을 한 동작으로 잇는다 |
| 2026-11 | 결제 판매 스위치 도입(기본 꺼짐) | 판매하지 않는 빌드에 결제 구현과 권한이 남지 않게 함 |
| 2026-11 | 반복 시각·캐시·트랜잭션·기간 집계를 공용 모듈로 교체 | 여러 앱의 같은 로직 중복 제거 |
| 2026-11 | QR·권한 처리를 공개 SDK 로 교체 | 공용 모듈 묶음을 저장소 밖 라이브러리로 분리 |
| 2026-10 | 데이터·도메인을 `core` 로 이동 | 화면 모듈 간 순환 참조 제거 |
| 2026-10 | 브랜드 테마를 한 곳에서 정의 | Material 주색과 종이 포인트 색이 갈려 있었음 |
| 2026-09 | 알림함 딥링크를 자기 발신 전용으로 | 외부 앱의 알림함 열기 차단 |
| 2026-08 | 앱 직속 코드를 feature 모듈로 분해 | 저장소에서 가장 큰 앱 직속 코드 해소 |
| 2026-08 | 딥링크 허용 목록과 라우터를 한 맵에서 파생 | 두 곳 불일치로 링크가 조용히 죽는 문제 |
| 2026-08 | SDK 난독화 규칙을 소유 모듈의 `consumer-rules.pro` 로 이관 | 앱에 규칙을 쌓으면 새 앱에서 빠지고 기준이 둘이 됨 |
| 2026-08 | `prodDebug` 에도 배포 서명 적용 | 내부 테스터 배포에서 인증서가 다르면 설치가 갈림 |
| 2026-06 | 전 화면 티켓 스텁 디자인으로 통일 | 홈에서 시작한 컨셉을 앱 전체로 확장 |

## 겪은 문제와 해결

| 문제 | 원인 | 해결 |
|---|---|---|
| 초기화 예외가 콜드 스타트를 끝냈다 | 초기화 코루틴 스코프에 예외 처리기가 없었다 | 스코프 문맥에 예외 처리기를 얹어 Crashlytics 로 보고하고 프로세스는 살린다 |
| 외부 앱이 알림함을 열 수 있었다 | 딥링크 항목이 모두 공개 등급으로 만들어졌다 | 알림함을 자기 발신 전용으로 잠그고, 앱이 자기 패키지를 발신자로 디스패치한다 |
| 부분 응답이 회차의 금액·당첨자 수를 지웠다 | 서버 응답의 빈 값을 그대로 덮어썼다 | 같은 회차의 기존 행 값으로 채워 병합한다 |
| 비라틴 숫자 로캘에서 숫자가 섞여 보였다 | 정수 서식과 로캘 없는 `format` 이 기기 숫자 체계를 따랐다 | 서식 인자를 문자열로 넘기고 로캘을 명시했다. 검사 스크립트와 단위 테스트로 막는다 |
| 알림함 E2E 시드가 실제 알림을 지울 수 있었다(debug 전용) | 양수 id 시드가 자동 증가 값을 밀어 올려 실제 알림과 id 범위가 겹쳤다 | 시드 id 를 음수 범위로 옮기고 실제 알림 보존 테스트를 더했다 |

## 알려진 유의사항

> [!WARNING]
> 아래는 운영하며 확인한 제약이다. 같은 구조를 건드릴 때 먼저 확인한다.

- 앱 백업이 꺼져 있어 재설치 시 내 번호가 복원되지 않는다.
- 릴리스에서 `android.util.Log` 호출을 모두 제거하므로 릴리스 원인은 Crashlytics 로 본다.
- 시스템 스플래시 테마는 API 31 부터 적용되어 minSdk 29~30 기기는 같은 색의 창 배경을 본다.
