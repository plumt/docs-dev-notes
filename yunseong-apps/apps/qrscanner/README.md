<div align="center">

# 큐링 · Q-RING

**QR 코드 스캔·만들기·기록을 홈 한 화면에서 여는 QR 앱**

![Version](https://img.shields.io/badge/version-1.0.7-7a5270)
![Status](https://img.shields.io/badge/status-internal%20test-blue)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![QR SDK](https://img.shields.io/badge/QR%20SDK-net.plumt.qr-7a5270)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [아키텍처](architecture.md) · [기능 상세](features.md) · [릴리스 노트](release-notes.md)

</div>

---

## 소개

큐링은 QR 코드를 읽고, 만들고, 읽거나 만든 기록을 다시 여는 앱입니다. 하단 탭 없이 홈 하나에서 스캔·사진에서 읽기·만들기를 시작하고, 기록과 설정은 홈 위로 쌓아 엽니다.
QR 속 링크는 열기 전에 기기 규칙과 Google Web Risk 로 안전 여부를 판정하고, 확인하지 못한 링크를 "확인됨"이라고 표시하지 않습니다.

스캔·생성·판별은 직접 만든 공개 QR SDK [sdk-kotlin-qr](https://github.com/plumt/sdk-kotlin-qr)(`net.plumt.qr`)가 맡고, 앱은 화면·기록 저장·링크 안전 확인만 가집니다.

> [!NOTE]
> Google Play 내부 테스트 트랙으로 배포 중이며 프로덕션 트랙은 아직 출시 전입니다. 그래서 공개 스토어 링크가 없습니다.

| | |
|---|---|
| **패키지** | `com.plumt.qrscanner` |
| **현재 버전** | 1.0.7 (versionCode 8) · Google Play 내부 테스트 배포 (2026-12-04) · [변경 이력](release-notes.md) |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 하단 탭 없음. 홈에서 스캔·만들기, 머리 버튼으로 기록·설정 |
| **모듈** | 9개 (앱 조립 1 · feature 5 · core 3) |

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **홈** | 가장 최근에 읽거나 만든 QR 티켓, 「QR 스캔 \| 사진에서 읽기」 막대, 만들기 타일. 홈에서는 카메라를 켜지 않는다 |
| **스캔** | 전체 화면 카메라, 인식한 QR 마다 테두리와 꼬리표(종류·주소·열기), 손전등, 핀치 확대 |
| **사진에서 읽기** | 사진 속 QR 이 여럿이면 사진 위에서 직접 고른다 |
| **결과 시트** | 종류별 주 동작(열기·전화·문자·메일·지도·캘린더 추가·복사), 링크 안전 확인 칸, 주의가 필요할 때만 안내 칸 |
| **만들기** | 여덟 종류 입력, 전경·배경 색·로고·저장 크기 꾸미기, 갤러리 저장과 공유 |
| **기록** | 전체·읽은 것·만든 것 보기, 날짜별 묶음, 즐겨찾기 |
| **설정** | 읽으면 진동, 읽은 QR 기록에 남기기, 공지·약관·처리방침·문의·오픈소스 라이선스, 기록 전체 삭제 |

화면별 동작과 예외 처리는 [features.md](features.md) 에 있습니다.

## 기술 하이라이트

### 1. QR 속 링크를 열기 전에 안전 여부를 판정

| 문제 | 해결 | 결과 |
|---|---|---|
| QR 은 주소를 감춰 낚시 링크를 열기 쉽다. 그런데 서버가 없어도 앱은 동작해야 하고, API 키를 앱에 둘 수 없다 | 기기 규칙(단축 주소·http·IP 주소·퓨니코드)으로 「주의」를 바로 보이고, 단축 주소는 도착 주소까지 따라간다. 처음·도착 두 주소를 서버 함수 경유 Google Web Risk 에 동시에 조회 | 어느 쪽이든 위협이면 기다리지 않고 「위험」, 주 버튼은 「열지 않기」. 조회하지 못하면 「확인 불가」로 규칙 판정만 남긴다. Web Risk 키는 서버만 갖는다 |

### 2. 스캔 화면을 별도 창에서 셸 겹층으로

| 문제 | 해결 | 결과 |
|---|---|---|
| 스캔 화면을 Dialog 로 띄워 창 등장 애니메이션과 대기가 끼었고, 코드를 눌러도 SDK 가 자동으로 넘기는 방식이라 반응이 없어 보였다 | 같은 창의 셸 겹층으로 옮기고 겹층이 열린 뒤 카메라를 켠다. 스캔은 추적만 하고 누른 코드의 결과 시트를 바로 연다 | 「QR 스캔」을 누르면 바로 전체 화면이 열린다. 결과가 떠 있는 동안 카메라를 어둡게 덮고 고른 QR 테두리만 남긴다 |

### 3. 사진 속 QR 이 여러 개면 자동으로 열지 않는다

| 문제 | 해결 | 결과 |
|---|---|---|
| 디코드 결과의 첫 항목을 그대로 열어, 사진 속 다른 낚시 주소가 먼저 열릴 수 있었다. 밝은 사진에서는 인식 틀도 보이지 않았다 | 사진 위에 인식 틀을 그려 사용자가 고르게 하고, 사진을 어둡게 덮어 틀 대비를 확보. 사진 EXIF 방향도 교정 | 고른 코드만 결과로 열고 기록에 저장한다. 코드가 하나면 바로 연다 |

### 4. 공용 QR 모듈 5개를 공개 SDK 로 옮기고 기존 기록은 그대로

| 문제 | 해결 | 결과 |
|---|---|---|
| 저장소의 공용 QR 모듈 5개(기록 계약·구현·UI, 다중 스캐너, 생성기)는 사실상 이 앱만 쓰던 코드였다 | 스캔·생성·판별은 QR SDK `net.plumt.qr` 로 모으고, 기록·UI·만들기 화면은 앱 전용 모듈로 가져왔다. DB 파일·테이블·스키마 버전은 그대로 뒀다 | 업데이트해도 기존 기록이 열리고 스키마 호환 테스트가 이를 지킨다. 앱은 카메라·디코더 라이브러리를 직접 들이지 않는다 |

## 구조

```mermaid
flowchart TD
    app[":apps:qrscanner<br/>앱 조립 · 내비게이션 · DI"]
    subgraph feats["feature 모듈 (화면)"]
        splash[splash]
        home["home<br/>스캔 · 결과 시트 · 링크 확인"]
        generator[generator]
        history[history]
        more[more]
    end
    coreui["core:ui<br/>기록 줄 · 종류 아이콘 · 액션 실행"]
    corehistory["core:history<br/>암호화 Room 기록 저장소"]
    shared["shared 모듈<br/>앱 셸 · Paper 디자인 시스템 · 광고 · Firebase"]
    sdk["공개 SDK<br/>net.plumt.qr · permission"]

    app --> feats
    feats --> coreui
    feats --> corehistory
    coreui --> shared
    corehistory --> shared
    coreui --> sdk
    corehistory --> sdk
```

- 앱 모듈은 Application·MainActivity·DI·내비게이션 조립만 갖고, 화면은 앱 전용 feature 모듈 다섯이 소유합니다. 그 밖의 코드가 앱 모듈에 들어오면 빌드 규약 검사(Guard)가 빌드를 멈춥니다.
- 하단 탭이 없어 셸 탭은 홈 하나뿐입니다. 기록·설정·만들기는 홈 위에 쌓이고, 딥링크도 같은 규칙으로 이동합니다.
- 큐링은 공용 앱 셸(`ShellHostActivity`)을 처음 채택한 앱입니다. 앱은 셸 명세와 NavGraph 만 넘깁니다.

모듈 경계, 화면 조립, 링크 안전 확인 흐름, 설계 결정 기록은 [architecture.md](architecture.md) 에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, 공용 Paper 디자인 시스템 위의 밝은 단일 테마(시스템 다크 모드를 따르지 않음), 강조색은 깊은 자두색 하나 |
| 구조 | 멀티모듈, Hilt, Navigation Compose, 공용 앱 셸, Convention Plugin + Version Catalog |
| QR | 공개 QR SDK [sdk-kotlin-qr](https://github.com/plumt/sdk-kotlin-qr) `net.plumt.qr` (스캔·생성·판별), 공개 권한 SDK `net.plumt.permission` |
| 데이터 | SQLCipher 로 암호화한 Room (기록·즐겨찾기) |
| Firebase | Crashlytics, App Check, 버전 확인 API, 링크 안전 확인 함수(Web Risk 프록시) |
| 수익화 | AdMob 배너·기록 목록 네이티브·종료 팝업 |
| 품질 | 유닛·Robolectric 테스트, 스키마 호환 테스트, 레이아웃 안정성·디자인 시안 대조 렌더, Appium E2E |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | 모듈 경계, 화면 조립, 링크 안전 확인, SDK 이전, 디자인 기준, 빌드·보안, 겪은 문제, 설계 결정 |
| [features.md](features.md) | 화면별 동작, 예외 처리, 테스트 |
| [release-notes.md](release-notes.md) | 버전별 변경 이력 |
