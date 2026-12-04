<div align="center">

# 모두타 · Moduta

**서울 버스·지하철 실시간 정보와 막차 알림을 하단 탭 다섯 개로 묶은 대중교통 앱**

![Version](https://img.shields.io/badge/version-1.0.0-7c8cff)
![Status](https://img.shields.io/badge/status-in%20development-orange)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![Kakao Map](https://img.shields.io/badge/Kakao%20Map%20SDK-2.11.9-ffcd00)
![Glance](https://img.shields.io/badge/Glance-home%20widget-4285f4)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [아키텍처](architecture.md) · [기능 상세](features.md)

</div>

---

## 소개

모두타는 서울시 버스·지하철 실시간 정보, 내 주변 정류장, 대기질을 하단 탭 다섯 개로 묶은 독립 앱입니다.
서울 열린데이터광장 버스 API 를 도메인 계약으로 감싸 노선 검색과 실시간 위치를 보여 주고, 카카오맵 위에 버스와 정류장을 그립니다. 지하철은 앱에 넣어 둔 노선도 위에 실시간 열차 위치를 배치합니다.

역·정류장의 막차 출발 몇 분 전에 알려 주는 막차 알림과, 즐겨찾는 정류장·역의 도착정보를 띄우는 홈 위젯도 있습니다.

> [!NOTE]
> 아직 출시하지 않은 앱입니다(개발 중). 스토어 링크가 없습니다.

| | |
|---|---|
| **패키지** | `com.plumt.moduta.seoul` (지역판 확장을 염두에 둔 `com.plumt.moduta.<지역>` 형식, dev 플레이버는 `.dev` 접미사) |
| **현재 버전·상태** | 1.0.0 (1) · 미출시, 개발 중 |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 하단 탭 5개 (버스 검색 · 지하철 · 내 주변 · 대기질 · 더보기) + 버스 지도 · 정류장 상세 · 지하철 노선도 · 막차 알림 관리 |
| **모듈** | 14개 (앱 조립 1 · core 6 · feature 7) |

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **버스 검색** | 노선 번호 검색과 즐겨찾기 토글. 시작 탭 |
| **지하철** | 호선 목록·즐겨찾는 역·역 검색, 세로 노선도 위 실시간 열차 위치, 역 도착정보 시트 |
| **내 주변** | 위치 권한과 GPS 를 거쳐 가까운 정류장과 즐겨찾는 정류장 |
| **대기질** | 에어코리아 측정소 대기질 |
| **더보기** | 막차 알림 관리, 광고 제거 구매·복원, 공지사항, 이용약관·처리방침, 광고 동의 변경, 문의, 오픈소스 라이선스 |
| **버스 지도** | 카카오맵 위 노선 버스의 실시간 위치. 화면이 보이는 동안만 주기적으로 갱신 |
| **정류장 상세** | 도착 안내와 경유 노선 카드, 정류장 막차 알림 |
| **막차 알림** | 역·정류장의 막차 출발 N분 전 로컬 알림 규칙 저장·예약 |
| **홈 위젯** | 즐겨찾기 정류장·역 한 곳의 도착정보 |

화면별 동작과 스플래시·접근권한 안내·광고는 [features.md](features.md) 에 있습니다.

## 기술 하이라이트

### 1. 공공 API 키를 앱에서 없앴다

| 문제 | 해결 | 결과 |
|---|---|---|
| 버스·지하철·대기질 API 키가 APK 안에 있어 추출할 수 있었다 | 서버 프록시가 키를 붙이고, 앱은 Firebase App Check 토큰으로 정상 앱임만 증명 | 앱 바이너리에 공공 API 키가 없다. 남은 설정값도 빌드 때 암호화해 NDK 라이브러리로 넣는다 |

### 2. HTTP 200 으로 오는 오류를 본문 전에 걸러 낸다

| 문제 | 해결 | 결과 |
|---|---|---|
| 서울 버스 API 는 키 만료·한도 초과도 HTTP 200 으로 보내고 본문 헤더의 결과 코드로만 알린다. 그대로 읽으면 오류가 "결과 없음"으로 보였다 | 2xx 응답도 본문을 읽기 전에 결과 코드를 보고, 정상·결과 없음이 아니면 전용 예외를 던진다 | 키 만료·한도 초과는 오류로 드러나고, 진짜 결과 없음만 빈 목록으로 남는다 |

### 3. 이름에 `%` 가 든 정류장에서 나던 크래시

| 문제 | 해결 | 결과 |
|---|---|---|
| 노선명·정류장명을 폼 인코딩한 뒤 꺼내는 쪽에서 다시 복호하자, `%` 가 든 이름에서 크래시하고 `+` 가 공백으로 바뀌었다 | 경로 인자는 한 번만 퍼센트 인코딩하고 꺼내는 쪽은 다시 풀지 않는다 | 한글·공백·괄호·`%` 가 든 이름도 그대로 넘어간다. 인코딩 규칙은 앱 모듈 테스트로 고정 |

### 4. 흩어져 있던 운행일 계산을 공용 모듈로

| 문제 | 해결 | 결과 |
|---|---|---|
| 막차는 자정이 아니라 새벽에 하루가 바뀌는데, 이 운행일 계산이 지하철·버스·막차 모듈에 따로 있었다 | 운행일 계산은 공용 `service-day`, 요일 반복 규칙의 다음 발화일 계산은 공용 `recurrence` 모듈로 교체 | 기존 구현과 같은 결과를 내는지 패리티 테스트로 확인했다 |

## 구조

```mermaid
flowchart TD
    app[":apps:moduta<br/>앱 조립 · 내비게이션 · 딥링크 · 키 공급"]
    subgraph feature["feature 모듈 (화면)"]
        bussearch[bus-search]
        subway[subway]
        nearby[nearby-station]
        air[air-quality]
        settings[settings]
        busmap[bus-map]
        splash[splash]
    end
    subgraph core["core 모듈 (데이터)"]
        seoulbus[seoul-bus]
        seoulsubway[seoul-subway]
        lastcall[last-call]
        database[database]
        widget[widget]
    end
    shared["shared 모듈<br/>앱 셸 · 디자인 시스템 · 광고 · Firebase"]
    sdk["외부 SDK<br/>Kakao Map · net.plumt.permission"]

    app --> feature
    app --> core
    feature --> core
    core --> shared
    feature --> sdk
```

- 앱 모듈은 진입점·내비게이션·딥링크·키 공급만 맡고, 버스·지하철 도메인은 각 `core` 모듈이 쥡니다.
- 같은 앱의 feature 끼리는 서로 의존하지 않고, 화면 사이 이동은 앱의 NavGraph 가 맡습니다. 화면이 없는 데이터 모듈은 `core` 에 둡니다.

모듈 경계, 내비게이션, 딥링크, 데이터 레이어, 키 공급, 설계 결정 기록은 [architecture.md](architecture.md) 에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 Paper 디자인 시스템(밝은 테마 + 브랜드 파랑), Glance 홈 위젯 |
| 구조 | 멀티모듈, Hilt, Navigation Compose, Kotlin Coroutines / Flow, WorkManager |
| 데이터 | Room + SQLCipher 암호화 DB, 앱에 넣어 둔 지하철 노선도 |
| 지도 | Kakao Map SDK |
| Firebase | Crashlytics, App Check |
| 외부 데이터 | 서울 열린데이터광장 버스·지하철, 에어코리아 대기질 (모두 서버 프록시 경유) |
| 수익화 | AdMob 배너·네이티브·종료 팝업, Google Play 결제 (광고 제거) |
| 품질 | 단위 테스트, 공용 모듈 교체 패리티 테스트, 스크린샷 테스트, Appium E2E 스모크 |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | 모듈 경계, 내비게이션, 딥링크, 버스·지하철·막차 데이터 레이어, 위젯, 저장소, 키 공급과 빌드, 설계 결정 |
| [features.md](features.md) | 화면별 동작, 막차 알림·위젯·스플래시, 테스트 |
