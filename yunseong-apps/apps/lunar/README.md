<div align="center">

# 루나 · Lunar

**오늘 밤 달의 모습과 다가오는 달 이벤트를 한 화면에서 보는 달 위상 앱**

<a href="https://play.google.com/store/apps/details?id=com.plumt.lunar"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/ko_badge_web_generic.png" height="72" alt="Google Play 에서 받기"></a>

![Version](https://img.shields.io/badge/version-1.3.10-7c8cff)
![Status](https://img.shields.io/badge/status-released-2ea44f)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [스크린샷](#스크린샷) · [아키텍처](architecture.md) · [기능 상세](features.md) · [릴리스 노트](release-notes.md)

</div>

---

## 소개

루나는 오늘의 달 위상, 음력 일자, 달이 얼마나 밝은지, 다음 보름달까지 남은 시간을 한 장의 대시보드로 보여 줍니다.
슈퍼문·블루문 같은 특별한 달을 미리 알려 주고, 사는 곳의 월출·월몰과 하늘 상태로 오늘 밤 달을 볼 수 있을지도 알려 줍니다.

달 계산은 서버 없이 기기에서 천문 알고리즘으로 합니다. 그래서 오프라인에서도 위상이 바로 나오고, 날짜와 시각은 몇 분 오차 안에서 맞습니다.

| | |
|---|---|
| **패키지** | `com.plumt.lunar` |
| **현재 버전** | 1.3.10 (2026-11-24 출시) · [변경 이력](release-notes.md) |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 하단 탭 5개 (홈 · 달력 · 달 탐구 · 이달의 하늘 · 설정) |
| **모듈** | 10개 (앱 조립 1 · core 2 · feature 7) |

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **홈** | 오늘의 달(사진 위에 위상 그림자), 조도, 음력 일자, 보름달까지 남은 시간, 다가오는 위상 타임라인, 월출·월몰과 "달 보기" 날씨 |
| **달력** | 월별 격자·목록, 날짜별 위상과 삭망 시각, 블루문 표시 |
| **달 탐구** | 그 해의 슈퍼문·미니문·블루문을 시간순으로 |
| **이달의 하늘** | 한국천문연구원 월별 천문현상 해설과 일정, 용어를 누르면 위키백과 요약 |
| **알림** | 새 달·보름달, 슈퍼문·미니문·블루문 알림을 두 갈래로 골라 받기, 알림함 |
| **설정** | 알림 토글, 광고 제거 구매·복원, 공지·약관·처리방침·문의·오픈소스 라이선스 |

화면별 동작과 예외 처리는 [features.md](features.md) 에 있습니다.

## 기술 하이라이트

### 1. 공공 API 를 버리고 기기 안 계산으로: 오차 하루 → 2~3분

| 문제 | 해결 | 결과 |
|---|---|---|
| 공공데이터 API 는 하루 한 번 월령만 줘서, 삭망을 보간하면 날짜가 최대 1일, 시각이 최대 3시간 어긋났다 | Meeus 천문 알고리즘 하나로 일원화하고, 계산은 직접 만든 공개 SDK [sdk-kotlin-astro](https://github.com/plumt/sdk-kotlin-astro) 로 분리 | 오차 2~3분, 네트워크 없이 즉시 표시. 홈·달력·하늘이 같은 값을 쓰는지 테스트로 고정 |

### 2. 앱에서 API 키를 없앴다

| 문제 | 해결 | 결과 |
|---|---|---|
| 천문현상·날씨 API 키가 APK 안에 있어 추출할 수 있었다 | 서버 프록시가 키를 붙이고, 앱은 Firebase App Check 토큰으로 정상 앱임만 증명 | 앱 바이너리에 공공데이터 키가 없다. 남은 설정값도 빌드 때 암호화해 NDK 라이브러리로 넣는다 |

### 3. 스플래시의 달이 홈의 달 자리로 날아가는 전환

| 문제 | 해결 | 결과 |
|---|---|---|
| 상태바 높이·글자 배율·화면 폭이 기기마다 달라 고정 좌표로는 끝 프레임이 홈과 어긋난다 | 두 화면이 실제 측정한 위치만 읽고, 홈이 다 그려진 뒤에만 시작. 500ms 안에 준비가 안 되면 페이드로 대신 | 어느 기기에서도 이음매 없이 이어진다. 시간표는 순수 함수로 두고 테스트한다 *(개발 중, 다음 버전)* |

### 4. 알림 설정과 실제 구독이 어긋나지 않게

| 문제 | 해결 | 결과 |
|---|---|---|
| 토픽 구독이 실패해도 스위치가 켜져 보이면 "켰는데 안 온다"가 된다 | 켜기는 구독 성공 뒤에만 저장, 끄기는 저장이 먼저. 알림 핸들러가 한 번 더 확인 | 화면의 스위치 상태와 실제로 받는 알림이 항상 같다 |

## 구조

```mermaid
flowchart TD
    app[":apps:lunar<br/>앱 조립 · 내비게이션 · DI"]
    subgraph feature["feature 모듈 (화면)"]
        splash[splash]
        home[home]
        calendar[calendar]
        explore[explore]
        sky[sky]
        settings[settings]
        notification[notification]
    end
    common["core:common<br/>달 그림 · 포맷 · 알림 설정 · 테마"]
    shared["shared 모듈<br/>앱 셸 · 디자인 시스템 · 광고 · Firebase"]
    sdk["공개 SDK<br/>net.plumt.astro · permission · ads"]

    app --> feature
    feature --> common
    common --> shared
    common --> sdk
```

- 앱 모듈은 진입점·내비게이션·DI 배선만 갖고, 화면은 전부 feature 모듈이 소유합니다. 화면 코드가 앱 모듈에 들어오면 빌드가 멈춥니다.
- 탭 화면은 Hilt 멀티바인딩으로 스스로 등록하고, 부팅 뒤 어디로 갈지 정하는 스플래시만 앱이 직접 연결합니다.

모듈 경계, 셸 조립 순서, 데이터 흐름, 설계 결정 기록은 [architecture.md](architecture.md) 에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 Paper 디자인 시스템, Midnight 고정 테마 |
| 구조 | 멀티모듈, Hilt, Navigation Compose, Kotlin Coroutines / Flow |
| 데이터 | DataStore, Joda-Time, 공개 SDK `net.plumt.astro` (달 계산) |
| Firebase | Cloud Messaging, Crashlytics, App Check |
| 외부 데이터 | 한국천문연구원 천문현상, 기상청 단기예보 (둘 다 서버 프록시 경유), 위키백과 |
| 수익화 | AdMob 배너·네이티브·종료 팝업, Google Play 결제 (광고 제거) |
| 품질 | ViewModel 단위 테스트, Roborazzi 스크린샷 회귀, 속성 기반 테스트, Appium E2E 스모크 |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | 모듈 경계, 앱 셸, 스플래시 전환, 딥링크, 데이터·알림 흐름, 빌드·보안, 설계 결정 |
| [features.md](features.md) | 화면별 동작, 예외 처리, 테스트 |
| [release-notes.md](release-notes.md) | 버전별 변경 이력 |

## 스크린샷

스토어 스크린샷 원본에서 상태바를 잘라 만든 앱 화면이다.

<table>
<tr>
<td align="center"><img src="../../screenshots/lunar/1.webp" width="200" alt="오늘의 달"><br>오늘의 달</td>
<td align="center"><img src="../../screenshots/lunar/2.webp" width="200" alt="알림함"><br>알림함</td>
<td align="center"><img src="../../screenshots/lunar/3.webp" width="200" alt="달력"><br>달력</td>
<td align="center"><img src="../../screenshots/lunar/4.webp" width="200" alt="달 탐구"><br>달 탐구</td>
</tr>
<tr>
<td align="center"><img src="../../screenshots/lunar/5.webp" width="200" alt="하늘"><br>하늘</td>
<td align="center"><img src="../../screenshots/lunar/6.webp" width="200" alt="용어 설명"><br>용어 설명</td>
</tr>
</table>
