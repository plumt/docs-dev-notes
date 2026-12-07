# yunseongApps 아키텍처

## 개요

yunseongApps는 Android 앱 8개(Lottomate, Lunar, QRScanner, Diding, Moduta, Fxrate, AirTalk, Sogon)와 검증용 견본 앱 1개(Inventory)를 담은 멀티 앱 모노레포입니다.
Clean Architecture와 Modular Architecture를 기반으로, 새 앱을 만들 때 기존 모듈을 조립하는 것이 기본이 되도록 설계했습니다.
규칙은 문서에만 두지 않고 Gradle Convention Plugin의 Guard로 빌드 시점에 강제합니다.

## 모듈 계층 구조

```
┌──────────────────────────────────────────────────────┐
│              Apps (apps/*)                           │  조립 전용: Application, MainActivity,
│  lottomate, lunar, qrscanner, diding, moduta,        │  내비게이션, DI 바인딩
│  fxrate, airtalk, sogon, inventory(견본)             │
└────────────────────────┬─────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────┐
│   App Core / App Feature (apps/<app>/core, feature)  │  앱 전용 도메인·데이터·화면
└────────────────────────┬─────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────┐
│         Shared Feature (shared/feature/*)            │  앱에 붙이면 동작하는 기능 완성품 (19개)
└────────────────────────┬─────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────┐
│         Shared Core (shared/core/*)                  │  토대: 인프라·UI 부품·도메인 계산 (73개)
│  fundamental / common / firebase                     │
└──────────────────────────────────────────────────────┘
```

총 201개 모듈입니다. Shared Core는 fundamental 4, common 56, firebase 13이고,
Shared Feature는 19개, 앱 전용 모듈은 109개(앱마다 4~21개)입니다. 달 천문 계산, 권한, QR, 이미지 압축, 소셜 로그인, 시각 보정, 앱 잠금, 딥링크, 리뷰 요청 모듈은 공개 SDK 로 옮겨 더 이상 이 저장소의 모듈이 아닙니다.

shared 모듈 문서는 [shared/core](shared/core.md), [shared/feature](shared/feature.md)에 있습니다.

## 의존성 규칙

| 모듈 | 허용 | 금지 |
|------|------|------|
| App | Shared Core, Shared Feature, 자기 앱의 core/feature | 다른 앱 |
| App Feature | 자기 앱 core, Shared Core, Shared Feature | 다른 feature(같은 앱 포함, 화면 부품 재사용만 사유와 함께 예외 등록) |
| App Core | Shared Core, 자기 앱의 다른 core | 같은 앱의 feature(계층 역전) |
| Shared Feature | Shared Core, 같은 feature 그룹 내부 형제 모듈 | 다른 그룹의 shared feature, 앱 |
| Shared Core | 다른 Shared Core(신중하게) | feature, 앱 |

### 빌드가 강제하는 6규칙 (`DependencyLayerGuard`)

1. `shared/*`는 `apps/*`를 참조할 수 없다 (역참조 금지)
2. `apps/A`는 `apps/B`를 참조할 수 없다 (앱 간 교차 금지)
3. `shared/core`는 `shared/feature`를 참조할 수 없다 (계층 역전 금지)
4. `shared/feature` 그룹 간 교차 참조 금지 (같은 그룹 내부 형제는 허용)
5. 앱 feature 간 참조 금지 (화면 부품 재사용만 allowlist)
6. 앱 core는 같은 앱의 feature를 참조할 수 없다

위반하면 configure 단계에서 빌드가 실패합니다. 규칙 4의 allowlist는 비어 있고, 규칙 5의 allowlist에는
Lottomate의 화면 부품 재사용 3쌍(홈이 번호 입력 시트·통계 이력 행을 띄우는 경우 등)만 사유와 함께 등록돼 있습니다.
여러 화면이 함께 쓰는 데이터·도메인은 allowlist에 넣지 않고 앱 core로 옮깁니다.
모듈 안쪽 계층(`domain` 패키지가 Room, Retrofit, `android.*`를 import하지 않기)은 별도 검사 스크립트가 봅니다.

### 포트 인터페이스 패턴

방향 규칙만으로는 "공용 모듈이 앱 전용 구현을 필요로 할 때" 답이 없어 역참조로 메워지기 쉽습니다.
이럴 때는 공용 모듈이 계약(인터페이스)만 소유하고 각 앱이 구현·바인딩합니다.

딥링크가 대표 사례입니다. `DeepLinkRouter` 계약은 공개 딥링크 SDK(`net.plumt.deeplink`, Compose 의존 없음)가 갖고, `navigation-base`는 NavController 를 붙이는 Compose 쪽 구현을 격리해
host-to-route 매핑 표만 받는 표준 구현체(`MapRouteDeepLinkRouter`)를 제공합니다. 앱은 매핑 표만 주입하므로 앱마다 라우터 클래스를 새로 만들지 않고, 같은 표에서 SDK 화이트리스트도 파생합니다.
`AttachableDeepLinkRouter`를 `DeepLinkRouter`로 노출하는 별칭 바인딩은 `app-shell`이 한 번만 제공하므로 앱이 다시 선언하면 중복 바인딩으로 컴파일이 멈춥니다.
`AppLaunchInfo`처럼 하위 모듈이 `MainActivity`를 알아야 할 때도 직접 참조하지 않고 포트로 받습니다.

dev·prod 환경도 포트로 받습니다. 환경의 근원은 앱 플레이버(`BuildConfig.IS_PROD`) 하나이고, 앱은 `AppEnvironmentConfig` 설정값만 넘기며
공용 모듈이 `AppEnvironment`를 만듭니다. 설정값에는 기본 바인딩이 없어 앱이 빠뜨리면 Hilt 컴파일 오류가 납니다.
라이브러리 모듈이 빌드 타입이나 `applicationId` 문자열로 환경을 추론하면 prodDebug·devRelease에서 틀리기 때문입니다.

## 앱 모듈 규격

앱은 주제만 다르고 뼈대는 같아야 하므로 규격을 문서가 아니라 Guard로 빌드에서 막습니다.
Guard는 규약 플러그인이 적용될 때 함께 걸려 configure 단계에서 위반을 찾고 빌드를 세웁니다. 지금 8종입니다.

| Guard | 막는 것 | 대상 |
|---|---|---|
| `DependencyLayerGuard` | 위 의존성 6규칙 위반 | 앱·라이브러리 |
| `ModuleConventionGuard` | 화면 모듈의 `library + hilt + compose` 손조합, `plugins { }` 선언 순서 불일치 | 앱·라이브러리 |
| `AppModuleShapeGuard` | 앱 모듈에 조립 이외의 파일·중첩 디렉터리·Android 컴포넌트 | 앱 |
| `FirebaseConfigGuard` | Firebase 모듈에 닿는데 `google-services` 설정이 없음 | 앱 |
| `AdIdVariantGuard` | 구글 테스트 광고 ID가 `debug { }` 밖에 고정됨 | 앱 |
| `ConsumerRulesGuard` | 리플렉션 직렬화 DTO가 있는데 `consumer-rules.pro`에 keep 규칙이 없음 | 라이브러리 |
| `MigrationSafetyGuard` | 마이그레이션도 명시적 허용도 없는 파괴적 DB 마이그레이션 | 라이브러리 |
| `HiltWorkerGuard` | `@HiltWorker`가 있는데 androidx.hilt 컴파일러가 없음(워커가 조용히 안 만들어짐) | 앱·라이브러리 |

- 앱 모듈 패키지 루트에는 `Application`, `MainActivity`, `di/`, `navigation/`만 허용합니다.
  `di/` 아래로 숨기는 우회와 이름을 바꾼 Service·Receiver·Provider·Activity·Worker도 기능으로 보고 막습니다.
- 화면 모듈 판정은 문자열 포함이 아니라 경로 마디(`feature`·`screen` 등)로 합니다. 이름 짓기로 규칙을 빠져나가지 못하게 하려는 것입니다.
- 각 Guard는 `-Pskip...=true` 긴급 우회 플래그가 있지만 커밋 전에 되돌립니다.
- dev/prod 플레이버, 서명, buildTypes는 앱이 다시 적지 않고 `convention.android.application`이 등록된 앱 목록을 보고 만듭니다.

`AppModuleShapeGuard`의 예외 목록(`ALLOWLIST`)은 비어 있고, 모든 앱이 규격을 지킵니다.

## 새 기능을 어디에 만드는가

1. 만들기 전에 모듈 인덱스에서 같은 일을 하는 모듈이 있는지 확인합니다. 있는데 모양이 안 맞으면 새로 만들기보다 그 모듈을 고칩니다.
2. 배치 판정: 앱 고유 도메인이면 `apps/<앱>`, 다른 모듈이 가져다 쓰는 토대(부품·골격·도구·도메인 계산)면 `shared/core`
   (홀로 서면 `fundamental`, 아니면 `common`), 앱에 붙이면 그 기능이 동작하는 완성품이면 `shared/feature`.
   화면 유무는 기준이 아닙니다. 여러 모듈이 재사용하는 Compose 부품·골격(`designsystem`·`ui`·`app-shell`)도 core 입니다.
   2026-12 에 이 기준으로 바꾸면서 차트·코치마크·이미지 선택·이미지 저장·공유·설정 UI 6개를 `shared/feature` 에서 `shared/core/common` 으로 옮겼습니다(경로·참조를 함께 바꾸는 이동 스크립트 사용).
3. 승격은 두 번째 앱이 필요로 할 때 합니다. 미리 shared로 올리면 쓰이지 않는 재고만 늘어납니다.
4. `shared/`에 두는 기준은 "여러 앱이 쓴다"가 아니라 "어떤 앱에 넣어도 동작한다"입니다.
   권한은 쓰는 모듈의 매니페스트가 선언하고, DB 이름이나 채널 id는 모듈에 하드코딩하지 않습니다.

## 확장점 규약

공용 모듈에 확장점을 둘 때는 메커니즘보다 "앱이 바인딩을 빠뜨리면 무슨 일이 일어나야 하는가"를 먼저 정합니다.

| 부재 시 있어야 할 결과 | 메커니즘 |
|---|---|
| 그 기능을 안 쓰는 게 정답 (옵트인) | `@BindsOptionalOf`, 소비처에서 건너뜀 |
| 참여하는 것만 모으면 됨 | `@Multibinds` + `@IntoSet` |
| 동작하는 기본값이 필요 | `@BindsOptionalOf` + `orElseGet { 기본값 }` |
| 앱마다 반드시 달라야 함 | 기본 바인딩을 만들지 않아 누락 시 컴파일 실패 |
| 앱이 쓰겠다고 한 기능이 조용히 안 도는 것 | 금지 (no-op 기본 바인딩 등) |
| 화면 외관 | Composable 슬롯 (`AppShell`의 `bottomBar`·`content` 등) |

판정 질문은 "앱이 그 기능을 쓰려고 의도했는가"입니다. 의도했는데 배선이 빠졌다면 컴파일 실패로 만들어야 하고,
조용히 안 도는 구조는 만들지 않습니다.

## 새 앱 골격 (생성기)

새 앱은 다른 앱을 복사하지 않고 생성 스크립트(`create-app.sh`)로 만듭니다. 만든 직후 빌드되고 문서 검사기와 단위 테스트를 통과하는 모양입니다.

| 생성물 | 모양 |
|---|---|
| 앱 `build.gradle.kts` | 규약 플러그인과 빌드 전 검증 설정. 버전은 0.0.1(1)에서 시작하고 1.0.0은 첫 출시 때 사람이 올림 |
| `<Name>Application` | 공용 `StartupApplication` 상속(공용 초기화 자동) |
| `MainActivity` | `ShellHostActivity` 상속, `AppShellSpec` 하나를 넘김 |
| `di/` | 딥링크 host→route 맵 하나(화이트리스트와 라우터가 여기서 파생), 오류 보고 바인딩, 환경 설정값 |
| `navigation/` | 탭 목록(`Screen`), 셸 명세, 테마 한 곳(`BrandTheme`), 첫 실행 권한 안내 목록, 공용 전환을 쓰는 NavGraph |
| `feature/<이름>` | `convention.feature` 화면 모듈. 자기 목적지를 `@IntoSet`으로 자가등록하고, 순서는 옵션에 적은 차례대로 정해짐 |
| `core/database` | 옵션일 때만. Room 모듈 |
| 앱 문서·E2E | `AGENTS.md`, `docs/` 한 벌, 스모크 시나리오, 재사용 확정표 |

- 설정 파일·네이티브 소스는 생성기가 쓰지 않습니다. 규약 플러그인이 첫 빌드 때 빈 스텁을 만듭니다.
- 플레이버·서명은 앱 build 파일에 적지 않고 규약 플러그인의 앱 목록 등록만 합니다.
- feature 모듈을 나중에 붙일 때는 모듈 생성 스크립트와 `dev.py wire`가 의존 줄·딥링크 맵·탭 목록을 멱등으로 더합니다. 자가등록이라 NavGraph는 열지 않습니다.
- 설정 화면은 만들지 않습니다. 설정 feature를 붙일 때 공용 `SettingsScaffold`의 표준 슬롯을 채웁니다.

## 에러 전파 경계

모든 모듈의 `catch`·`runCatching`·`Flow.catch`가 같은 규칙을 따르고, 회귀는 검사 스크립트(`check-error-propagation.py`)가 막습니다.

- core·feature 모듈은 에러를 삼키지 않고 크래시 리포트에 직접 보내지 않습니다. 원인(`Throwable`)을 담아 다시 던지거나 `Result`·`Failed(cause)` 같은 값으로 올립니다.
- 보고는 실패가 더 올라갈 곳이 없는 경계에서 한 번만 합니다. 경계는 ViewModel, Worker, Receiver, Service, FCM 핸들러, Activity, `Application`, 장수 코루틴 스코프입니다.
- Composable은 경계가 아닙니다. 결과를 콜백으로 Activity·ViewModel에 넘깁니다(딥링크 배선 결과는 `DeepLinkHostActivity`가 보고).
- 보고 도착지(Crashlytics 또는 logcat)는 앱 루트 모듈이 `CrashReporter` 바인딩으로 정합니다. Crashlytics를 직접 의존하는 것은 앱 모듈뿐입니다.
- 연결 실패는 예상된 실패라 보고하지 않고 화면 상태만 바꿉니다. 연결 실패 판정 함수는 공용 하나만 씁니다.
- 취소(`CancellationException`)는 보고하지 않고 다시 던집니다.
- 국소 처리(삼키기)는 닫힌 사유 목록(입력 검증, 파싱 폴백, 기능 탐지, 없음이 정상, best-effort 정리 등)에 해당할 때만 하고, 그 자리에 사유를 주석으로 남깁니다.
- 주 작업은 성공했지만 데이터가 버려진 "회복된 손실"은 던질 수도 삼킬 수도 없어 필수 리스너 포트로 올리고 앱이 보고합니다.

## 아키텍처 패턴

### 화면 공장화 골격 (`convention.feature` + `presentation-base`)

신규 화면 모듈은 `convention.feature` 하나만 적용하면 library + hilt + compose, `presentation-base`,
`ui-base`, `designsystem`, 테스트 의존(JUnit, MockK, coroutines-test, Turbine)이 준비됩니다.

상태 홀더는 공개 액션 수로 고릅니다.

| 상황 | 베이스 |
|---|---|
| 공개 액션 0~3개 단순 화면 | `StateViewModel<S, E>` |
| 공개 액션 4개 이상, 또는 UI/ViewModel 독립 개발 | `MviViewModel<S, I, E>` (단일 `onIntent`) |
| 상태·액션이 없는 값 전달 | 평범한 `ViewModel` |

설계 근거는 다음과 같습니다.
- `UiState`는 `data class`로 둡니다. `sealed` 계층은 `copy` 부분 갱신이 안 돼 로딩과 에러가 겹치는 화면을 표현하지 못합니다.
- `LoadState<T>`가 `isLoading`/`error`/`data` 세 필드를 대체해 "로딩 중이면서 에러" 같은 불가능한 조합을 타입으로 막습니다.
- 효과(effect)는 `replay = 0`입니다. 화면이 없는 동안 쌓아 두면 복귀 시 과거 내비게이션이 한꺼번에 실행됩니다.
- 기존 모듈을 일괄 이관하지 않고, 신규 화면부터 적용하며 손댈 일이 생길 때 옮깁니다.

### 앱 셸과 화면 자가등록

`MainActivity`와 바텀 내비게이션의 껍데기는 앱마다 새로 쓰지 않습니다. 2026-11에 공용 셸 호스트를 도입해
앱 8개(견본 제외)가 모두 `ShellHostActivity`를 상속하고, 셸 명세 `AppShellSpec` 하나를 `setShellContent`에 넘깁니다.
NavHost는 앱이 소유하고 명세에 넣지 않습니다. 견본 Inventory만 한 단계 아래인 `DeepLinkHostActivity` 위에 직접 조립합니다.

| 조각 | 위치 | 하는 일 |
|---|---|---|
| `DeepLinkHostActivity` | app-shell | 딥링크 주입 필드, `onNewIntent` 큐잉, 앱 안 `SELF` 링크 디스패치(`dispatchSelfIssuedLink`), 실패 보고 |
| `ShellHostActivity` | app-shell | 위를 상속해 명세에서 테마·관문 복원·딥링크 배선·공용 오버레이·셸을 파생 |
| `AppShellSpec` | app-shell | 탭 목록, 관문(스플래시) 라우트, 테마, 바텀바 슬롯, 앱 전용 오버레이, 딥링크 배선 방식 |
| `AppShell` · `AppBottomNavigationBar` | app-shell | Scaffold 셸과 바텀 탭 바. 탭 전환 백스택 옵션은 고정이라 파라미터로 열지 않음 |
| `ShellOverlay` · `LaunchGate` | navigation-base | 공용 모듈이 셸 위에 그릴 오버레이(`@IntoSet`)와 시작 관문 통과 여부(옵션) |

- 앱마다 다른 점은 없애지 않고 명세의 데이터로 받습니다(탭·아이콘, 하단 패딩 제외 라우트, 배너 광고를 얹은 바텀바 등).
- 라우트별 대기·폐기 규칙이 있는 앱(AirTalk, Sogon)은 `DeepLinkWiring.Custom`으로 전용 딥링크 배선을 넘깁니다.
- `enqueueLaunchDeepLink()` 호출 지점은 앱에 남깁니다. 앱마다 초기화 순서가 달라 베이스로 끌어올리면 순서가 뒤집히기 때문입니다.
- 공용 오버레이는 NavHost 밖에서 그립니다. 안으로 들어가면 `hiltViewModel()` 범위가 바뀝니다.

`navigation-base`의 `FeatureDestination` 계약으로 feature 모듈이 자기 화면을 `@IntoSet`으로 등록하면, 앱 NavGraph는
등록된 목적지를 소비만 합니다. 옵트인이라 등록이 없는 앱은 빈 집합으로 기존 방식 그대로 동작합니다.
앱 정책을 담는 화면(스플래시 등)은 앱이 계속 소유합니다. 라우트의 단일 출처는 목적지 구현체의 `ROUTE` 상수이고,
탭 정의와 딥링크 매핑이 그 상수를 참조합니다.

### api/impl 컨테이너 모듈 패턴

무거운 의존성(Room+KSP, Compose)을 소비자 컴파일 경로에서 빼기 위해 계약과 구현을 분리합니다.
상위 디렉터리는 `build.gradle.kts`가 없는 컨테이너입니다.

```
shared/feature/notification-inbox/
├── notification-inbox-api/    도메인 모델 + Repository 계약 (Room·KSP·Compose 없음)
├── notification-inbox-impl/   Room + SQLCipher + FCM 핸들러 + DI 바인딩
└── notification-inbox-ui/     Compose 화면 + ViewModel (api만 의존)
```

적용 대상은 `notification-inbox`입니다(같은 구조였던 잠금 `lock`은 2026-12 공개 SDK 로 옮겨 모듈이 없습니다). 핵심 규칙은 다음과 같습니다.
- impl의 Room은 `implementation`으로 선언합니다. `api`로 노출하면 소비자 classpath로 다시 전파돼 분리 효과가 사라집니다.
- api 모듈에는 `convention.android.hilt`를 적용하지 않습니다 (KSP 태스크가 생기기 때문).
- Room `@Entity`는 api에 두지 않고, api의 공개 타입이 Room·Compose 타입을 노출하지 않게 합니다.
- 앱은 보통 `-impl`과 `-ui`를 의존합니다.

### 소셜 로그인 (공개 SDK 조립)

소셜 로그인은 공개 SDK(`net.plumt.sociallogin`)를 쓰고, 저장소에는 공용 소셜 로그인 모듈이 없습니다(2026-12 삭제).
SDK도 계약(core)과 제공자별 아티팩트(Google, Kakao, Naver)로 나뉘어 있어, 앱은 필요한 수단만 의존합니다.

- 조립은 앱의 `di/` 한 곳에서 합니다. 수단별 Provider를 설정 빌더에 등록해 로그인 매니저를 싱글턴으로 제공합니다. 채택 앱은 Sogon, AirTalk입니다.
- 키는 앱이 NativeConfig 경유로 제공합니다. 키가 없는 수단은 버튼을 그리지 않습니다.
- 설정 형식이 틀린 수단은 빼고 보고해, 앱 시작에서 죽지 않게 합니다.

### 범용 기능의 공개 SDK 분리

앱과 무관하게 쓸 수 있는 기능은 공개 SDK(`sdk-kotlin-*`, Maven Central `net.plumt.*`)로 옮기고, 저장소에는 Hilt 연결 코드와 얇은 어댑터만 남깁니다.
2026-12 기준 달 계산, 권한, QR 스캔·생성, 광고, 이미지 압축, 소셜 로그인, 시각 보정, 앱 잠금, 딥링크, 리뷰 요청·업데이트 판정이 옮겨졌습니다.

- 옮길 때는 앱이 쓰던 공개 API 를 어댑터 모듈이 그대로 유지해, SDK 전환 커밋에서 앱 코드가 바뀌지 않게 합니다(광고).
- 권한은 원래 권한 하나당 모듈 하나(11개)에 빌드 Guard 까지 두는 구조였는데, SDK 하나와 연결 모듈 하나로 줄이면서 모듈 12개와 Guard 1종을 지웠습니다.
- SDK 로 옮긴 뒤 쓰는 곳이 없어진 저장소 모듈(이미지 압축, 소셜 로그인 사본, 잠금 api/impl/ui 3개, 딥링크, 리뷰 요청)은 남기지 않고 삭제합니다.
- 앱 잠금은 SDK 가 상태 기계·시도 제한·생체 인증(`lock`)과 잠금 관문·해제 화면(`lock-compose`)을 함께 제공하고, 채택 앱은 Sogon 입니다.
- 딥링크는 파싱·화이트리스트·발신자 신뢰 판정을 SDK 가 마치고, 저장소의 `navigation-base` 는 NavController 를 다루는 Compose 쪽 구현만 맡습니다.
- 업데이트 판정은 기존 `app-update` 모듈이 SDK 판정기에 위임하고, 앱들이 쓰던 판정 결과 계약은 그대로 둡니다. 리뷰 요청 모듈은 지우고 SDK 를 씁니다.

### 시간 보정 패턴 (`TimeProvider` + `TimeCorrection`)

시각 의존 로직은 `System.currentTimeMillis()` 직접 호출 대신 `TimeProvider`를 주입받아 테스트에서 시각을 고정할 수 있게 합니다.
앱이 `TimeCorrection`을 `@IntoSet`으로 등록하면 보정 시각으로 자동 승격됩니다. 지금은 Lottomate가 시각 SDK(`net.plumt.time`) 어댑터를 등록합니다
(옛 `time-sync` 모듈은 2026-12 SDK로 교체).
Hilt는 다른 모듈의 바인딩을 대체할 수 없어 교체가 아니라 위임 구조를 씁니다. 보정이 실패하거나 null이면 기기 시간으로
폴백하는 것이 계약의 일부입니다.

### 딥링크 화이트리스트

커스텀 스킴은 OS가 발신 앱을 제한하지 않으므로 네 겹으로 막습니다.

| 겹 | 수단 | 막는 것 |
|----|------|--------|
| 1 | host/path 화이트리스트 (SDK `DeepLinkRoute`, 앱의 host-to-route 표에서 파생) | 등록하지 않은 경로 진입 |
| 2 | 발신자 신뢰 수준 (`PUBLIC` < `FIRST_PARTY` < `SELF`) | 외부 앱이 민감 화면을 여는 것 |
| 3 | 쿼리 파라미터 선언 (선언 밖 파라미터는 버리고 깨진 쿼리는 거부) | 임의 파라미터 주입 |
| 4 | 검증을 통과한 링크(`ResolvedDeepLink`)의 생성자를 SDK 안 `internal`로 | 검증을 우회한 인스턴스 생성 |

검증은 SDK(`net.plumt.deeplink`)가 하고, 저장소는 SDK 설정과 라우터 연결만 둡니다.
`SELF` 요청은 `DeepLinkHostActivity.dispatchSelfIssuedLink` 한 곳에서만 만듭니다. SDK 의 발신자 생성자는 공개라 다른 곳에서 만들면 외부 문자열이 `SELF` 로 올라갈 수 있어, 앱 함정 검사가 그 밖의 생성을 막습니다.
referrer 판정은 위조 가능하므로 신뢰 근거로 쓰지 않고, 결제나 계정 변경 같은 동작은 앱 내 인증을 다시 요구합니다.

## 빌드 시점 검증

Convention Plugin이 "빌드는 성공하지만 런타임이나 출시 후에야 드러나는" 문제를 미리 막습니다.
플러그인과 Guard 목록은 [docs/build-and-tooling.md](docs/build-and-tooling.md)에 정리했습니다.

| 검사 (`convention.verify.prebuild`) | debug | release |
|---|---|---|
| 필수 설정 키가 비어 있음 | 경고 | 실패 |
| 구글 테스트 AdMob 퍼블리셔 ID 사용 | - | 실패 |
| 매니페스트 딥링크 스킴 불일치 | 실패 | 실패 |
| release 서명 키스토어·자격증명 누락 | - | 실패 |
| `versionCode`가 최소값 미만 | - | 실패 |

심각도를 나눈 이유는, debug에서 막으면 개발자가 우회 플래그를 상시 켜게 되어 검증 자체가 무의미해지기 때문입니다.
개발 중에는 경고, 출시 경로에서는 차단합니다. 검증 태스크는 variant별로 만들어 `assembleDebug`가 release 규칙에 막히지 않게 합니다.

## 앱 표준과 가족 UI

Guard가 모듈 모양을 막는다면, 앱 표준 검사기(`app_standard.py`)는 앱이 갖춰야 할 동작과 화면 규칙을 봅니다.
모든 앱 필수 67항목과 프로필 조건부·저장소 단위 24항목이 있고, 판정은 문자열 존재가 아니라 배선·참조·값을 봅니다.
앱 관문(`gate`)이 이 검사기 하나만 부르며, 예외는 사람만 기한을 붙여 등록합니다.

| 묶음 | 대표 규칙 |
|---|---|
| 셸 | `StartupApplication` 상속, `ShellHostActivity`(또는 `DeepLinkHostActivity`) 상속, 오프라인 관문·프로세스 복원·딥링크 보류 배선, 공용 종료 확인 |
| 테마·디자인 | 테마 진입은 `BrandTheme` 한 곳과 `AppThemeHost` 한 호출, 화면 코드에 하드코딩 색 금지, Paper 부품 우선, Material3 원시 부품 직접 호출 0 목표 |
| 설정 | 공용 `SettingsScaffold`, 빌드에서 온 버전 표시, 문의 메일·라이선스·방침 행 |
| 가족 UI | 공용 화면 전환(`rememberFamilyNavTransitions`), 켜짐·꺼짐 크기가 같은 스위치 썸, 취소 계열 문구 통일, 화면 안 앱 마크는 런처 아이콘과 같은 자원, 권한은 공용 매니저와 안내 게이트, 위험 설정 행의 위치·톤 |
| 중복 | 앱 사이 복제 파일 0. 여러 앱에 복제된 구현은 공용 모듈로 올림 |

- 가족 UI는 여러 앱이 한 제품군처럼 보이게 하는 규칙입니다. 전환 시간·곡선 값은 디자인시스템의 `FamilyMotion` 한 곳에서 옵니다.
- Paper 부품(디자인시스템의 `design.paper.*`)은 인자를 기본값과 함께 추가만 하고 지우거나 이름을 바꾸지 않아, 기본값으로 쓰는 다른 앱의 모양이 바뀌지 않습니다.
- 디자인 품질(여백·위계·취향)은 스크립트가 보지 못하므로 스크린샷 검수로 나눕니다.

## ProGuard/R8 규칙 배치

- SDK 규칙은 그 SDK를 쓰는 모듈의 `consumer-rules.pro`에 둡니다. 앱 파일에 두면 새 앱이 모듈을 붙일 때마다 복사해야 하고,
  빠뜨리면 release에서만 조용히 깨집니다.
- 앱 `proguard-rules.pro`에는 앱 고유 정책만 둡니다.
- Gson·SimpleXML 같은 리플렉션 직렬화 DTO는 반드시 keep합니다. 난독화되면 예외 없이 전 필드가 null이 됩니다.
- JNI 심볼 보존 규칙은 NativeConfig 플러그인이 자동 생성합니다.

## 보안 아키텍처: NDK NativeConfig

런타임 API 키를 BuildConfig에 넣으면 APK에 평문으로 남기 때문에, 앱이 런타임에 읽는 값은 네이티브(C) 레이어로 숨깁니다.

```
앱별 설정 파일 (키의 유일한 출처, 내용은 공개하지 않음)
  → 빌드 시 생성기가 암호화된 C 소스, CMakeLists, Kotlin 래퍼, ProGuard 규칙 생성 (variant별)
  → CMake가 .so로 컴파일
  → Kotlin 래퍼가 JNI로 런타임에 복호화
```

- `convention.ndk.nativeconfig`를 적용하면 배선이 끝납니다. 모듈 경로에서 client·library·package를 추론합니다.
- 같은 입력이면 같은 산출물이 나오게 만들어 증분 빌드가 불필요하게 다시 돌지 않습니다.
- 이 방식은 정적 추출을 어렵게 할 뿐 비밀을 지켜 주지는 않습니다. 그래서 일부 공공 API 키는 앱에 넣지 않고 App Check 를 거치는 서버 프록시 뒤에 둡니다.
- Kotlin 래퍼까지 생성하는 이유는, 손으로 쓰던 래퍼가 config 변경을 따라가지 못해 실제로 드리프트가 났기 때문입니다.
- `keys`를 지정하면 그 모듈의 `.so`에 필요한 키만 들어갑니다.
- 매니페스트 meta-data로 SDK가 직접 읽는 값(지도 SDK 키, AdMob App ID)은 NDK로 숨길 수 없어
  빌드 시 설정에서 읽어 placeholder로 주입합니다.
- 서명 자격증명은 APK에 들어가지 않는 빌드 전용 값이라 NDK 대상이 아니며, 로컬 설정이나 환경변수에서 읽습니다.
- JNI 값을 ViewModel에서 직접 부르지 않고 얇은 wrapper object를 거쳐야 단위 테스트에서 목킹할 수 있습니다.

## 버전 관리

모든 의존성 버전은 `gradle/libs.versions.toml` Version Catalog 한 곳에서 관리하고 하드코딩하지 않습니다.
SDK 버전과 flavor, 서명 이름 같은 전역 상수는 convention 모듈의 `ProjectConfiguration`에 모았습니다.

## 기술 스택

| 영역 | 기술 |
|------|------|
| Android | Kotlin 2.2.10, AGP 9.0.1, Jetpack Compose(BOM 2025.08.00, Material 3), Hilt 2.56.2, Room 2.7.0-alpha12, Firebase BoM |

## 더 알아보기

- [README](README.md): 저장소 개요와 앱 현황
- [빌드와 도구](docs/build-and-tooling.md): Convention Plugin, Guard, 빌드 커맨드, 테스트 인프라, 문서 체계
- [백엔드와 웹](docs/backend-and-web.md): Cloud Functions와 관리자 웹
