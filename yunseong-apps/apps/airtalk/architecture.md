# 에어톡 아키텍처

[← 에어톡 README](README.md) · [기능 상세](features.md)

[모듈](#모듈-구성과-경계) · [암호화](#종단간-암호화) · [동기화](#동기화) · [세션과 기기](#세션과-기기) · [회원 탈퇴](#회원-탈퇴) · [빌드·보안](#빌드와-보안-구성) · [의존](#의존-모듈) · [풀었던 문제](#풀었던-문제)

여기서는 암호화·동기화·세션의 설계와 풀었던 문제를 다룬다.

## 모듈 구성과 경계

```mermaid
flowchart LR
    app[":apps:airtalk<br/>Application · MainActivity<br/>di/ · navigation/"]
    subgraph features["feature: 화면"]
        splash[splash]
        login[login]
        home[home]
        chat[chat]
        board[board]
        settings[settings]
    end
    domain["core:domain<br/>모델 · 계약 · 유스케이스"]
    data["core:data<br/>저장소 구현 · 동기화<br/>발신 큐 · 푸시 수신"]
    database["core:database<br/>Room + SQLCipher"]
    crypto["core:crypto<br/>E2EE 설정 · 봉투 종류"]
    remote["core:remote<br/>Firebase 원격 소스"]
    seed["core:demo-seed<br/>촬영용 상태 (debug 전용)"]
    shared["shared:*<br/>crypto-e2ee · delta-sync · outbox<br/>Firebase · 앱 셸 · 디자인 시스템"]

    app --> features
    app --> data
    app -. debugImplementation .-> seed
    features --> domain
    data --> domain & database & crypto & remote
    database & crypto & remote --> shared
```

- 의존 방향은 `feature -> core:domain`, `core:data -> domain·database·crypto·remote` 한쪽뿐이다
- `core:domain` 은 Android·Room·Firebase 를 모른다. 화면은 domain 계약만 보고 `core:data` 를 의존하지 않는다
- Firebase SDK 타입은 `core:remote` 밖으로 나가지 않는다. SDK 골격(오류 분류·호출형 함수·리스너·Storage)은 공용 firebase 모듈이 갖고, 여기엔 경로·DTO·도메인 오류 대응만 둔다
- 암호화 구현은 공용 `crypto-e2ee` 에 있고 앱은 `core:crypto` 에서 설정과 봉투 종류만 준다. 다른 모듈은 `javax.crypto`·Tink 를 직접 부르지 않는다
- 앱 모듈은 Application·MainActivity 와 `di/`·`navigation/` 패키지만 가진다. `MainActivity` 는 공용 셸 호스트를 상속하고 앱 셸 명세만 넘긴다(2026-11-20 공용 셸로 옮김)
- 화면은 feature 모듈이 목적지를 스스로 등록하고 앱 내비게이션 그래프가 그 집합을 붙인다
- 서버 코드는 별도 저장소에서 관리한다. 호출 계약은 서버 쪽이 기준이고, 앱 저장소의 사본을 원격 모듈 테스트가 읽어 대조한다

## 종단간 암호화

> [!NOTE]
> 여기서는 개념만 적는다. 키 길이·파라미터·봉투의 바이트 형식은 공개하지 않는다.

- 암호화는 기기에서 한다. 방마다 대칭 방 키를 두고 메시지 본문과 그룹 이름을 그 키로 암호화한 뒤 서버로 보낸다. 게시판은 공개 공간이라 암호화하지 않는다
- 방 키는 멤버마다 그 사람의 공개키로 감싸 배포한다(ECIES 계열 하이브리드 공개키 암호). 개인키는 기기 Keystore 로 보호한 키셋에 있고 기기를 떠나지 않는다
- 멤버가 바뀌면 방 키 세대를 올려 다시 배포한다. 탈퇴한 멤버는 새 세대 배포에서 뺀다
- 암호문에 방·메시지·보낸이·키 세대를 인증 데이터로 묶는다. 서버가 암호문을 다른 방이나 다른 보낸이로 옮겨 붙이면 복호화가 실패한다
- 로컬 DB 는 SQLCipher 로 암호화하고, 저장된 방 키도 별도 금고 키로 한 번 더 감싼다
- 봉투 형식의 바이트 호환은 독립 구현으로 만든 테스트 벡터가 고정한다

> [!WARNING]
> 보장하지 않는 것도 명시했다: 메타데이터(누가·언제·어느 방), 잠금이 풀린 기기 탈취, 서버의 공개키 바꿔치기(지문 확인 UI 는 범위 밖).

## 동기화

```mermaid
flowchart LR
    ui["화면<br/>Compose"] -->|"보내기"| outbox["발신 큐<br/>멱등 ID"]
    outbox -->|"암호문만 전송"| fn["서버<br/>호출형 함수"]
    fn -. 푸시 .-> recv["푸시 수신<br/>core:data"]
    recv --> room[("Room<br/>SQLCipher")]
    gap["공백 메우기<br/>공백 · 방 열기 때만"] --> room
    room -->|"구독"| ui
    ui -. 읽음 위치 디바운스 .-> rtdb["Realtime Database"]
```

- 화면은 Room 만 구독한다. 네트워크 결과는 Room 에 쓴 뒤 화면으로 흐른다
- 정상 수신은 푸시로 끝낸다. 서버 읽기는 공백이 생겼을 때와 방을 열었을 때만 한다
- 로컬에 있는 키·프로필·메시지는 다시 받지 않는다. 없다는 결과도 잠시 기억해 같은 조회를 반복하지 않는다(`ttl-cache`)
- 쓰기는 모은다. 읽음 위치는 디바운스해 Realtime Database 에 쓰고, 같은 값은 쓰지 않는다
- Firestore 영속 캐시는 끈다. 같은 데이터를 Room 과 SDK 캐시 두 곳에 두지 않기 위해서다
- 발신은 멱등 ID 를 단 발신 큐(`outbox`)로 보낸다. 재시도해도 메시지가 두 번 생기지 않는다
- 서버 보존 기간 밖이라 받을 수 없는 구간은 다시 조회하지 않고 로컬 자리표시로 남긴다
- 2026-11 에 앱 안에 따로 짜 두었던 부재 캐시·트랜잭션 포트·재시도 간격을 공용 `ttl-cache`·`transaction`·`backoff` 모듈로 바꿨다

## 세션과 기기

- 한 계정 한 기기다. 로그인 때 이 기기를 활성 기기로 등록하고, 다른 기기가 활성이 되면 로컬 DB 와 신원 키를 지우고 로그인으로 보낸다
- 계정 데이터 쓰기는 세션 준비가 끝난 뒤에만 지나가는 관문 하나를 거치고, 계정이 바뀌면 계정 범위 캐시를 한 곳에서 비운다
- 푸시 토큰은 활성 기기 확인을 통과한 뒤에만 등록한다. 확인이 실패하면(오프라인) 다음 포그라운드·연결 복구 때 다시 한다
- 키가 없거나 손상됐으면 확인 대화상자 없이 새 키를 만든다. 이전 대화는 "볼 수 없는 메시지"로 남는다
- 알림 딥링크는 스플래시·프로필 설정·첫 프레임에서만 기다리고, 화면이 RESUMED 인 동안에만 소비한다. 콜드 스타트에서도 같은 방 화면으로 간다

## 회원 탈퇴

2026-11 말에 탈퇴 순서를 공용 모듈로 뺐다. 지금은 같은 개발자의 다른 앱 [소곤](../sogon/README.md)도 같은 모듈을 쓴다.

```mermaid
sequenceDiagram
    participant u as 사용자
    participant c as 공용 탈퇴 조정자
    participant s as 서버
    participant d as 기기
    u->>c: 탈퇴 확인
    c->>s: 서버 데이터 삭제 요청
    alt 삭제 성공
        c->>d: 마지막 로그인 계정을 주인 미상으로 표시
        c->>d: 소셜 연결 해제 · 기기 토큰 폐기 · 로컬 데이터 삭제
    else 최근 로그인 필요
        c->>u: 소셜은 그 자리에서 재로그인 후 재시도, 이메일은 다시 로그인 안내
    else 실패
        c->>u: 실패 안내, 기기 상태는 그대로
    end
```

- 순서는 공용 `account-deletion-core` 의 조정자가 쥐고, 앱은 포트(서버 데이터 삭제·로컬 정리·소셜 연결 해제·재인증)만 구현한다. 확인·진행·재인증·실패 대화상자는 공용 `account-deletion` 이 그린다
- 서버 삭제가 성공하기 전에는 기기 상태와 소셜 연결을 건드리지 않는다. 서버 계정이 살아 있는데 기기만 로그아웃되면 다시 로그인하지 못하는 계정이 된다
- 서버 삭제가 성공하면 이 기기의 마지막 로그인 계정을 "주인 미상"으로 먼저 표시한다. 도중에 앱이 꺼져도 다음 실행이 탈퇴한 계정으로 바로 열리지 않고 먼저 지운다
- 재인증 때 다시 로그인한 계정이 원래 계정과 다르면 멈춘다
- 소셜 연결 해제·재인증 구현은 공용 `social-account` 로 옮겼고, 앱에는 위임 한 겹만 남았다
- 서버는 대화·게시글을 지우지 않고 탈퇴 표식만 남긴다. 그래서 확인 문구에 "대화와 게시글도 사라진다"를 쓰지 않는다

## 빌드와 보안 구성

- **플레이버**: `dev` · `prod`. 규약 플러그인의 allowlist 가 플레이버, 플레이버별 서명, dev 의 `.dev` applicationId 접미사를 만든다. 앱 `build.gradle.kts` 에서 플레이버·서명을 다시 선언하지 않는다
- **Firebase 환경**: dev 와 prod 가 서로 다른 Firebase 프로젝트를 쓴다. 서버에 사용자 데이터와 인증이 있는 앱이라 개발 빌드가 운영 데이터·쿼터를 쓰지 않게 갈랐다. 버전 확인 API 주소와 Google 웹 클라이언트 ID 도 플레이버별 Firebase 설정 파일에서 따라온다
- **NativeConfig**: 소셜 로그인 키·광고 단위 ID·약관 주소 같은 설정 값은 앱별 설정 파일(내용 비공개)에만 두고, 빌드 때 NDK 네이티브 라이브러리로 넣는다. `BuildConfig` 평문은 APK 에서 그대로 추출되기 때문이다
- **빌드 전 검증**: 운영 릴리스는 필수 설정 값(약관·처리방침·운영정책 주소, 소셜 로그인 키)이 비었거나 테스트 광고 ID 가 남아 있으면 빌드 전에 멈춘다. 다른 variant 에서는 경고만 낸다
- **백업**: 백업·기기 이전 규칙은 DB 와 설정 영역을 통째로 제외한다. 파일 단위로 좁히지 않는다
- **릴리스**: R8 을 켠다

### 빌드 명령

```bash
./gradlew :apps:airtalk:assembleDevDebug      # 디버그 (dev)
./gradlew :apps:airtalk:assembleProdRelease   # 릴리스 (prod)
./gradlew :apps:airtalk:installDevDebug
```

### 운영 메모

- 앱 이름은 플레이버별 문자열 리소스로 갈린다(dev 는 "에어톡 DEV")
- 스플래시는 버전 확인 관문이다. 오프라인 새 실행은 캐시가 있어도 막는다
- 약관·처리방침 링크는 가입 전에도 접근할 수 있어야 하므로 로그인 화면에서 숨기지 않는다
- 채팅 이미지 전송은 기획만 있고 구현하지 않았다

## 의존 모듈

<details>
<summary><b>앱 전용 모듈 13개</b></summary>

| 모듈 | 역할 |
|---|---|
| `:apps:airtalk` | 앱 조립 (DI 바인딩, 딥링크, 내비게이션 그래프, 푸시 토큰·동기화 수명주기) |
| `core:domain` | 모델·저장소 계약·유스케이스 (Android·Room·Firebase 를 모르는 순수 계층) |
| `core:database` | Room + SQLCipher 로컬 저장소, 동기화용 Entity·DAO |
| `core:crypto` | 앱별 E2EE 설정과 봉투 종류 |
| `core:remote` | 원격 데이터 소스 (Firebase SDK 타입은 이 모듈만 쓴다) |
| `core:data` | 저장소 구현, 채팅 동기화, 발신 큐, 푸시 수신 |
| `core:demo-seed` | 스크린샷 촬영용 상태 (debug 빌드 전용) |
| `feature:splash` · `login` | 시작 화면, 로그인·프로필 설정 |
| `feature:home` · `chat` · `board` · `settings` | 탭 화면 (친구 · 채팅 · 커뮤니티 · 설정) |

</details>

<details>
<summary><b>공유 모듈과 공개 SDK</b></summary>

| 분류 | 모듈 |
|---|---|
| 암호화·동기화 | `common:crypto-e2ee` (Tink 기반 봉투·키 금고), `delta-sync` (커서 증분 조회), `outbox` (멱등 전송 대기열), `write-coalescer` (읽음 표시 합치기), `transaction`, `backoff`, `ttl-cache` (부재 기억 캐시), `database`, `paging`, `connectivity` |
| 계정 | `common:account-deletion-core` (탈퇴 순서 조정자·포트), `social-account` (소셜 연결 해제·재인증), `feature:account-deletion` (탈퇴 대화상자) |
| 앱 셸·화면 | `common:app-shell`, `navigation-base`, `ui`, `designsystem`, `clipboard`, `permission`, `demo-seed`, `fundamental:common` |
| 광고·결제 | `common:admob`, `common:billing`, `feature:remove-ads` |
| Firebase | `firebase:core`, `auth`, `firestore`, `functions`, `messaging`, `database` (읽음 위치), `storage` (프로필 사진만), `app-check`, `crashlytics` |
| 공용 화면 | `feature:app-update` (`splash-base` 포함), `legal`, `webview`, `oss-licenses`, `notice`, `permission-notice`, `common:settings-ui`, `image-picker`, `share` |
| 공개 SDK | 소셜 로그인 [sdk-kotlin-social-login](https://github.com/plumt/sdk-kotlin-social-login) (`net.plumt.sociallogin`), 딥링크 [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) (`net.plumt.deeplink`, 허용 목록 검증·발신자 신뢰·링크 큐), 알림 권한 요청 `net.plumt.permission`, 프로필 사진 압축 `net.plumt.image` |

</details>

## 풀었던 문제

> [!WARNING]
> 아래는 고치다 실제로 밟은 문제들이다. 같은 구조를 건드릴 때 먼저 확인한다.

| 문제 | 원인 | 해결 |
|---|---|---|
| 기기 이전 뒤 로그인은 되는데 대화를 하나도 못 읽음 | 키 설정 파일만 옮겨지고 Keystore 마스터 키는 옮겨지지 않았다 | 백업·기기 이전에서 DB 와 설정 영역을 통째로 제외했다. 대가로 이전 뒤 화면 설정은 기본값이 된다 |
| 새 기기가 푸시를 못 받음 | 밀려난 이전 기기가 늦게 푸시 토큰을 등록해 새 기기 토큰을 덮었다 | 활성 기기 확인을 통과한 뒤에만 토큰을 등록한다. 토큰 갱신 요청도 같은 확인을 거친다 |
| 콜드 스타트가 잠시 멈춤 | DB 키 복호화와 동기화 그래프가 메인 스레드에서 만들어졌다 | 동기화 진입점을 지연 주입으로 받아 IO 스레드에서 만든다 |
| 알림 하나를 누르면 같은 방이 여러 번 열림 | 알림 탭으로 생긴 두 번째 Activity 뒤에 깔린 인스턴스도 딥링크 큐를 소비했다 | 화면이 RESUMED 인 동안만 큐를 소비한다 |
| 탈퇴할 때 Google 권한 철회가 실패함 | 앱을 다시 띄운 뒤에는 SDK 가 로그인한 계정을 모른다 | 서버 계정을 지우기 전에 잡아 둔 계정 정보로 직접 철회하고, 계정을 끝내 모르면 기기 세션만 지운다. 지금은 공용 `social-account` 가 맡는다 |
| 탈퇴한 사용자를 어떻게 보여줄지 | 서버가 친구·방·글을 모두 다시 쓰면 비용이 크다 | 서버는 탈퇴 표식만 남기고, 앱이 표시 시점에 "탈퇴한 사용자"로 바꾼다 |
| dev 빌드가 운영 데이터에 붙을 수 있음 | 버전 API 주소가 플레이버별 Firebase 설정 파일의 프로젝트에서 나온다. dev 파일이 운영 프로젝트를 가리키면 dev 빌드가 운영에 붙는다 | dev 전용 프로젝트를 따로 두고, 두 파일이 같은 프로젝트를 가리키면 저장소 검사가 오류를 낸다 |
