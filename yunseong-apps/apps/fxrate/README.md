<div align="center">

# 원레이트 · FxRate

**즐겨찾는 통화의 환율을 한눈에 보고, 금액을 바로 환산하는 환율 앱**

![Version](https://img.shields.io/badge/version-1.0.0-7c8cff)
![Status](https://img.shields.io/badge/status-in%20development-orange)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![Glance](https://img.shields.io/badge/Glance-App%20Widget-4285f4?logo=android&logoColor=white)
![Firestore](https://img.shields.io/badge/Firebase-Firestore-ffca28?logo=firebase&logoColor=black)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [아키텍처](architecture.md) · [기능 상세](features.md)

</div>

---

## 소개

원레이트는 통화별 환율을 기준 통화로 보여 주고, 금액 하나를 넣으면 목록 전체를 그 금액으로 환산해 계산기를 대신합니다.
환율이 정한 값을 넘거나 내려가면 알려 주는 알림 규칙을 관리하고, 즐겨찾는 통화의 환율을 홈 화면 위젯으로 띄웁니다.

앱은 외부 환율 API 를 직접 부르지 않습니다. 서버가 한 곳에서 환율을 받아 문서로 쓰고, 앱은 환율 화면이 보이는 동안만 그 문서를 구독해 기기 캐시에 담습니다. 화면과 위젯은 그 캐시만 읽습니다.

| | |
|---|---|
| **패키지** | `com.plumt.fxrate` |
| **현재 버전·상태** | 1.0.0 · 미출시(개발 중) |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 하단 탭 3개 (환율 · 알림 · 설정) + 홈 화면 위젯 |
| **모듈** | 10개 (앱 조립 1 · core 5 · feature 4) |

> [!NOTE]
> 아직 스토어에 내지 않은 앱입니다. 환율 문서 구독은 동작하고, 알림 규칙의 서버 반영과 푸시는 계획 단계라 규칙은 기기에만 쌓이고 "반영 대기"로 표시됩니다.

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **환율** | 기준 통화 환산, 금액 하나로 목록 전체 환산, 전일 대비 변동, 즐겨찾기 순서 편집, 통화 상세 시트 |
| **알림** | 임계값 알림 규칙 목록·추가·수정·삭제·켜고 끄기, 규칙마다 현재 값과 임계값까지 남은 거리 |
| **설정** | 기준 통화 변경, 공지사항, 출처·약관·처리방침·오픈소스 라이선스·문의·앱 버전, 광고 제거·구매 복원 |
| **스플래시** | 강제 업데이트 게이트. 버전을 확인하지 못하면(오프라인 새 실행 포함) 들어가지 않는다 |
| **홈 화면 위젯** | 즐겨찾기 순서대로 환율 몇 줄과 기준 통화, 시세 경과 시간 (Glance) |

화면별 동작과 예외 처리는 [features.md](features.md) 에 있습니다.

## 기술 하이라이트

### 1. 앱이 아니라 서버가 환율을 받는다

| 문제 | 해결 | 결과 |
|---|---|---|
| 앱이 외부 환율 API 를 직접 부르면 호출량이 사용자 수에 비례해 소스의 무료 쿼터를 금방 넘는다 | 서버 스케줄 한 곳이 소스를 폴링해 환율 문서를 쓰고, 앱은 그 문서만 구독한다. 주 소스가 막히면 공개 라이선스 폴백으로 넘어간다 | 사용자가 늘어도 외부 호출량은 그대로다. 앱에는 환율 API 호출 코드와 키가 없다 |

### 2. 구독 비용을 사용자 수에 묶지 않는다

| 문제 | 해결 | 결과 |
|---|---|---|
| 문서를 상시 구독하면 무료 read 한도를 사용자 35명이 다 쓴다. 시작 탭 ViewModel 은 백그라운드에서도 살아 있어 그 수명에 묶어도 안 보일 때 read 가 나간다 | 구독을 `core:remote` 로 떼어 환율 화면의 시작·정지에만 붙인다. 서버는 전 통화를 문서 하나에 담고, 화면 숫자가 바뀌지 않는 변화는 쓰지 않는다 | 화면을 보는 동안에만, 문서 하나 분량의 read 만 나간다 |

### 3. 환산 방향 실수를 API 모양으로 막는다

| 문제 | 해결 | 결과 |
|---|---|---|
| 교차 환산이 반대 방향으로 틀리면 예외 없이 숫자만 조용히 틀리고, 테스트도 한 방향으로 일관되면 통과해 버린다 | `CrossRateCalculator` 가 `1 X = N Q` 한 방향만 표현하게 하고, 원본 기준 통화는 인자로 받는다. Android 의존 없는 모듈에 두어 JVM 유닛 테스트로 검증한다 | 화면과 위젯이 같은 `RateBoard` 로 환산·변동량·줄 고르기를 하므로 둘의 숫자가 어긋나지 않는다 |

### 4. 변동 화살표가 실제 추세와 반대로 나오지 않게

| 문제 | 해결 | 결과 |
|---|---|---|
| "직전 값" 대비 변동은 서버가 자주 쓰면 몇 분짜리 변동이 되고, 통화마다 마지막 변경 시각이 달라 교차 환산 화살표가 추세와 반대로 나올 수 있다 | 변동 기준점을 서버가 준 전일 종가로 둔다. 기준점이 없는 통화만 기기가 직전 값을 두고, 값이 달라졌을 때만 옮긴다 | 모든 통화가 같은 "전일 대비" 기준으로 변동을 보인다 |

## 구조

```mermaid
flowchart TD
    app[":apps:fxrate<br/>앱 조립 · 내비게이션 · 딥링크 · DI"]
    subgraph feature["feature 모듈 (화면)"]
        rates[rates]
        alerts[alerts]
        settings[settings]
        splash[splash]
    end
    subgraph core["core 모듈"]
        common["common<br/>환산 · 환율판 · 통화 카탈로그"]
        database["database<br/>Room 캐시 · 즐겨찾기 · 알림 규칙"]
        remote["remote<br/>서버 문서 구독"]
        widget["widget<br/>Glance 위젯"]
    end
    shared["shared 모듈<br/>앱 셸 · Paper 디자인 시스템 · 광고 · Firebase"]
    server["서버 환율 문서<br/>Firestore"]

    app --> feature
    app --> core
    feature --> core
    core --> shared
    remote -. 구독 .-> server
```

- 앱 모듈은 진입점·내비게이션·딥링크·포트 바인딩만 갖습니다. 환율 도메인은 이 앱 전용이라 shared 가 아니라 앱 하위 core 모듈에 둡니다.
- feature 모듈끼리는 의존하지 않습니다. 환율 화면에서 알림 탭으로 통화쌍을 넘기는 이동도 효과로 올라와 앱 모듈이 처리합니다.
- 위젯이 core 모듈이라 화면과 위젯이 함께 쓰는 로직은 `core:common` 에 둡니다.

모듈 경계, 데이터 흐름, 서버 설계, 빌드 구성, 설계 결정 기록은 [architecture.md](architecture.md) 에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 Paper 디자인 시스템(시스템 다크 설정을 따르지 않음) |
| 구조 | 멀티모듈, Hilt, Navigation Compose, Kotlin Coroutines / Flow |
| 데이터 | Room (환율 캐시·즐겨찾기·알림 규칙), DataStore (기준 통화) |
| 위젯 | Jetpack Glance |
| Firebase | Firestore (환율 문서 구독), Crashlytics, Remote Config, App Check |
| 수익화 | AdMob, Google Play 결제 (광고 제거) |
| 품질 | JVM 유닛 테스트, Robolectric UI 테스트, 광고 있음/없음 스크린샷 테스트 |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | 모듈 경계, 데이터 흐름, 환산·저장소·앱 조립 설계, 서버, 빌드·보안, 의존 모듈, 설계 결정 |
| [features.md](features.md) | 화면·위젯별 동작, 예외 처리, 개발용 데이터 |
