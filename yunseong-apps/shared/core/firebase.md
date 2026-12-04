# shared/core/firebase

13개 모듈. Gradle 경로는 `:shared:core:firebase:<이름>`. Firebase SDK 를 Hilt 와 코루틴 환경에 맞게 얇게 감싼 래퍼 10개와, common 그룹 포트(cloud-sync, device-session)를 Firebase 로 구현한 모듈 3개로 나뉩니다.

| 모듈 | 목적 | 핵심 기술 | project 의존 |
|---|---|---|---|
| core | Firebase BOM, 코루틴 await, SDK 예외 분류·`Result` 경계·시간 제한, `@FirebaseGson`, INTERNET 권한의 뿌리 | Firebase BOM, Hilt | 없음 |
| auth | FirebaseAuth 콜백 API 를 suspend 로 변환, Auth 예외 분류 | firebase-auth, 코루틴 | core |
| app-check | App Check 공급자 설치와 서버 요청 토큰 헤더 | App Check, OkHttp | core, fundamental/common |
| crashlytics | `CrashReporter` 포트 구현 | Crashlytics | core, fundamental/common |
| database | Realtime Database 주입과 읽기·쓰기·트랜잭션·리스너 도우미 | Realtime Database, Flow | core |
| firestore | 앱이 지정한 DB 이름·캐시로 Firestore 제공, 델타 질의·스냅샷 Flow | Firestore, Hilt | core |
| functions | callable 호출 골격과 오류 분류 | Functions, Hilt | core |
| messaging | FCM 수신 서비스, 타입 기반 라우팅, 토큰 리스너, 토픽 구독 | FCM, Hilt Multibinds | core, fundamental/common |
| remote-config | Remote Config fetch 와 키 조회 | Remote Config, Gson | core, fundamental/common |
| storage | 업로드 정책과 취소 가능한 업로드, URL 캐시, 멱등 삭제 | Storage, 코루틴 | core |
| cloud-sync-firebase | cloud-sync 서버 포트(문서·키·객체·uid)의 Firestore·Storage·Auth 구현 | Firestore, Storage, Hilt | common/cloud-sync, core, auth, firestore, storage, fundamental/common |
| device-session-firebase | 단일 활성 기기 세션 포트의 Realtime Database 구현 | Realtime Database, Hilt | common/device-session, core, auth, database, fundamental/common |
| sync-heads-firebase | 변경 표식을 Realtime Database 로 구현해 cloud-sync 엔진과 세션 인계를 잇기 | Realtime Database, Hilt | common/cloud-sync, common/device-session, core, database, device-session-firebase, fundamental/common |

## 모듈별 설명

- **core**: firebase 계열의 최하위 모듈입니다. Firebase BOM 버전을 올리는 곳이 여기 하나뿐이고, 새 Firebase 모듈은 이 모듈을 먼저 의존합니다. `INTERNET` 권한도 여기서 한 번만 선언하고 `@FirebaseGson` 을 제공합니다. SDK 타입을 모르는 공통 실패 분류(`FirebaseFailure`)와 `firebaseResult`(취소는 그대로 던짐), 시간 제한 도우미를 두고, SDK 별 예외 분류는 각 SDK 모듈에 맡깁니다. `retrofit-gson` 은 `api` 로 노출하지 않고, 직렬화 DTO 는 두지 않습니다.
- **auth**: 콜백 기반 인증 API 를 suspend 함수로 감싸고 Auth 예외 분류기를 줍니다. 예외는 잡지 않고 호출부가 성공, 실패를 분기하며, `FirebaseAuth` 인스턴스는 이 모듈만 제공해 중복 바인딩을 막습니다.
- **crashlytics**: `CrashlyticsManager` 가 `fundamental/common` 의 `CrashReporter` 포트를 구현합니다. 포트 바인딩과 로거 연결은 앱이 하고, 하위 모듈은 이 클래스를 직접 주입하지 않고 경계에서 보고합니다. 스택트레이스의 파일명과 줄번호를 유지하는 `-keepattributes SourceFile,LineNumberTable` 규칙을 `consumer-rules.pro` 로 전파합니다.
- **firestore**: `FirebaseFirestore` 를 `@FirestoreDatabaseId` 로 앱이 바인딩한 데이터베이스 이름으로 만듭니다. 기본값이 없어 빠뜨리면 `Dagger/MissingBinding` 으로 빌드가 멈춥니다. 캐시 설정은 생성 지점에서만 적용하고, 델타 질의 커서는 밀리초가 아닌 복합 커서(초·나노·문서 id)를 씁니다. Repository 같은 데이터 접근 로직은 두지 않습니다.
- **messaging**: `AppFcmService` 가 의존만으로 앱 매니페스트에 병합됩니다. 수신 메시지는 `canHandle` 조건으로 타입에 맞는 핸들러에 라우팅되며 핸들러와 토큰 리스너는 Hilt `@IntoSet` 으로 등록합니다. `@Multibinds` 선언이 있어 기여가 0개여도 컴파일됩니다. 서비스 콜백은 처리가 끝날 때까지(상한 있음) 기다립니다. 서비스 keep 규칙을 지우면 R8 릴리스에서만 수신이 멈춥니다.
- **remote-config**: fetch 와 키 조회를 한 클래스로 감쌉니다. 앱 중립 키 이름만 `RemoteConfigConstants` 에 두고 기본값은 호출부가 넘깁니다. 초기화 실패는 `Result` 로, 앱 버전 파싱 실패는 `null` 로 접고 취소는 전파합니다. 단순 키 조회 예외는 SDK 에서 그대로 올라옵니다. `AppVersion` 모델(앱 업데이트 판정용)은 R8 keep 규칙과 함께 관리합니다.
- **app-check**: 견본 Inventory 를 뺀 앱 8개가 모두 의존합니다. 앱 시작 때 공급자를 설치하고(debug 빌드는 디버그 공급자, 운영 빌드는 Play Integrity), 토큰을 우리 서버 요청 헤더로 붙이는 OkHttp 인터셉터를 제공합니다. 디버그 공급자는 debug 소스셋에만 둬 운영 빌드에 들어가지 않습니다. 인터셉터는 우리 서버 클라이언트에만 붙이고, 401 재시도는 요청당 한 번으로 묶습니다.
- **database**: `FirebaseDatabase` 를 앱이 정한 인스턴스 주소로 주입하고, 오류 코드를 잃지 않는 실패 분류와 쓰기, 한 번 읽기, 트랜잭션, 리스너 Flow 도우미를 줍니다. 디스크 영속은 이 모듈에서 켜지 않습니다.
- **functions**: 앱이 바인딩한 리전의 `FirebaseFunctions` 와 callable 호출·계약 검사 골격, 오류 분류, 안전한 Map 읽기를 제공합니다. Firestore SDK 는 의존하지 않습니다.
- **storage**: 업로드 정책과 취소되는 업로드, URL 캐시, 멱등 삭제, 형제 파일 정리, 오류 분류를 한곳에 둡니다. 규칙으로만 읽는 개인 사진은 다운로드 URL 을 만들지 않는 업로드를 씁니다. 이미지 압축은 이 모듈에 들이지 않고 앱이 공개 SDK(`net.plumt.image`)를 직접 씁니다.

## common 포트의 Firebase 구현

세 모듈 모두 현재 Sogon 이 씁니다. 공통으로 경로·필드 이름은 보안 규칙과 같은 값이라 함께 바꾸고, 모든 SDK 호출은 가드 함수로 감싸 분류된 예외로 올리며 취소는 삼키지 않습니다. 보고(Crashlytics)와 도메인 모델은 두지 않습니다.

- **cloud-sync-firebase**: 서버 쓰기는 트랜잭션 안에서 병합 규칙으로 비교한 뒤에만 하고(단순 덮어쓰기 금지), 내려받기는 캐시가 아닌 서버에서 서버 시각 기준 복합 커서로 읽습니다. 사진은 다운로드 URL 없이 올려 규칙을 우회하는 토큰 URL 이 생기지 않게 합니다.
- **device-session-firebase**: 세션 인계를 Realtime Database 트랜잭션으로 합니다. 트랜잭션 핸들러는 여러 번 불리므로 현재 값만 보고 판정합니다. cloud-sync 는 의존하지 않습니다.
- **sync-heads-firebase**: 변경 표식을 Realtime Database 에 두고 cloud-sync 엔진에 꽂습니다. 표식은 힌트일 뿐이라 깨진 값은 없는 것으로 봅니다. 활성 기기가 되면 동기화를 요청하고, 활성 기기를 잃으면 마지막 업로드 뒤 예약을 끊습니다.

## 공통 사항

- 이 모듈들에 닿는 앱은 `google-services` 플러그인을 적용해야 하며, 없으면 `FirebaseConfigGuard` 빌드 가드가 실패시킵니다(remote-config 는 `shared/feature/app-update` 경유 경로를 제외).
- 로깅은 `fundamental/common` 의 `Logger` 를 씁니다.
- 직렬화 DTO 에 keep 규칙이 없으면 `ConsumerRulesGuard` 가 막습니다.
