<div align="center">

# 재고 견본 · Inventory

**아직 쓰는 앱이 없는 공용 모듈을 한 앱에 엮어, 앱에 합쳐진 상태를 빌드마다 확인하는 견본 앱**

![Status](https://img.shields.io/badge/status-sample%20%C2%B7%20not%20released-lightgrey)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![Hilt](https://img.shields.io/badge/Hilt-2.56.2-34a853)
![Shared modules](https://img.shields.io/badge/shared%20modules-15-555555)
![Public SDK](https://img.shields.io/badge/public%20SDK-2-555555)

[목적](#목적) · [왜 만들었나](#왜-만들었나) · [붙은 공용 모듈](#붙은-공용-모듈) · [검증 방식](#검증-방식) · [구조](#구조) · [변경 이력](#변경-이력) · [shared core](../../shared/core.md) · [shared feature](../../shared/feature.md)

</div>

---

## 목적

사용자용 앱이 아니라 공용 모듈을 검증하려고 둔 견본 앱입니다. 아직 채택한 앱이 없는 공용 모듈("재고")을 한 앱에 전부 엮어, 실제 앱에 붙었을 때 컴파일과 Hilt 그래프가 닫히는지 빌드마다 확인합니다.

스토어에 올리지 않으므로 Google Play 링크가 없습니다.

| | |
|---|---|
| **패키지** | `com.plumt.inventory` |
| **앱 이름** | 재고 견본 (dev 빌드는 "재고 견본 DEV") |
| **상태** | 출시하지 않는 견본. Play 업로드 플러그인을 붙이지 않고, 비출시 앱에 업로드 플러그인이 없는지 테스트가 확인 |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **플레이버** | `dev` · `prod` (규약 플러그인이 만든다) |
| **화면 구성** | 홈 1개(재고 목록과 확인 결과), 여기서 화면이 있는 모듈 3개(코치마크·온보딩·앱 잠금 SDK)로 이동 |
| **모듈** | 4개 (앱 조립 1 · core 2 · feature 1) |
| **붙은 공용 모듈** | 15개 (재고 6 · 채택됨 9) + 공개 SDK 2개 (리뷰 요청 · 앱 잠금) |

## 왜 만들었나

공용 모듈은 단위 테스트만으로는 앱에 합쳐졌을 때의 상태를 알 수 없습니다. Hilt 는 주입 요청이 닿는 바인딩만 검증하므로, 아무 앱도 쓰지 않는 모듈은 바인딩이 빠지거나 공개 API 가 바뀌어도 아무도 모릅니다.

쓰는 앱이 생길 때 처음 깨지는 일을 막으려고, 재고 전부를 상시 조립하는 앱을 따로 두었습니다.

## 붙은 공용 모듈

견본 앱에 붙은 공용 모듈은 15개입니다. 이 가운데 6개는 여전히 재고(채택 앱 0개)이고, 9개는 견본 앱에 붙은 뒤 실제 앱이 쓰기 시작했습니다. 공용 모듈에서 공개 SDK 로 옮겨 간 리뷰 요청([sdk-kotlin-growth](https://github.com/plumt/sdk-kotlin-growth) 의 `review`)과 앱 잠금([sdk-kotlin-lock](https://github.com/plumt/sdk-kotlin-lock) 의 `lock`·`lock-compose`)은 같은 탐침에 남겨 두고 확인합니다.

| 모듈 | 역할 | 검증 | 상태 | 채택 앱 |
|---|---|---|---|---|
| `core:common:analytics` | 분석 | 주입·호출 | **재고** | - |
| `core:common:backup` | 백업 | 주입·호출 | **재고** | - |
| `core:common:threshold-alert` | 임계값 알림 | 호출 | **재고** | - |
| `feature:app-update:security-root` | 루팅 검사 | 주입 | **재고** | - |
| `core:common:coachmark` | 코치마크 | 주입·화면 | **재고** | - |
| `feature:onboarding` | 온보딩 | 주입·화면 | **재고** | - |
| `core:common:calendar` | 캘린더 | 주입·호출 | 채택됨 | [Sogon](../sogon/README.md) |
| `core:common:search` | 검색 | 주입·호출 | 채택됨 | [Sogon](../sogon/README.md) |
| `core:common:theme-mode` | 테마 모드 | 주입·호출 | 채택됨 | [Sogon](../sogon/README.md) |
| `core:common:period-stats` | 기간 통계 | 호출 | 채택됨 | [Lottomate](../lottomate/README.md) · [Sogon](../sogon/README.md) |
| `core:common:recurrence` | 반복 일정 | 호출 | 채택됨 | [Diding](../diding/README.md) · [Lottomate](../lottomate/README.md) · [Moduta](../moduta/README.md) |
| `core:common:service-day` | 운행일(영업일) 달력 | 호출 | 채택됨 | [Moduta](../moduta/README.md) |
| `core:common:transaction` | 트랜잭션 | 호출 | 채택됨 | [AirTalk](../airtalk/README.md) · [Lottomate](../lottomate/README.md) |
| `core:common:backoff` | 재시도 간격 | 호출 | 채택됨 | [AirTalk](../airtalk/README.md) · [Fxrate](../fxrate/README.md) |
| `core:common:ttl-cache` | TTL 캐시 | 주입·호출 | 채택됨 | [AirTalk](../airtalk/README.md) · [Lottomate](../lottomate/README.md) |
| `net.plumt.growth:review` (공개 SDK) | 리뷰 요청 | 주입·호출 | SDK · 채택 앱 없음 | - |
| `net.plumt.lock:lock` · `lock-compose` (공개 SDK) | 앱 잠금 상태·해제 화면 | 주입·호출·화면 | SDK · 채택됨 | [Sogon](../sogon/README.md) |

> [!NOTE]
> 채택 수는 견본 앱을 빼고 셉니다. 그래서 견본 앱이 붙여도 재고는 재고로 남습니다. 실제 앱이 쓰기 시작해 재고에서 빠진 모듈은 탐침에 남겨 둬도 되고, 검사 스크립트는 정보로만 알립니다.

## 검증 방식

모듈마다 세 방식 중 맞는 것을 씁니다.

| 방식 | 드러내는 것 |
|---|---|
| **주입** | Application 이 받는 탐침(`InventoryAssemblyProbe`)이 모듈의 공개 타입을 실제로 요청해, 바인딩 누락을 Hilt 컴파일 오류로 |
| **호출** | Hilt 가 없는 순수 모듈의 공개 API 를 불러, 시그니처 변경을 컴파일 오류로 |
| **화면** | 화면이 있는 모듈을 route 로 연결해, 내비게이션 연결을 컴파일로 |

```mermaid
flowchart TD
    stock["채택 앱 0개 공용 모듈<br/>(재고)"]
    wire["세 곳에 한 줄씩<br/>앱 의존 · assembly 의존 · 탐침 항목"]
    checker["검사 스크립트<br/>재고 목록과 세 곳 대조"]
    fail["실패<br/>모듈 이름과 빠진 곳 표시"]
    compile["견본 앱 컴파일"]
    chkinject["주입<br/>바인딩 누락은 Hilt 컴파일 오류"]
    chkinvoke["호출<br/>공개 API 시그니처 변경은 컴파일 오류"]
    chkscreen["화면<br/>route 연결을 컴파일로 확인"]
    adopted["실제 앱이 쓰기 시작"]

    stock --> wire --> checker
    checker -->|"빠진 곳 있음"| fail
    checker -->|"모두 연결"| compile
    compile --> chkinject & chkinvoke & chkscreen
    stock -. 채택되면 재고에서 빠짐 .-> adopted
    adopted -. 탐침에 남아도 정보로만 알림 .-> checker
```

새 재고 모듈은 앱 의존·assembly 의존·탐침 항목 세 곳에 한 줄씩 붙입니다. 검사 스크립트가 재고 목록과 세 곳을 대조해, 빠진 모듈과 빠진 곳을 알리고 실패합니다. 화면이 있는 모듈은 route 와 홈의 목적지도 함께 더합니다.

## 구조

```mermaid
flowchart TD
    app[":apps:inventory<br/>앱 조립 · Application 이 탐침 주입"]
    home["feature:home<br/>재고 목록 · 확인 결과 · 모듈 화면 route"]
    assembly["core:assembly<br/>탐침 · 순수 API 호출 · 앱 쪽 바인딩"]
    seed["core:demo-seed<br/>촬영용 데이터 (debug 전용)"]
    modules["공용 모듈 15개 + 공개 SDK 2개<br/>재고 6 · 채택됨 9"]
    base["shared 기반 + 딥링크 SDK<br/>앱 셸 · 내비게이션 · 디자인 시스템"]

    app --> home & assembly
    app -. debugImplementation .-> seed
    home --> assembly
    app --> modules
    assembly --> modules
    app --> base
```

- 재고 모듈이 앱에 요구하는 바인딩은 `core:assembly` 한 곳에 모읍니다. 앱 `di/` 에 흩지 않습니다.
- `MainActivity` 는 `FragmentActivity` 계열 딥링크 호스트를 상속합니다. 앱 잠금 SDK 의 생체 인증이 그 타입을 요구합니다.
- 앱 잠금 SDK 는 DI 프레임워크에 의존하지 않아, `AppLock` 인스턴스는 `core:assembly` 의 Hilt 모듈이 하나 만들어 겁니다.
- Firebase·App Check·광고·스토어 자산·서버 계약은 붙이지 않습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 디자인 시스템 |
| 구조 | 멀티모듈, Hilt, Navigation Compose, 공용 앱 셸(딥링크 호스트), 공개 SDK [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) (딥링크 검증) |
| 검증 | Hilt 주입 탐침, 순수 API 호출 검사, 재고 대조 스크립트 |
| 품질 | 단위 테스트(ViewModel·순수 API 호출·DI 모듈·촬영 데이터), Appium E2E 스모크(콜드 스타트 후 홈 진입) |
| 붙이지 않는 것 | Firebase, App Check, 광고, 스토어 자산, 서버 계약 |

## 변경 이력

<details>
<summary>시기별 변경 6건 펼치기</summary>

| 시기 | 변경 | 이유 |
|---|---|---|
| 2026-12 | 공용 잠금 모듈 3개를 앱 잠금 SDK 로, 리뷰 요청 모듈을 성장 SDK 의 리뷰 요청으로 바꿨습니다. 붙은 공용 모듈이 19개에서 15개가 됐고, 두 SDK 는 탐침에 남겨 같은 방식으로 확인합니다. 코치마크 모듈은 `shared:core:common` 으로 옮겨졌습니다 | 공용 모듈을 공개 SDK 로 옮기면서 원래 모듈을 지웠습니다 |
| 2026-12 | 저장소 안의 소셜 로그인 모듈 사본 5개를 지우고 견본 앱에서 뗐습니다. 붙은 공용 모듈이 24개에서 19개가 됐습니다 | 그 사본의 유일한 소비처가 견본 앱 탐침이었습니다. AirTalk·Sogon 은 이미 공개 소셜 로그인 SDK 를 직접 씁니다. 소셜 로그인 SDK 는 견본 앱에 붙이지 않습니다 |
| 2026-12 | 시스템 스플래시를 바탕색만 보이게 하고 창 바탕을 앱 바탕과 맞췄습니다 | Fxrate·Diding·Moduta 와 같은 수정 |
| 2026-11 | 새로 만든 공용 모듈 6개(운행일·반복 일정·트랜잭션·재시도 간격·TTL 캐시·기간 통계)를 붙여 18개에서 24개로 늘렸습니다 | 기존 앱을 옮기기 전에 앱에 합쳐진 상태부터 확인했습니다 |
| 2026-11 | Play 업로드를 막았습니다 | 비출시 앱이 업로드 대상에 섞이지 않게 테스트가 막습니다 |
| 2026-11 | 견본 앱을 만들었습니다 | [왜 만들었나](#왜-만들었나) |

</details>
