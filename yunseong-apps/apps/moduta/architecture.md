# 모두타 아키텍처

[← 모두타 README](README.md) · [기능 상세](features.md)

[모듈](#모듈-구성과-경계) · [내비게이션](#내비게이션) · [딥링크](#딥링크) · [버스 데이터](#서울-버스-데이터-레이어-coreseoul-bus) · [지하철·막차](#지하철과-막차-coreseoul-subway-corelast-call) · [위젯](#홈-위젯-corewidget) · [저장소](#로컬-저장소-coredatabase) · [키·빌드](#키-공급과-빌드) · [의존](#의존-모듈) · [설계 결정](#주요-설계-결정) · [함정](#알려진-함정)

## 모듈 구성과 경계

```mermaid
flowchart LR
    app[":apps:moduta<br/>진입점 · 내비게이션<br/>딥링크 · 키 공급"]
    subgraph tabs["feature: 탭"]
        bussearch[bus-search]
        subway["subway<br/>홈 · 노선도 · 도착 시트"]
        nearby["nearby-station<br/>위치 권한"]
        air[air-quality]
        settings["settings<br/>더보기 · 막차 알림 관리"]
    end
    busmap["feature:bus-map<br/>지도 · 정류장 상세"]
    splash["feature:splash<br/>버전 확인 게이트"]
    subgraph data["core: 데이터 (화면 없음)"]
        seoulbus["seoul-bus<br/>버스 API → 도메인"]
        seoulsubway["seoul-subway<br/>실시간 · 막차 · 번들 노선도"]
        lastcall["last-call<br/>막차 알림 예약"]
        database["database<br/>SQLCipher Room"]
    end
    widget["core:widget<br/>Glance 위젯 + 갱신 워커"]
    seed["core:demo-seed<br/>촬영용 데이터 (debug 전용)"]

    app --> tabs & busmap & splash & widget
    app -. debugImplementation .-> seed
    tabs & busmap --> data
    widget --> data
```

- 앱 모듈은 조립만 맡는다. 진입점, 내비게이션, 딥링크, 키 공급이 전부다. 버스·지하철 도메인은 앱 레벨에 없고 각 `core` 모듈이 쥔다.
- `MainActivity` 는 공용 셸 호스트(`ShellHostActivity`)를 상속하고 앱 셸 명세만 넘긴다. 테마·딥링크 배선·`Scaffold`·정책 변경 팝업·첫 실행 접근권한 안내는 셸이 세운다(2026-11-20 공용 셸로 이전).
- 같은 앱의 feature 끼리는 서로 의존하지 않고, 화면 사이 이동은 앱의 NavGraph 가 맡는다. 화면이 없는 데이터 모듈은 `core` 에 둔다.
- `core:seoul-bus` 는 화면이 없고 Compose 에 의존하지 않는다.
- `core:demo-seed` 는 `debugImplementation` 으로만 붙어 운영 빌드에 실리지 않는다. 스토어 스크린샷 촬영용 데이터다.

## 내비게이션

| 목적지 | 바텀바 |
|---|---|
| 탭 다섯 (버스 검색이 시작) | 표시 |
| 버스 지도, 정류장 상세, 지하철 노선도, 막차 알림 관리 | 숨김 |

- 노선명·정류장명은 한글·공백·괄호가 들어가므로 한 번만 퍼센트 인코딩해 넘기고, 꺼내는 쪽은 다시 복호하지 않는다. 예전 인코딩 + 재복호 조합은 `%` 가 든 이름에서 크래시하고 `+` 를 공백으로 바꿨다
- 탭 이동은 공용 바텀바가 탭별 백스택을 저장·복원한다
- 바텀바 표시는 각 목적지 진입 때 바꾸고, 지도·노선도 같은 서브 목적지는 하단 패딩도 0 으로 둔다

## 딥링크

host 에서 route 로 가는 맵 하나가 기준이다. 화이트리스트와 라우터 매핑이 이 맵에서 파생되고, 두 host 집합이 같은지 단위 테스트가 확인한다. 예전에는 둘을 따로 적어 한쪽만 고치면 링크가 조용히 거부됐다.

- 경로 없는 host 형태만 받고 쿼리는 버린다. 서브 목적지로 가는 링크는 없다
- 콜드 스타트 링크는 내비게이션보다 먼저 도착하므로 큐에 넣어 두고, 배선 이펙트가 라우터를 붙인 뒤 소비한다
- 파싱·화이트리스트·발신자 신뢰 판정은 공개 딥링크 SDK [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) 가 한다
- 홈 위젯도 이 맵에 있는 host 만 쓴다. 위젯 모듈은 딥링크 SDK 에 의존하지 않고, 앱이 바인딩한 스킴 값만 받는다

## 서울 버스 데이터 레이어 (core:seoul-bus)

```mermaid
flowchart LR
    api["API 서비스"] --> remote["원격 데이터 소스"]
    remote --> repo["저장소<br/>결과 코드 판정 · 매핑"]
    repo --> usecase[UseCase]
    usecase --> vm["화면 ViewModel"]
    api -. App Check 토큰 .-> proxy["서버 프록시<br/>키를 붙여 호출"]
```

API 서비스 → 원격 데이터 소스 → 저장소 → UseCase 로 얇게 겹친다. 호출은 서버 프록시를 거친다.

- **응답 판정**: 이 API 는 키 만료·한도 초과도 HTTP 200 으로 보내고 본문 헤더의 결과 코드로만 알린다. 그래서 2xx 도 본문 전에 결과 코드를 보고, 정상과 결과 없음이 아니면 전용 예외를 던진다
- **캐시**: 공용 OkHttp 캐시를 쓰되, 실시간 버스 위치와 정류소 도착 안내는 매번 네트워크를 탄다. 초 단위로 바뀌는 값이라 캐시가 곧 오답이기 때문이다
- **좌표**: 응답마다 경도·위도 필드 이름이 다르다. 숫자로 못 읽은 좌표는 모델에서 걸러낸다
- **실행**: 저장소는 콜드 `Flow` 를 돌려주고 IO 디스패처로 요청과 매핑을 옮긴다. 실패 처리는 화면 쪽 상태 변환이 맡는다

## 지하철과 막차 (core:seoul-subway, core:last-call)

- 실시간 위치를 번들 노선도의 역 사이에 배치한다. 방향은 응답의 상하행 값을 먼저 보고 종착역은 보조로 쓴다. 실제 응답 표본으로 배치 규칙을 시험한다
- 역 이름은 정규화한 뒤 비교한다. 여러 요청 중 일부가 실패해도 견디고 전부 실패할 때만 오류로 본다
- 막차는 자정이 아니라 새벽에 하루가 바뀌는 운행일 기준이다. 운행일 계산과 시각 표기를 공용 `service-day` 모듈로, 요일 반복 규칙에서 다음 발화일을 고르는 계산을 공용 `recurrence` 모듈로 옮겼다. 기존 구현과 같은 결과를 내는지 패리티 테스트로 확인했다
- 막차 알림은 정확 알람 권한이 없으면 비정확 알람으로 내려간다. 리시버·권한 선언은 모듈 매니페스트에 있어 의존만으로 병합되고, 부팅 뒤 재예약은 공용 알람 모듈이 맡는다

막차 알림이 울릴 때의 흐름은 다음과 같다.

```mermaid
flowchart LR
    fire["알람 발화"] --> query["막차 다시 조회"]
    query -->|"성공"| notify["로컬 알림"]
    query -->|"실패"| cache["캐시 값으로 알림<br/>빈 결과로 캐시를 덮지 않음"]
    notify --> nextrun["다음 회차 예약"]
    cache --> nextrun
```

- 다음 회차 예약은 조회 성공·실패와 무관하게 건다

## 홈 위젯 (core:widget)

- 그리기 단계에서 네트워크를 부르지 않는다. 조회는 워커·새로고침 수신기·구성 화면만 한다
- 위젯·리시버는 상태를 갖지 않고 의존성은 Hilt EntryPoint 로 꺼낸다
- 주기 갱신 조건은 정책 객체 한 곳에서 정하고 테스트로 묶는다. 위젯 시각은 "HH:mm 기준" 같은 절대 시각만 쓴다

## 로컬 저장소 (core:database)

SQLCipher 로 암호화한 Room DB 다. 버스 캐시, 즐겨찾기, 막차 알림 규칙을 담는다. 생성은 공용 DB 팩토리로만 하며, Room 빌더를 직접 부르면 암호화가 빠져 평문 파일이 남는다. 파괴적 마이그레이션은 쓰지 않고 스키마를 바꾸면 버전과 `Migration` 을 함께 올린다. 즐겨찾기는 공용 `favorites` 포트의 구현이다.

## 키 공급과 빌드

- **비밀 설정값**: 저장소에 두지 않는다. 설정 JSON 을 빌드 플러그인이 암호화한 NDK 산출물 `NativeConfig` 로 굽고, 런타임에 JNI 로 복호화한다. 앱 모듈이 Qualifier 로 각 모듈에 내려주며 feature 모듈에는 `NativeConfig` 심볼이 없다. `BuildConfig` 는 APK 에 평문으로 남아 키에 쓰지 않는다
- **공공 API 키**: 버스·지하철·대기질 키는 앱에 두지 않는다. 서버 프록시가 App Check 로 호출자를 확인한 뒤 키를 붙인다. 프록시는 별도 저장소에서 관리한다
- **카카오맵 키**: dev·prod 앱을 따로 등록했다. 이 키만 두 길로 나간다. SDK 초기화는 `NativeConfig` 값으로, 매니페스트 meta-data 는 플레이버별 placeholder 로 넣는다(SDK 가 매니페스트를 직접 읽어 NDK 만으로는 숨길 수 없다)
- **빌드 전 검증(`preBuildVerify`)**: 필수 키, 운영 광고 ID, 딥링크 스킴 일치를 빌드 전에 검사한다. release 빌드는 필수 키가 비면 실패하고, debug 는 경고만 낸다
- **플레이버·서명**: `dev` · `prod` 플레이버와 서명은 규약 플러그인이 만들므로 앱 모듈에서 다시 선언하지 않는다. 서명 키는 dev 와 prod 플레이버가 다르며 환경변수나 로컬 설정으로 받는다. release 는 R8 축소를 켠다
- **테마**: 공용 `AppThemeHost` 에 앱 테마를 넘겨 조립한다. 밝은 Paper 테마에 브랜드 파랑 하나가 포인트다

### 빌드 명령

```bash
./gradlew :apps:moduta:assembleDevDebug      # 디버그 (dev)
./gradlew :apps:moduta:assembleProdRelease   # 릴리스 (prod)
./gradlew :apps:moduta:installDevDebug
./gradlew :apps:moduta:testDebugUnitTest     # 유닛 테스트
```

### 운영 메모

- 앱 이름은 플레이버로 갈린다(dev 는 "모두타 DEV")
- 자동 백업은 꺼져 있다. 암호화 DB 는 복원해도 열리지 않는다
- Android 12 이상 시스템 스플래시는 아이콘 없이 바탕색만 보이고, 창 바탕도 앱 바탕과 같은 색으로 맞췄다. 앱 스플래시가 같은 바탕 위에 그림을 그린다(2026-12)
- 날씨 기능은 데이터 출처가 달라 범위에서 제외했다

## 의존 모듈

<details>
<summary><b>앱 전용 모듈 14개</b></summary>

| 모듈 | 역할 |
|---|---|
| `:apps:moduta` | 앱 조립 (진입점, 내비게이션, 딥링크, 키 공급) |
| `core:database` | SQLCipher 로 암호화한 Room DB (버스 캐시, 즐겨찾기, 막차 알림 규칙) |
| `core:seoul-bus` | 서울 버스 API 도메인과 데이터 레이어 |
| `core:seoul-subway` | 지하철 실시간 위치·도착·막차 데이터, 번들 노선도 |
| `core:last-call` | 막차 알림 규칙 저장·발화 시각 계산·예약·발화 처리 |
| `core:widget` | 즐겨찾기 도착정보 홈 위젯과 갱신 워커 |
| `core:demo-seed` | 스토어 스크린샷 촬영용 데이터 (debug 빌드 전용) |
| `feature:bus-search` · `subway` · `nearby-station` · `air-quality` · `settings` | 탭 다섯 |
| `feature:bus-map` | 지도 화면과 정류장 상세 |
| `feature:splash` | 버전 확인 게이트 |

</details>

<details>
<summary><b>공유 모듈과 외부 서비스</b></summary>

| 분류 | 모듈·서비스 |
|---|---|
| 앱 셸·화면 | `app-shell` (딥링크 검증은 공개 SDK `net.plumt.deeplink`), `designsystem`, `widget-base` |
| 데이터·기반 | `network`, `database`(SQLCipher 팩토리), `favorites`, `location-provider`, `air-quality`, `fundamental:{common,alarm,local-notification}` |
| 공용 순수 로직 | `service-day`(자정이 아닌 시각에 바뀌는 운행일), `recurrence`(요일 반복 규칙) |
| 권한 | 공개 SDK `net.plumt.permission` + 연결 모듈 `shared:core:common:permission` |
| 수익·운영 | `admob`, `billing`, `remove-ads`, `notice`, `legal`, `webview`, `permission-notice`, `app-update` (`splash-base` 포함), `common:settings-ui`, `oss-licenses` |
| Firebase | `crashlytics`, `app-check` |
| 외부 서비스 | Kakao Map SDK, 서울 열린데이터광장 버스·지하철 API, 에어코리아 대기질 API, Firebase(Crashlytics, App Check), AdMob, Google Play 결제(광고 제거) |

</details>

## 주요 설계 결정

| 시기 | 결정 | 이유 |
|---|---|---|
| 2026-12 | 막차 시트가 닫혀도 남는 ViewModel 상태를 저장·삭제 결과로 맞춤 | 시트를 닫았다 다시 열면 상태를 다시 읽지 않아, 삭제 → 저장 → 삭제에서 옛 id 로 삭제 요청이 나갔다. 저장하면 새 id 를, 삭제하면 기본값(10분·매일)을 상태에 되돌린다 |
| 2026-12 | 시스템 스플래시를 바탕색만 보이게 하고 창 바탕을 앱 바탕과 맞춤 | Android 12 이상 시스템 스플래시 뒤에 앱 스플래시가 같은 바탕 위에서 이어지게 한다 |
| 2026-11 | `MainActivity` 를 공용 셸 호스트 상속으로 전환 | 테마·정책 팝업·딥링크·`Scaffold` 조립이 앱마다 복제돼 있었다. 네 앱을 같이 옮겼다 |
| 2026-11 | 운행일·발화 계산을 공용 `service-day`·`recurrence` 로 교체 | 같은 계산이 지하철·버스·막차 모듈에 따로 있었다 |
| 2026-11 | 권한 처리를 공개 권한 SDK 로 전환 | 공용 권한 모듈 묶음을 SDK 하나로 대체했다 |
| 2026-10 | 버스·지하철·대기질 키를 서버 프록시로 이동, App Check 적용 | APK 에서 키를 뽑아 쓸 수 있었다 |
| 2026-10 | 공용 시작 Application 을 상속 | 이 앱만 빠져 공용 시작 작업이 돌지 않았다 |
| 2026-10 | `feature:seoul-bus` 를 `core:seoul-bus` 로 이동 | 화면 없는 데이터 모듈이 feature 에 있어 화면 모듈 셋이 feature 를 참조했다 |
| 2026-10 | 죽은 `core:common` 제거, 브랜드 테마를 앱 모듈 한 곳에 | 색 상수 하나만 남았고 쓰는 곳도 앱뿐이었다 |
| 2026-09 | 경로 인자를 한 번만 인코딩 | 재복호가 `%` 포함 이름에서 크래시했다 |
| 2026-08 | dev·prod 플레이버 도입 | 앱마다 서명·패키지 분기 방식이 갈려 있었다. 카카오 콘솔에 dev 앱을 따로 등록한 뒤 합류 |
| 2026-08 | 딥링크 host 맵 단일화 | 화이트리스트와 라우터를 따로 적어 한쪽만 고치면 링크가 조용히 실패 |
| 2026-06 | 날씨 기능 제외 | 데이터 출처가 달라 이 앱 범위를 넘는다 |

## 알려진 함정

> [!WARNING]
> 아래는 고치다 실제로 밟은 문제들이다. 같은 구조를 건드릴 때 먼저 확인한다.

- 카카오맵 SDK 는 Application 에서 초기화하고, SDK 가 매니페스트도 직접 읽어 같은 키를 매니페스트 placeholder 로도 넣는다. 두 경로가 같은 플레이버 값을 보게 유지한다
- Room 빌더를 직접 부르면 암호화가 빠져 평문 DB 파일이 남는다. 생성은 공용 DB 팩토리로만 한다
- 카카오맵 라벨 아이콘은 벡터를 Bitmap 으로 래스터화해 등록한다. 벡터를 그대로 넘기면 마커가 안 보인다
- 지도 갱신 루프를 ViewModel 안의 무한 루프로 돌리면 테스트가 멈춘다. 화면의 `repeatOnLifecycle(STARTED)` 안에서 돌린다
