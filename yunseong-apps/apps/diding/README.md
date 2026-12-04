<div align="center">

# 던잇 · DONE!T

**반복 할 일을 오늘 목록에서 체크하고, 정해진 시각에 알림을 받는 할 일 앱**

![Version](https://img.shields.io/badge/version-1.0.0-4caf50)
![Status](https://img.shields.io/badge/status-in%20development-orange)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![Room](https://img.shields.io/badge/Room-SQLCipher-5c6bc0)
![Alarm](https://img.shields.io/badge/AlarmManager-exact%20alarm-607d8b)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [기술 스택](#기술-스택) · [아키텍처](architecture.md) · [기능 상세](features.md)

</div>

---

## 소개

던잇은 매일·매주·매월 반복되는 할 일을 등록해 두고, 오늘 해당하는 것만 골라 체크하는 앱입니다.
할 일마다 알림 시각을 정하면 그 시각에 정확 알람으로 알려 주고, 월 달력에서 날짜별 수행률을 색으로 돌아볼 수 있습니다.

할 일 데이터는 서버 없이 기기 안 암호화 DB 에만 저장됩니다. 앱 안에 Room·Hilt·Compose 를 모르는 순수 도메인 모듈(`core:domain`)을 따로 두어 반복 판정과 달성률 계산을 한 곳에 모았습니다.

> [!NOTE]
> 아직 스토어에 출시하지 않은 개발 중인 앱입니다. 공개 스토어 링크와 변경 이력은 없습니다.

| | |
|---|---|
| **패키지** | `com.plumt.diding` (dev 플레이버는 `.dev` 접미사) |
| **코드 이름** | `diding` (Gradle 경로 `:apps:diding`). 앱 이름은 던잇(DONE!T), 이전 이름은 디딩 |
| **현재 버전·상태** | 1.0.0 (1) · 미출시, 개발 중 |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 시작 화면 + 하단 탭 4개 (오늘 · 관리 · 캘린더 · 설정) |
| **모듈** | 10개 (앱 조립 1 · core 4 · feature 5) |

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **오늘** | 오늘 해당하는 할 일 목록과 진행 카드, 완료 토글. 자정이 지나면 목록이 새 날짜로 바뀐다 |
| **관리** | 반복 할 일 추가·수정·보관(바텀시트). 매일 / 매주(요일 선택) / 매월(일자 선택) 반복과 할 일별 알림 시각 |
| **캘린더** | 월별 달력에 날짜마다 할 일 수행률을 색으로 표시 |
| **설정** | 알림 마스터 스위치, 정확 알람 권한 안내, 앱 버전, 공지사항, 광고 제거, 문의, 처리방침·약관, 오픈소스 라이선스 |
| **알람** | 할 일별 정확 알람 예약, 발화 뒤 다음 알람 재예약, 재부팅·앱 교체 뒤 자동 복구 |
| **접근권한 안내** | 처음 설치했을 때(또는 안내 목록에 새 권한이 생겼을 때) 스플래시 다음에 알림·정확 알람 권한을 쓰는 이유를 한 번 보인다. 둘 다 선택 권한이다 |
| **딥링크** | 탭 네 개로 바로 이동 |

화면별 동작과 예외 처리는 [features.md](features.md) 에 있습니다.

## 기술 하이라이트

### 1. 꺼 둔 알림이 다시 울리지 않게: 판정을 스케줄러 한 곳으로

| 문제 | 해결 | 결과 |
|---|---|---|
| 알람 예약을 요청하는 경로가 여섯(앱 시작, 설정 토글, 할 일 저장, 보관, 발화 후, 부팅·앱 교체)인데 알림 마스터 스위치를 보는 곳은 둘뿐이었다. 부팅·앱 교체 재예약이 꺼 둔 알림을 되살리는 통로였다 | 스위치 판정을 스케줄러의 첫 단계로 옮겼다. 꺼져 있으면 그냥 돌아가지 않고 이미 예약된 알람을 거둔다. 발화 시점에도 보관·알림 여부를 다시 본다 | 어느 경로로 예약을 요청해도 같은 판정을 거친다. 앱 시작 코드에 있던 설정 키 사본도 지웠다 |

### 2. 반복 알람 대신 one-shot 재예약, 업데이트 뒤에도 알람이 남게

| 문제 | 해결 | 결과 |
|---|---|---|
| 매주·매월 규칙은 고정 간격이 아니라 반복 알람 API 로 표현할 수 없다. 또 리시버 클래스 경로가 예약된 알람의 신원이라, 리시버를 별도 모듈로 옮기자 기존 알람이 발화도 취소도 되지 않았다 | 할 일마다 다음 발화 시각에 one-shot 정확 알람을 걸고, 발화할 때마다 전체를 다시 건다. 재부팅에 더해 앱 교체 브로드캐스트에서도 재예약한다 | 같은 요청 코드라 여러 번 예약해도 할 일당 알람은 하나만 남는다. 업데이트 뒤 앱을 열지 않아도 새 리시버로 다시 걸린다 |

### 3. 반복 판정은 함수 하나: 목록·달력·알람이 같은 답

| 문제 | 해결 | 결과 |
|---|---|---|
| "오늘 해당하는가" 판정이 홈·캘린더 ViewModel 에 따로 복사돼 있었다. 매월 29~31일 규칙은 그 날이 없는 달에 알림만 오고 목록·달성률에서는 빠졌다 | 반복을 sealed 타입(`TodoRepeat`)으로 바꾸고 판정을 도메인 함수 하나로 모았다. 월간 판정은 알람의 말일 보정에 맞췄고, 판정 자체는 여러 앱이 쓰는 공용 `recurrence` 모듈로 옮겼다 | 홈 목록과 캘린더 수행률 분모가 같은 함수를 부른다. 공용 모듈로 바꿀 때 원래 구현과 같은 답을 내는지 패리티 테스트로 확인했다 |

### 4. 시작 시 재예약 예외가 앱을 죽이지 않게

| 문제 | 해결 | 결과 |
|---|---|---|
| 앱 시작 때 IO 스코프에서 부르는 알람 전체 재예약이 예외를 던지면 미처리 예외로 콜드 스타트가 끝났다 | 시작 스코프 문맥에 예외 처리기를 두고, 빠져나온 예외는 Crashlytics 로 보고한다. 발화 리시버도 알림 발송과 재예약을 따로 감싼다 | 재예약이 실패해도 앱은 뜨고, 알림 발송이 실패해도 다음 알람은 예약된다. 실패는 Crashlytics 보고로 확인한다 |

## 구조

```mermaid
flowchart TD
    app[":apps:diding<br/>앱 조립 · 셸 명세 · DI"]
    subgraph feature["feature 모듈 (화면)"]
        splash[splash]
        home[home]
        management[management]
        calendar[calendar]
        setting[setting]
    end
    alarm["core:alarm<br/>정확 알람 · 발화·재예약 리시버"]
    database["core:database<br/>암호화 Room · 저장소 구현"]
    domain["core:domain<br/>모델 · 저장소 계약 · 반복 판정"]
    shared["shared 모듈<br/>앱 셸 · recurrence · 알람 호환 · 광고 · Firebase"]
    sdk["공개 SDK<br/>net.plumt.permission"]

    app --> feature
    app --> alarm
    feature --> domain
    feature -. 알람 포트 .-> database
    alarm --> database
    database -->|"계약 구현"| domain
    domain --> shared
    alarm --> shared
    feature -. 권한 요청 .-> sdk
```

- 화면은 `core:domain` 의 계약만 봅니다. Room 은 `core:database` 안에 갇혀 있어 화면 쪽 컴파일 경로에 오르지 않습니다.
- 탭 화면은 각 feature 모듈이 Hilt 멀티바인딩으로 스스로 등록하고, 앱 모듈은 셸 명세와 탭 라벨·아이콘만 갖습니다.

모듈 경계, 알람 파이프라인, 데이터 규약, 빌드 구성, 설계 결정 기록은 [architecture.md](architecture.md) 에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 Paper 디자인 시스템, 밝은 종이 톤 고정 테마(accent 그린) |
| 구조 | 멀티모듈, 순수 도메인 모듈, Hilt, Navigation Compose, Kotlin Coroutines / Flow, 관리 화면 MVI |
| 데이터 | Room (공용 암호화 DB 팩토리, SQLCipher + Keystore), 기기 안 저장만 사용 |
| 알람·알림 | `AlarmManager` one-shot 정확 알람, 공용 정확 알람 호환 계층, 로컬 알림 |
| 권한 | 공개 SDK `net.plumt.permission` (알림·정확 알람) |
| Firebase | Crashlytics, Remote Config, App Check |
| 수익화 | AdMob 배너·관리 목록 네이티브·종료 팝업, Google Play 결제 (광고 제거) |
| 품질 | 모듈별 단위 테스트, Roborazzi 스크린샷(광고 있음/없음), 패리티 테스트, Appium E2E 스모크 |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | 모듈 경계, 셸·딥링크, 데이터·반복 규약, 알람 파이프라인, 빌드·보안, 의존 모듈, 설계 결정, 함정 |
| [features.md](features.md) | 화면별 동작, 알람, 테마, 테스트 |
