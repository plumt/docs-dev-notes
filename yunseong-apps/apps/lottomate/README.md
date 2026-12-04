<div align="center">

# 로픽 · Lottomate

**당첨번호 확인부터 내 번호 저장, 당첨 확인, 통계까지 한 곳에서 하는 로또 관리 앱**

<a href="https://play.google.com/store/apps/details?id=com.plumt.lottomate"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/ko_badge_web_generic.png" height="72" alt="Google Play 에서 받기"></a>

![Version](https://img.shields.io/badge/version-1.0.8-e0533d)
![Status](https://img.shields.io/badge/status-released-2ea44f)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![ML Kit](https://img.shields.io/badge/ML%20Kit-Text%20Recognition-ff6f00)
![SQLCipher](https://img.shields.io/badge/Room-SQLCipher-0f6cbd)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [스크린샷](#스크린샷) · [아키텍처](architecture.md) · [모듈 구성](modules.md) · [릴리스 노트](release-notes.md)

</div>

---

## 소개

로픽은 최신·회차별 당첨번호를 보여 주고, 내가 산 번호를 저장해 두었다가 추첨이 끝나면 등수를 알려 주는 로또 관리 앱입니다.
종이 티켓의 QR 이나 구매내역 화면을 찍으면 번호를 자동으로 불러오고, 쌓인 구매 기록으로 번호 빈도·당첨금·월별 추이 통계를 보여 줍니다.

모든 화면은 종이 티켓 느낌의 공용 Paper 디자인 시스템으로 통일되어 있습니다. 앱 모듈은 조립만 하고, 화면과 도메인은 `core`·`feature` 하위 모듈에 있습니다.

| | |
|---|---|
| **패키지** | `com.plumt.lottomate` |
| **현재 버전** | 1.0.8 (2026-11-17 출시) · [변경 이력](release-notes.md) |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 스플래시 → 하단 탭 4개 (홈 · 내 번호 · 통계 · 더보기), 바텀바를 숨기는 보조 화면 (알림함 · 공지사항 · 개인정보 처리방침 · 이용약관) |
| **모듈** | 18개 (앱 조립 1 · core 9 · feature 8) · [모듈 구성](modules.md) |

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **홈** | 최신 당첨 결과, 토요일 추첨까지 남은 시간과 추첨 중·결과 발표 상태, 내 당첨 띠, 회차 조회와 번호 이력. 당첨번호는 Firestore 에서 받아 로컬 DB 에 동기화하고, 외부 로또 사이트는 앱이 직접 부르지 않는다 |
| **번호 불러오기** | 카메라나 사진에서 로또 QR 을 읽고, QR 이 아니면 구매내역 글자를 인식해 번호를 채운다. 저장 전에 회차를 검증한다 |
| **내 번호** | 번호 저장·삭제·즐겨찾기, 이번주 구매 / 달력 / 즐겨찾기 3탭, 수동 입력 시트 |
| **통계** | 번호 빈도, 당첨금 기록, 월별 추이, 번호별 성과 (Vico 차트) |
| **당첨 확인·알림** | 저장 번호를 당첨번호와 대조해 등수 판정. 당첨 결과와 구매 알림을 푸시로 받고, 알림 설정에서 구독을 켜고 끈다 |
| **알림함** | 앱 내 알림 이력. 항목을 누르면 해당 화면으로 이동 |
| **더보기** | 알림 토글, 저장 번호 삭제, 공지사항(목록과 N 배지, 정책 변경 팝업), 광고 제거, 약관 |
| **스플래시** | 시작 시 버전을 확인하는 업데이트 관문. 확인에 실패하면 진행을 막는다 |

광고는 AdMob 배너·네이티브·종료 팝업입니다. 결제 판매 스위치(기본 꺼짐)가 꺼진 빌드는 결제 구현과 결제 권한을 빼고 광고를 항상 노출합니다.

## 기술 하이라이트

### 1. 종이 티켓 QR 과 구매내역 화면을 한 흐름으로 읽기

| 문제 | 해결 | 결과 |
|---|---|---|
| 번호는 종이 티켓의 QR 로도, 구매내역 화면의 글자로도 남는다. 글자 인식은 칸이 갈리거나 줄이 기울면 확정이 막히는 일이 있었다 | QR 을 먼저 시도하고 아니면 ML Kit 한국어 글자 인식으로 넘어간다. 사진은 영역을 찾은 뒤 원본에서 잘라 다시 읽는 2단계 전처리를 하고, 두 결과가 다른 칸만 재시도한다. QR·ML Kit 타입은 data 계층 밖으로 내보내지 않는다 | 저장 전에 회차를 검증하고 사용자가 확인한 줄만 저장한다. 읽지 못한 칸은 빈 원으로 두어 직접 고칠 수 있다 |

### 2. 당첨 확인은 단말이 아니라 서버가 깨운다

| 문제 | 해결 | 결과 |
|---|---|---|
| 단말이 주기적으로 깨어나 확인하려면 발표 시각을 추측해야 한다. 발표 시각을 아는 쪽은 서버다 | 서버가 FCM 데이터 메시지를 보내면 `feature:messaging` 의 핸들러가 `core:winning-checker` 를 부른다. 대조는 푸시에 담긴 당첨번호로 한다 | DB 동기화를 기다리지 않고 등수 알림이 나간다. 문구는 등수만 보고 골라, 금액을 모르는 1등이 낙첨 문구로 나가지 않는다 |

### 3. 저장한 번호와 회차 기록을 조용히 잃지 않게

| 문제 | 해결 | 결과 |
|---|---|---|
| 서버 부분 응답의 빈 금액·당첨자 수가 같은 회차의 기존 값을 지웠다. 스키마 변경도 저장 번호를 지울 수 있다 | 빈 값은 같은 회차의 기존 행 값으로 채워 병합한다. DB 는 SQLCipher 로 암호화한 Room 이고(키는 Android Keystore 로 보호), 파괴적 마이그레이션 없이 명시적 `Migration` 으로만 올린다 | 부분 응답과 스키마 변경이 사용자 데이터를 지우지 않는다. 스키마 JSON 을 저장소에 커밋해 변경을 추적한다 |

### 4. 스플래시의 LOPICK 글자가 홈의 당첨번호 공이 되는 전환

| 문제 | 해결 | 결과 |
|---|---|---|
| 홈 공 지름은 화면 폭·글자 배율에 따라 24~38dp 로 바뀌고, 당첨번호는 늦게 올 수 있다 | 홈이 다 그려지고 공 6개 위치가 측정된 뒤에만 시작하고, 좌표는 실측값만 읽는다. 500ms 상한을 넘으면 번호 없는 자리표시 공으로 내려앉았다가 번호가 오면 제자리에서 채운다 | 에뮬레이터 콜드 스타트 27회 모두 정상 이동했다 *(개발 중, 다음 버전)* |

## 구조

```mermaid
flowchart TD
    app[":apps:lottomate<br/>앱 조립 · 내비게이션 · DI"]
    subgraph feature["feature 모듈 (화면)"]
        splash[splash]
        home[home]
        overview["my-numbers-overview"]
        mynumbers["my-numbers"]
        statistics[statistics]
        more[more]
        notifications[notifications]
        messaging[messaging]
    end
    core["core 모듈 9개<br/>당첨번호 · 당첨 확인 · 카운트다운 · 내 번호<br/>통계 · 번호 불러오기 · DB · 공통"]
    shared["shared 모듈<br/>앱 셸 · Paper 디자인 시스템 · 광고 · Firebase · 공용 순수 로직"]
    sdk["공개 SDK<br/>net.plumt.qr · permission · ads · time"]

    app --> feature
    feature --> core
    core --> shared
    feature --> sdk
    core --> sdk
```

- 앱 모듈은 Application·MainActivity·DI·내비게이션 배선만 갖습니다. 허용 밖 코드가 앱 모듈에 들어오면 빌드 규약 검사(Guard)가 구성 단계에서 빌드를 멈춥니다.
- 데이터·도메인은 `core`, 화면과 상태홀더는 `feature` 가 갖고, `core` 는 `feature` 를 의존하지 않습니다. 앱 직속에 쌓였던 코드 약 1만 줄을 이 구조로 분해했습니다.

모듈 계층, 시작 순서, 데이터 흐름, 설계 결정은 [architecture.md](architecture.md), 모듈별 책임은 [modules.md](modules.md) 에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 Paper 디자인 시스템(티켓 스텁), 라이트 고정 브랜드 테마 |
| 구조 | 멀티모듈(core·feature), Clean Architecture + MVVM/MVI(`onIntent`), Hilt, Navigation Compose, Kotlin Coroutines |
| 데이터 | Room + SQLCipher, Firestore, 공용 순수 로직 모듈(반복 시각 · 수명 있는 캐시 · 트랜잭션 · 기간 집계) |
| 번호 인식 | 공개 SDK `net.plumt.qr` (카메라·사진 QR), ML Kit 한국어 글자 인식 |
| Firebase | Firestore, Cloud Messaging, Remote Config, Crashlytics, App Check |
| 수익화 | AdMob 배너·네이티브·종료 팝업(공개 SDK `net.plumt.ads`), Google Play 결제(판매 스위치, 기본 꺼짐) |
| 보안 | NDK/JNI 암호화 설정, SQLCipher 암호화 DB, 릴리스에서 `Log` 호출 제거 |
| 빌드 | Convention Plugins + Version Catalog, 빌드 전 검증(`preBuildVerify`) |
| 품질 | Roborazzi 스크린샷 회귀, 속성 테스트, Kover 커버리지 래칫, testTag 기반 E2E 스모크 |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | 모듈 계층, 시작 순서, 스플래시 전환, 내비게이션·딥링크, 데이터 흐름, 설정·시크릿, 빌드·테스트, 설계 결정, 겪은 문제 |
| [modules.md](modules.md) | core·feature 모듈별 책임과 경계, 공유 모듈·공개 SDK 사용 지점, 의존 방향 규칙 |
| [release-notes.md](release-notes.md) | 버전별 변경 이력 |

## 스크린샷

스토어 스크린샷 원본에서 상태바를 잘라 만든 앱 화면이다.

<table>
<tr>
<td align="center"><img src="../../screenshots/lottomate/1.webp" width="200" alt="홈"><br>홈</td>
<td align="center"><img src="../../screenshots/lottomate/2.webp" width="200" alt="번호 불러오기"><br>번호 불러오기</td>
<td align="center"><img src="../../screenshots/lottomate/3.webp" width="200" alt="직접 저장"><br>직접 저장</td>
<td align="center"><img src="../../screenshots/lottomate/4.webp" width="200" alt="내 번호"><br>내 번호</td>
</tr>
<tr>
<td align="center"><img src="../../screenshots/lottomate/5.webp" width="200" alt="과거 회차 확인"><br>과거 회차 확인</td>
<td align="center"><img src="../../screenshots/lottomate/6.webp" width="200" alt="회차 조회"><br>회차 조회</td>
<td align="center"><img src="../../screenshots/lottomate/7.webp" width="200" alt="즐겨찾기"><br>즐겨찾기</td>
<td align="center"><img src="../../screenshots/lottomate/8.webp" width="200" alt="통계"><br>통계</td>
</tr>
</table>
