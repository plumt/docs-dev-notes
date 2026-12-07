# 빌드와 도구

모노레포의 빌드 설정, 빌드 시점 검증, 개발 스크립트, 테스트 인프라, 문서 체계를 정리합니다.
구조 규칙은 [ARCHITECTURE.md](../ARCHITECTURE.md)에 있습니다.

## build-logic

`build-logic`은 루트 설정의 `pluginManagement`가 `includeBuild`로 들이는 별도 Gradle 빌드입니다.
메인 빌드의 서브프로젝트가 아니어서 플러그인 ID로만 참조하고, 내부는 셋으로 나뉩니다.

| 위치 | 담는 것 |
|------|--------|
| `build-logic/convention` | Convention Plugin 12종과 Guard 8종 (Kotlin DSL 플러그인 모듈) |
| `build-logic/scripts` | NativeConfig 생성기(Python)와 그 단위 테스트 |
| `build-logic/manifest-overlays` | 규약 플러그인이 앱 variant 에 얹는 매니페스트 조각 (버전·공지 API 정보, 결제 권한 제거) |

버전 카탈로그는 메인 빌드와 같은 `gradle/libs.versions.toml`을 읽습니다.

## Convention Plugin

모듈의 `build.gradle.kts`는 `plugins { id("convention.xxx") }` 한 줄로 설정을 받습니다.

| 플러그인 | 하는 일 |
|---------|--------|
| `convention.android.application` | SDK·Java 기본값, lint 게이트, 공통 의존, dev/prod flavor, flavor 기준 서명 분기, buildTypes, `BuildConfig.IS_PROD`, Guard 6종, Detekt |
| `convention.android.library` | SDK·Java 기본값, lint 게이트, `consumer-rules.pro` 보장, 공통 의존, Guard 5종, Detekt |
| `convention.android.hilt` | Hilt, KSP, hilt-android, hilt-compiler |
| `convention.android.compose` | Compose 컴파일러, BOM, 기본 Compose 의존 |
| `convention.buildconfig` | BuildConfig 생성 활성화. 앱에는 flavor별 Firebase 프로젝트 정보를 매니페스트 메타데이터로 실어 버전·공지 API 주소의 근원으로 씀 |
| `convention.detekt` | 정적 분석(report-only), 모듈별 baseline, 공유 설정. library/application이 자동 적용 |
| `convention.kover` | 커버리지 측정. 앱은 의존 모듈을 합산한 앱 단위 리포트. library/application이 측정 대상 모듈에 자동 적용 |
| `convention.feature` | library + hilt + compose, presentation-base, ui-base, designsystem, 테스트 의존 일괄. core 경로에서는 실패 |
| `convention.ndk.nativeconfig` | 앱별 설정에서 암호화된 C 소스, CMakeLists, JNI 래퍼, ProGuard 규칙 생성 |
| `convention.verify.prebuild` | variant마다 패키징 전 설정·서명·딥링크 검증 (앱 전용) |
| `convention.play.publish` | Gradle Play Publisher 배선 |
| `convention.screenshot` | Roborazzi + Robolectric 화면 스크린샷 테스트 |

설계 포인트는 다음과 같습니다.

- 공통 상수(`ProjectConfiguration`)에 SDK 버전, flavor 이름, 서명 설정 이름을 모아 SDK 변경 시 한 곳만 고칩니다.
- 앱 공통 빌드 설정(flavor, 서명, buildTypes)은 convention이 먼저 만들어 두고 앱은 재오픈해 고유 설정만 덧붙입니다.
  여러 앱이 같은 buildTypes 블록을 각자 갖고 있던 것을 승격한 결과이며, 지금은 앱 9개가 모두 이 설정을 받습니다.
- flavor를 쓰는 앱에는 `testDebugUnitTest` 집합 태스크를 자동 등록합니다. AGP가 만들지 않는 이 태스크가 없으면
  루트에서 테스트를 돌릴 때 flavor 앱이 조용히 건너뛰어지기 때문입니다.
- devRelease 변형은 만들지 않습니다. 전 앱에 App Check 를 넣은 뒤로 Play 밖 release 빌드는 무결성 증명을 통과하지 못해
  서버 데이터가 막히므로, 개발은 debug 빌드(디버그 공급자)로만 합니다.
- NDK flavor 인자는 `afterEvaluate`가 아니라 `configureEach`로 넘깁니다.
- lint는 NewApi를 오류로 고정해 minSdk 하위 호환을 게이트로 삼고, 기존 지적은 앱별 baseline으로 그랜드파더링합니다.
- 광고는 공개 Next-Gen 광고 SDK 위의 어댑터로 띄우므로, 같은 이름의 클래스를 싣는 레거시 광고 SDK 를 모든 의존 구성에서 전역으로 뺍니다.
  다른 라이브러리가 끌어와도 중복 클래스로 빌드가 깨지지 않게 하려는 것입니다.
- 결제(광고 제거) 판매 스위치는 앱 설정 한 곳에서 읽습니다. 꺼진 앱에는 매니페스트 조각을 얹어 결제 권한을 병합 결과에서 빼고,
  dev/prod 섹션에 스위치를 잘못 두면 조용히 무시되지 않게 빌드를 실패시킵니다.
- 앱별 클라이언트 설정 파일과 빌드 전용 시크릿을 읽는 확장 함수를 제공합니다. 앱 빌드 스크립트는 설정 파일을 직접 파싱하지 않습니다.

### Guard 8종

Guard는 플러그인이 적용될 때 configure 단계에서 위반을 찾아 빌드를 세웁니다.

| Guard | 막는 것 |
|-------|--------|
| `DependencyLayerGuard` | 의존성 계층 6규칙 위반 (역참조, 앱 간 교차, 계층 역전, feature 교차) |
| `ModuleConventionGuard` | 화면 모듈의 손조합, 플러그인 선언 순서 불일치 |
| `AppModuleShapeGuard` | 앱 모듈에 조립 이외의 파일·중첩 디렉터리·Android 컴포넌트 |
| `FirebaseConfigGuard` | Firebase 모듈에 닿는데 `google-services` 설정이 없음 |
| `HiltWorkerGuard` | `@HiltWorker` 워커가 있는데 워커 팩토리 생성기(androidx.hilt 컴파일러)가 빠짐 |
| `ConsumerRulesGuard` | 직렬화 DTO가 있는데 `consumer-rules.pro`에 실질 규칙이 없음 |
| `MigrationSafetyGuard` | 마이그레이션도 허용 플래그도 없는 `fallbackToDestructiveMigration()` |
| `AdIdVariantGuard` | AdMob 테스트 퍼블리셔 ID가 debug 블록 밖에 고정됨 |

각 Guard는 긴급 우회용 `-Pskip...=true` 플래그를 갖습니다. 값이 정확히 `true`일 때만 꺼지고 경고 로그를 남기며,
커밋 전에는 반드시 원복합니다. 플래그 존재만으로 꺼지면 `gradle.properties` 한 줄로 전 빌드의 검증이 조용히 해제되기 때문입니다.

Firebase Guard는 다른 모듈의 Gradle 모델 대신 build 스크립트 텍스트를 읽어 판정합니다.
그 모듈이 아직 평가되지 않았어도 판정할 수 있게 한 선택입니다.

`HiltWorkerGuard` 는 실제 사고에서 나왔습니다. Dagger 컴파일러만 있고 워커 팩토리 생성기가 빠져도 컴파일과 단위 테스트는 모두 통과하는데,
런타임에 WorkManager 가 워커를 만들지 못해 오프라인에서 보낸 채팅 메시지가 "전송 중"에 영구히 멈췄습니다. 테스트로 못 잡는 배선 누락이라 빌드 단계로 올렸습니다.

## 빌드 전 검증과 NativeConfig

`convention.verify.prebuild`의 검사 항목과 심각도 분리 이유, NativeConfig의 동작 흐름은
[ARCHITECTURE.md](../ARCHITECTURE.md)의 "빌드 시점 검증"과 "보안 아키텍처" 절에 있습니다.
설정 값 검사와 별도로, prod release 에서는 최종 병합 매니페스트의 광고 App ID 가 테스트 ID 가 아닌지 한 번 더 봅니다.
설정 값은 맞아도 라이브러리 매니페스트가 테스트 값으로 치환된 채 병합되면 운영 앱이 테스트 ID 로 나갈 수 있기 때문입니다.

NativeConfig 생성기는 설정 병합 우선순위(공통 → 앱 → 환경)를 convention과 같은 순서로 구현하고,
생성 산출물(C 소스, CMakeLists, Kotlin 래퍼, keep 규칙)은 손대지 않고 config 또는 생성기를 고치는 방식으로 운영합니다.

## 정적 분석

Detekt는 전 모듈에 적용돼 있고 현재 report-only(위반이 있어도 exit 0) + 모듈별 baseline 그랜드파더링 단계입니다.
게이트로 쓰기에는 아직 이르다는 점을 문서에 명시했고, 규칙을 끌 때는 근거를 주석으로 남깁니다.
AGP Lint와는 별개 도구로, Lint는 Android API·리소스 오용을, Detekt는 Kotlin 스타일·복잡도를 봅니다.

Gradle 밖의 정적 검사는 `scripts/check-*.py` 로 둡니다. 모두 표준 라이브러리만 쓰고 몇 초 안에 끝납니다.
기존 위반은 baseline 으로 고정하고 **새로 늘어나는 것만** 실패시키는 래칫 방식이 대부분입니다.

| 검사 | 막는 것 |
|------|--------|
| 계층 import | 모듈 **안쪽** `domain` 패키지가 Room·Retrofit·OkHttp·`android.*`·데이터 계층 패키지를 import |
| 하드코딩 문자열 | Kotlin 소스의 한글 문자열 리터럴이 파일별 기준보다 늘어남 |
| 에러 전파 | core·feature 모듈이 실패를 삼키거나 크래시 리포트에 직접 보냄 (보고는 ViewModel·Worker 등 경계와 앱 모듈만) |
| 로캘 숫자 | `strings.xml` 의 정수 서식(`%d`)·기본 로캘 의존 포맷. 비라틴 숫자 로캘에서 한국어 문구에 다른 숫자 체계가 섞이는 결함 |
| 판매 스위치 | 결제 판매 스위치가 실수로 켜짐 (설정과 빌드 산출물의 결제 권한까지 확인) |
| 가족 UI | 앱 표준의 UI 항목(공용 화면 전환, 스위치 모양, 취소 문구, 공용 권한 요청 등 7개) 위반 위치 |
| 재고 조립 | 어느 앱도 채택하지 않은 공용 모듈이 비출시 견본 앱(Inventory)에 붙어 있지 않음 |
| 커버리지 래칫 | 앱 단위 합산 커버리지가 기준선보다 0.5%p 넘게 떨어짐. 기준선에 측정 당시 버전 카탈로그 해시를 함께 적어, 의존성 버전이 바뀌었는데 기준선을 다시 재지 않은 하락은 따로 구분해 알림 |
| shared 분기 | release 브랜치에만 있는 shared 변경 (새 앱이 표준을 못 보는 상태를 착수 전에 경고) |

## 개발 스크립트 (`scripts/`)

빌드·설치·테스트·의존 조회는 `scripts/dev.py` 한 진입점으로 합니다. 태스크 이름과 모듈 목록을 손으로 조립하지 않고
`settings.gradle.kts`와 build 파일에서 읽습니다. Gradle 은 한 번에 하나만 돌리고 워커 수도 제한합니다.

| 명령 | 하는 일 |
|------|--------|
| `dev.py build/install <앱>` | flavor·variant에 맞는 태스크로 빌드·설치, 끝나면 build 디렉터리 정리 |
| `dev.py test <앱\|모듈>` | 앱 하나의 전 모듈 또는 모듈 하나의 유닛 테스트 |
| `dev.py test-changed` | 바뀐 모듈과 역의존 모듈만 테스트 |
| `dev.py screenshot verify/record <앱\|모듈>` | 화면 스크린샷 회귀 검증, 기준 이미지 갱신 |
| `dev.py modules` · `deps` · `rdeps` · `apps-using` | 모듈 목록, 의존·역의존, 모듈을 전이적으로 쓰는 앱 조회 |
| `dev.py unused` | 쓰는 앱이 없는(또는 N개 이하인) shared 모듈 |
| `dev.py lint <앱>` | minSdk 하위 호환 게이트 lint, 실패 시 오류 요약 |
| `dev.py detekt <대상>` | Detekt(report-only) 실행 |
| `dev.py wire <앱> <모듈>` | 모듈을 앱 build 파일·문서·딥링크·탭에 배선 |
| `dev.py cert <앱>` | APK·설치본 서명 인증서 지문 확인 (빌드하지 않음) |
| `dev.py check <앱>` | 빌드 전 정적 검사 (앱 함정, 계층 import, 하드코딩 문자열, 문서 규약) |
| `dev.py predeploy <앱>` | CI 배포 잡의 테스트 단계와 같은 Gradle 태스크(유닛 테스트 + 배포 flavor lint)를 로컬에서 먼저 실행 |
| `dev.py verify <앱>` | 변경분 테스트·빌드·predeploy·정적 검사를 한 번에 돌리고 앞 단계가 실패해도 끝까지 보고 |
| `dev.py smoke` | 앱 생성기 스모크. 임시 앱을 만들어 검증하고 지운 뒤 작업 트리가 그대로인지 대조 |
| `dev.py map <경로>` | 모듈의 선언만 줄 번호와 함께 압축한 코드 지도 |
| `dev.py mutation <모듈>` | 변이 테스트(PIT) 수동 시범. 게이트가 아님 |
| `dev.py install-hooks` | 저장소의 git 훅(pre-push) 켜기 |
| `dev.py sign <모듈>` · `clean` | 모듈 문서 서명 날짜 갱신, 모든 build 디렉터리 삭제 |

pre-push 훅은 push 하는 커밋의 변경 영향 유닛 테스트를 별도 워크트리에서 돌리고, 실패하면 push 를 막습니다.
워킹트리의 미커밋 변경이 결과에 섞이지 않게 하려는 것입니다. 빌드 설정 변경이나 영향 모듈이 아주 많은 변경은
로컬에서 전체 테스트를 한 번 통과시킨 표식이 있어야 지나갑니다.

### 스캐폴딩

- `create_module.py`: 계층별(shared-core, shared-feature, 우산, app-core, app-feature) 모듈 골격을 만듭니다.
  코드, 단위 테스트, `consumer-rules.pro`, `AGENTS.md`, 필수 `docs/`, `settings.gradle.kts` 등록, 모듈 인덱스 행까지 한 번에 생성합니다.
- `create_app.py`: dev/prod flavor 배선, 앱 셸, 문서 골격, 서버 계약 사본 골격, 테스트·Appium 하네스 디렉터리를 포함한 새 앱을 만듭니다.
  서버·웹 뼈대는 만들지 않고 각 저장소의 생성 명령을 안내하거나 호출합니다.
- `delete_module.py`, `delete_app.py`: `--dry-run`으로 대상을 확인한 뒤 되돌립니다.
- `move_module.py`: 배치 기준(토대는 core, 기능 완성품은 feature)에 맞춰 모듈 위치를 바꿉니다. 디렉터리를 이력과 함께 옮기고
  `settings.gradle.kts`·모듈 인덱스·소비처 build 파일·import·문서 경로를 함께 고칩니다. 과거 기록 문서와 계층 예시로 경로를 쓰는 Guard 테스트는 건드리지 않고,
  feature 를 의존하는 모듈을 core 로 옮기려 하면 거부합니다. 역시 `--dry-run`으로 먼저 확인합니다.
- `--verify`는 새 모듈이 문서 검사기와 Gradle 단위 테스트(앱은 빌드 포함)를 통과하는지 확인합니다.
- Firebase 프로젝트·앱 등록·설정 파일·Crashlytics 연동은 앱 생성과 분리해 사람이 터미널에서 별도 스크립트로 붙입니다.
  앱 생성은 되돌릴 수 있어야 하고, 되돌릴 수 없는 클라우드 자원은 사람이 계정을 확인한 뒤 만들게 하려는 것입니다.
  모든 단계는 이미 되어 있으면 건너뛰어 중간에 실패해도 다시 실행하면 이어집니다. App Check 등록도 같은 방식의 스크립트로 합니다.
- 앱별 Firebase 환경 정책(dev 전용 프로젝트를 따로 두는지, 한 프로젝트를 공유하고 FCM 토픽 접미사로 가르는지)은 한 표에 두고
  생성기와 검사기가 함께 읽습니다.

스캐폴더와 셸 스크립트는 앱 이름이나 namespace prefix를 상수로 적지 않고 설정에서 조회합니다.
루트 스크립트는 표준 라이브러리만 사용하고, 서드파티 의존은 Appium 러너의 requirements에만 둡니다.

### 배포

- 서버·웹 배포는 별도 저장소에서 합니다([백엔드와 웹](backend-and-web.md)).
- App Distribution 배포 스크립트: 앱·환경·빌드 타입을 지정하는 대화형 또는 인자 방식
- Jenkins 원격 호출 스크립트: 로컬에서 빌드하지 않고 CI 서버에 위임. 파이프라인 정의는 별도 저장소에 있습니다.
- 운영에 나가는 스크립트(Jenkins 호출, Firebase 설정, 공개 문서 push)는 공용 확인 단계를 거칩니다.
  터미널이 아니면 멈추고, 대상 경로에 미커밋 변경이 있으면 멈추고, 사람이 직접 `yes` 를 쳐야 진행합니다.
  검증용 호출이 운영 푸시를 보낸 일과 운영 함수가 어느 커밋과도 맞지 않던 일에서 나왔습니다.

## 출시 절차 자동화

앱을 하나씩 출시하면서 같은 실수가 반복돼, 사람이 기억하던 체크리스트를 검사기로 옮겼습니다.

| 도구 | 하는 일 |
|------|--------|
| 앱 표준 검사 | 앱이 갖춰야 하는데 빠진 것(공용 셸·테마·브랜드 표기·설정 화면·약관·서버 계약·UI 일관성 등 90여 항목)을 표준 정의와 대조해 격차로 보고. 사람용 문서는 기계용 정의에서 생성 |
| 출시 원장 | 앱 생성부터 시안 확정, 개발 배포, 스토어 등록, 프로덕션 공개까지 단계를 실측해 완료·미완·검수 대기로 판정하고 다음에 할 단계를 냄. 코드에서 읽을 수 있는 값은 원장에 다시 적지 않고, 콘솔 작업은 수행 기록과 2차 검수 기록이 모두 있어야 완료 |
| 앱 함정 검사 | 단위 테스트는 가짜 객체로 통과했지만 실제 배선이 끊긴 결함 유형(리뷰 약 200건에서 출발해 60여 규칙)을 정적 규칙으로 빌드 전에 차단. 규칙마다 양성·음성 픽스처가 없으면 자체 테스트가 실패 |
| 시안 대조 | 디자인 시안의 실측값과 실기기 UI 덤프를 요소별로 비교해 dp 차이 표를 만들고, 배포 전 관문의 근거로 사용 |
| E2E 범위 계산 | 마지막 전체 E2E 통과 이후 바뀐 경로만 보고 돌릴 시나리오를 고름. 화면 모듈 변경은 그 화면 태그 시나리오, 문구 변경은 그 문구를 단언하는 시나리오, 네비게이션·DI·매니페스트·shared 같은 넓은 변경은 전체 실행 |
| 쇼케이스 대조 | 앱 소개 사이트·포트폴리오의 앱 상태·버전이 출시 원장·빌드 파일과 어긋나는지 검사 |

출시 원장에는 실제 출시에서 늦게 드러난 문제가 단계로 쌓였습니다. 시안과 다른 화면이 내부 테스트에 올라간 뒤 시안 대조 단계가,
버튼 하나가 제목 줄을 늘려 아래가 밀린 뒤 레이아웃 안정성 단계가 더해졌습니다. 심사 제출 같은 되돌릴 수 없는 단계는 사람 몫으로 남깁니다.

스토어 스크린샷은 앱별 `core:demo-seed` 가 debug 빌드에서만 촬영용 데이터를 넣고, 같은 화면을 매번 같은 상태로 다시 찍을 수 있게 합니다.

## 테스트 인프라

### 유닛 테스트

- 화면 상태별 스크린샷 테스트는 `convention.screenshot`(Roborazzi + Robolectric)으로 JVM 에서 돌립니다.
  기준 이미지를 저장소에 커밋하고, verify 는 바뀐 픽셀 비율이 허용 오차를 넘으면 실패합니다. 광고가 있는 화면은 광고 있음·없음 두 장을 남깁니다.
- 모든 앱의 테스트는 `:apps:<앱>:testDebugUnitTest` 집합 태스크 경로를 탑니다.
- 앱 단위 러너(`apps/<앱>/script/run-unit-tests.sh`)는 `src/test`가 있는 하위 모듈을 찾아 하드코딩 없이 실행합니다.
- `collect-test-results.sh`는 전체 테스트를 돌려 HTML 리포트, Jenkins 이메일 본문용 표, JUnit XML, properties 파일로 집계합니다.
- 변경분 테스트는 바뀐 파일을 모듈로 환산하고 역의존 전이 폐포까지 대상으로 삼습니다. 빌드 설정이 바뀌면 전체 테스트를 권합니다.
- 커버리지는 `convention.kover` 가 Lunar·Lottomate 와 shared 모듈에서 측정하고, 앱 단위 합산 값을 기준선과 비교하는 래칫 검사가 판정합니다.
  기준선은 올라갈 때만 갱신합니다.
- AirTalk·Sogon 은 서버 저장소 체크아웃을 지정하면 유닛 테스트가 계약 사본과 정본의 동일성을 확인합니다. 지정하지 않으면 건너뜁니다.
- 테스트 대상 모듈을 성격별(계산·보안, SDK 위임 브릿지, 상태전이·매핑, 딥링크 핸들러)로 나누고,
  순수 UI·DI 계약 모듈은 테스트를 생략하는 분류 기준을 문서로 고정했습니다.

### Appium E2E 하네스

화면 흐름을 testTag 기반으로 검증하는 자체 구현 러너(`scripts/appium_runner`)입니다.
외부 저장소 의존 없이 Android 전용, Hilt, Compose native 화면이라는 전제로 범위를 줄였습니다.

- **testTag 컨벤션**: 별도 TestTags 파일을 만들지 않고, 태그 상수를 그 화면 파일 안에 둡니다. 동적 목록 항목은 태그에 항목 id 를 붙여 구분합니다.
- **`testTagsAsResourceId`**: Appium(UiAutomator2)이 Compose testTag를 resource-id로 읽도록 앱 최상위 Composable에 한 번만 설정합니다.
- **`test-tags.yaml`**: 소스의 태그 상수를 정적 스캔해 앱별로 자동 생성합니다. 직접 수정하지 않고, 재생성을 빠뜨리면 앱 함정 검사가 드리프트로 잡습니다.
- **시나리오 YAML**: 앱별 `appiumTest/scenarios`에 두고, 30여 개 액션 중 native Compose에 필요한 서브셋을 지원합니다.
  요소 탐색은 resourceId 우선 경로와 xpath 경로로 나뉩니다. 대부분의 앱은 스모크 시나리오 하나이고 AirTalk 가 가장 많습니다.
- **기기 선택**: 기본은 로컬 에뮬레이터이고 실기기는 파라미터로 opt-in합니다.
- **자동 배선**: `create_app.py`가 새 앱에 실행 스크립트와 스모크 시나리오를 함께 만듭니다.
  실행 스크립트는 본문을 이중 관리하지 않고 기존 앱의 것을 복제해 이름만 치환합니다.
- 일괄 실행 스크립트는 기본이 안내이고 `--run`을 붙여야 실제로 실행합니다.
- CI 연동은 범위 밖으로 두었습니다. 에뮬레이터 부팅과 설치에 시간이 걸려 로컬에서 수동으로 돌립니다.

## 문서 체계

### 모듈 문서 계약

모든 모듈은 `AGENTS.md`(얇은 인덱스)와 `docs/`(상세)를 가집니다. 모듈은 저장소 루트를 뺀 `AGENTS.md` 보유 디렉터리 전부이며
Gradle 모듈, 우산 디렉터리, 비 Gradle(scripts 등)을 모두 포함합니다.

- `AGENTS.md`는 네 절만 허용합니다: 모듈 정보, 반드시 지킬 것(최대 8개), 의존성, 문서 인덱스. 분량 상한을 두어 매번 읽어도 부담이 없게 합니다.
- 상세 문서는 범주마다 개별 파일입니다: 구조, 유의사항, 히스토리, 에러 코드, 비즈니스 로직, 트러블슈팅, 공개 계약 등.
- 구조·실행·히스토리 문서는 코드와 이력에서 뽑아 생성하고 손으로 고치지 않습니다. 판단이 필요한 문서만 사람이 씁니다.
- 같은 문장을 여러 문서에 복제하지 않습니다. 예를 들어 유의사항 문서는 규칙 문장을 옮기지 않고 이유와 위반 시 증상을 적습니다.
- 문서마다 프론트매터에 작성자 서명을 적고, 재검증 없이 검증일을 갱신하지 않습니다.
- 저장소에 `CLAUDE.md`를 두지 않습니다. 있으면 그 경로의 `AGENTS.md` 자동 로드가 꺼지기 때문입니다.

판정은 세 검사 스크립트(문서 계약 검사, 컨텍스트 드리프트 검사, 문서 심볼 검사)가 합니다.
문서 계약 검사는 축별 건수로 판정하고 baseline 이나 무력화 스위치를 두지 않습니다. 새 축을 처음부터 부채로 넣으면 아무것도 막지 못하기 때문입니다.
문서 심볼 검사는 사람이 쓰는 문서가 언급한 심볼과 링크가 코드에 실제로 있는지 대조해, 재생성되지 않는 문서가 조용히 낡는 것을 잡습니다.
규약을 바꾸면 스캐폴더의 문서 템플릿도 같은 변경에서 고쳐, 새로 만든 모듈이 처음부터 검사를 통과하게 합니다.

### 공개 문서 동기화

비공개 모노레포와 이 공개 문서 저장소는 Git Submodule로 연결됩니다.
공개 대상은 개요와 구조 문서뿐이고, 시크릿 관리 문서, 키·토큰, 서비스 계정, 상세 구현 코드는 공개하지 않습니다.
공개 저장소 문서를 갱신한 뒤 메인 저장소가 submodule 참조를 갱신하는 순서로 반영합니다.

## 코딩 규약 요약

- 버전은 Version Catalog만 사용하고 하드코딩하지 않습니다.
- 모든 `@Composable` UI 함수에 `@Preview`를 붙이되, Hilt 화면 진입점은 본문을 `Content`로 분리해 그쪽에 붙입니다.
- 사용자에게 보이는 문구는 `strings.xml`과 `stringResource()`를 씁니다.
- 시각은 `TimeProvider`를 주입합니다.
- 공용 초기화(Crashlytics, AdMob 등)는 모듈이 `AppStartupTask`로 기여하고 앱 Application은 `StartupApplication`을 상속합니다.
- core·feature 모듈은 실패를 삼키지 않고 원인을 담아 전파하며, 보고는 경계(ViewModel·Worker 등)에서만 합니다.
- 커밋 메시지의 타입과 범위는 영문(feat, fix, refactor, docs, build, test, perf, chore), 제목과 본문은 한글입니다.
