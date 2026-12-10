<div align="center">

# 소곤 · Sogon

**하루 중 틈날 때 짧게 여러 번 쓰고, 쓸 때마다 새싹에 물을 주는 감정일기 앱**

![Version](https://img.shields.io/badge/version-1.0.0-7c8cff)
![Status](https://img.shields.io/badge/status-in%20development-orange)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![Room](https://img.shields.io/badge/Room-encrypted-6b8e6b)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [아키텍처](architecture.md) · [기능 상세](features.md)

</div>

---

## 소개

소곤은 하루 중 틈날 때 짧게 여러 번 쓰는 나만의 감정일기입니다.
기록할 때마다 새싹에 물을 주고, 꾸준히 쓰면 새싹이 자라고 오래 쉬면 시듭니다. 공유 기능은 없고, 톤은 차분하게, 화면마다 기능 하나로 잡았습니다.

기록은 기기 안 암호화 DB 에 저장하고 로그인은 선택입니다. 로그인하면 기록을 암호화해 서버에 올리고 기기 사이에 맞춥니다.

> [!NOTE]
> 2026-11-28 에 만들기 시작한 앱이며 아직 출시하지 않았습니다. 스토어 링크와 변경 이력은 없습니다.

| | |
|---|---|
| **패키지** | `com.plumt.sogon` (dev 플레이버는 `.dev` 접미사) |
| **현재 버전·상태** | 1.0.0 (출시 전 초기값) · 미출시, 개발 중 |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 하단 탭 없음. 오늘 화면 하나가 홈이고 상단 아이콘 넷(달력 · 돌아보기 · 알림 · 설정)으로 들어간다 |
| **모듈** | 21개 (앱 조립 1 · core 8 · feature 12) |

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **오늘** | 오늘 날짜, 새싹 카드, 오늘 기록 타임라인, 1년 전 오늘 카드, 기록 상세(별표·고치기·지우기) |
| **쓰기** | 바텀 시트로 기분 5단계·시각·날씨·글(2000자)·사진 3장. 온디바이스 문장 다듬기, 저장 뒤 물 주기 연출 |
| **새싹** | 성장 인정 일수로 11단계까지 자라는 새싹, 정원, 새 씨앗 고르기(8종), 보상형 광고로 비 오는 날·화분/씨앗 꾸미기 해금 |
| **달력·기록 찾기** | 날짜별 대표 기분 점, 기기 안 낱말 검색과 필터(별표·기분·사진·기간) |
| **타임캡슐** | '미래의 나에게' 글을 여는 날까지 봉인, 여는 날 아침 알림 |
| **돌아보기·이달의 나** | 월별 마음 분포, 시간대·요일·날씨별 기분, 이어 쓰기 일수, 한 달 요약 카드를 기기에 그림으로 저장 |
| **알림** | 기록 리마인드(하루 한 번), 1년 전 오늘, 이어 쓰기 기념, 타임캡슐 열림, 새싹 목마름·시듦 안부. 모두 알림함에 남는다 |
| **설정** | 앱 잠금(PIN·패턴·생체)과 복귀 잠금, 최근 앱 화면 가리기, 기록 알림 시각, 날씨 자동 기록, 글씨 크기·테마, 모든 기록 지우기, 공지·약관·처리방침·오픈소스 라이선스 |
| **계정 (선택)** | Google·카카오·네이버 로그인, 기기 사이 동기화, 한 번에 한 기기만 활성, 로그아웃·탈퇴 |

광고는 오늘 화면 하단 배너, 돌아보기 목록 맨 아래 네이티브 한 자리, 새싹 꾸미기 해금용 보상형, 종료 팝업뿐입니다. 쓰기·잠금·시작 흐름에는 광고가 없습니다.

화면별 동작과 예외 처리는 [features.md](features.md) 에 있습니다.

## 기술 하이라이트

### 1. 로그인은 선택: 쓰기 길을 건드리지 않는 장부 기반 동기화

| 문제 | 해결 | 결과 |
|---|---|---|
| 로그인·동기화는 첫 기획에 없다가 선택 기능으로 붙었다. 비로그인으로 쓰던 기록과 오래 키운 새싹을 로그인 때 잃으면 안 된다 | 로컬 쓰기 길에는 동기화 표시를 넣지 않고, 동기화 때마다 장부와 로컬을 본문 해시로 견줘 바뀐 줄만 찾는다. 병합은 마지막 수정이 이기되, 새싹은 처음 맞출 때만 더 자란 쪽을 남긴다 | 대기열 표 없이 앱이 죽어도 변경이 남는다. 로그인 없이도 기기 안 기록은 그대로 열리고, 다른 계정 기록이 남은 기기는 사용자가 합치기·지우기를 고를 때까지 올리지 않는다 |

### 2. 시작 흐름 세 화면을 한 집합으로: 잠금을 건너뛰는 길 막기

| 문제 | 해결 | 결과 |
|---|---|---|
| 하단 여백 0, 딥링크 보류, 복귀 잠금 제외를 따로 적으면 한쪽만 고쳐 잠금 화면에서 딥링크가 오늘로 새거나 시작 화면에 빈 띠가 생긴다 | 스플래시·시작·잠금 route 를 한 집합으로 두고 세 규칙을 모두 이 집합에서 끌어온다. 시작 route 는 딥링크 host 에 넣지 않고, 흐름 중에 온 링크는 큐에 두었다 관문 뒤에 소비한다 | 외부 링크나 알림 탭으로 시작·잠금을 건너뛸 수 없다. 앱 모듈 테스트가 집합과 셸 명세가 맞는지 확인한다 |

### 3. 암호화 DB 가 느려도 도는 스플래시 성장 연출

| 문제 | 해결 | 결과 |
|---|---|---|
| 암호화 DB 첫 열기가 1초 가까이 걸려 새싹 모양이 오기 전에 오늘로 넘어갔고, 연출이 아예 돌지 않았다. 움직임 줄이기에서는 첫 데이터 전 빈 오늘 화면이 비쳤다 | 모양을 최대 1.5초까지 기다리고 끝내 모르면 연출 없이 간다. 움직임 줄이기에서는 같은 그림을 제자리에 덮어 두다 새싹 카드가 그려지면 한 프레임에 걷는다 | 씨앗이 지금 단계까지 자라 오늘 화면 새싹 카드 자리로 옮겨 가는 연출이 첫 열기에도 이어진다. 잠금·시작으로 갈 때는 기본 씨앗만 보여 새싹 상태를 드러내지 않는다 |

### 4. 일기 내용이 화면 밖으로 새지 않게

| 문제 | 해결 | 결과 |
|---|---|---|
| 앱 잠금을 켜도 최근 앱 화면에 일기가 비쳤다 | 잠금이 켜져 있거나 내용 가리기(기본 켜짐)를 켜면 창을 FLAG_SECURE 로 둔다. 백그라운드 30초 뒤 돌아오면 해제 화면을 덮고, 검색어는 프로세스 복원 상태에 싣지 않으며, 타임캡슐 내용은 알림 문구에 넣지 않는다 | 최근 앱 화면·복원 상태·알림 문구에 일기 내용이 드러나지 않는다. 위치는 대략 위치만 쓰고, 위경도는 기기 안에서 예보 격자 번호로 바꾼 뒤 저장·로그하지 않는다 |

## 구조

```mermaid
flowchart TD
    app[":apps:sogon<br/>앱 조립 · 시작 흐름 · 셸 · DI"]
    subgraph featuregrp["feature 모듈 12개 (화면)"]
        fstart["splash · onboarding"]
        frecord["today · write · calendar<br/>search · capsule"]
        fgrow["sprout · review"]
        fetc["notifications · settings · account"]
    end
    subgraph coregrp["core 모듈 8개 (도메인)"]
        cdomain["diary · sprout · sprout-history"]
        cdata["database<br/>암호화 Room"]
        cetc["cloud-account · daily-push<br/>weather · demo-seed"]
    end
    shared["shared 모듈<br/>앱 셸 · Paper 디자인 시스템<br/>동기화 엔진 · 알림함 · Firebase"]
    sdk["공개 SDK<br/>소셜 로그인 · 앱 잠금 · 딥링크<br/>광고 · 권한 · 이미지 압축"]

    app --> featuregrp
    featuregrp --> coregrp
    coregrp --> shared
    coregrp --> sdk
```

- 앱 모듈은 진입점·셸·내비게이션·DI 배선만 갖고, 화면은 feature 모듈 12개가, 기록·새싹·동기화·날씨 같은 도메인은 core 모듈 8개가 소유합니다.
- 시작 흐름 세 화면(스플래시·시작·잠금)만 앱이 직접 연결하고, 나머지 화면은 각 feature 모듈이 스스로 등록합니다. feature 끼리는 서로 참조하지 않습니다.
- 성장 계산, 타임캡슐, 하루 리마인드, 문장 다듬기, 동기화 엔진처럼 다른 앱도 쓸 만한 규칙은 처음부터 공용 모듈로 냈습니다.

모듈 경계, 시작 흐름, 데이터·동기화·알림 흐름, 빌드·보안, 설계 결정은 [architecture.md](architecture.md) 에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 Paper 디자인 시스템(크림 바탕, 그림자 없음) 위에 공용 Stem 테마(브랜드 색은 선·작은 글자로만, 주 동작은 먹색), 시스템·밝게·어둡게 테마 |
| 구조 | 멀티모듈, Hilt, Navigation Compose, Kotlin Coroutines / Flow, WorkManager(Hilt Worker) |
| 데이터 | 암호화 Room(Keystore 로 관리하는 키), 공개 SDK `net.plumt.image` (사진 썸네일 압축) |
| 앱 잠금·딥링크 | 공개 SDK [sdk-kotlin-lock](https://github.com/plumt/sdk-kotlin-lock) (PIN·패턴·생체, 해제 화면·복귀 잠금), [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) (딥링크 검증) |
| 온디바이스 AI | ML Kit GenAI Proofreading (문장 다듬기) |
| 계정·동기화 | 공개 SDK [sdk-kotlin-social-login](https://github.com/plumt/sdk-kotlin-social-login) (Google·카카오·네이버), Firebase Auth · Firestore · Storage · Realtime Database · Functions |
| Firebase | Cloud Messaging, Crashlytics, App Check, Remote Config |
| 외부 데이터 | 기상청 단기예보 (서버 프록시 경유) |
| 수익화 | AdMob 배너·네이티브·보상형·종료 팝업 |
| 품질 | Robolectric 앱 모듈 테스트, 규칙·ViewModel·화면 테스트, 서버 계약 사본 대조 테스트, Appium E2E |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | 모듈 경계, 시작 흐름, 앱 셸, 딥링크, 데이터·동기화·알림 흐름, 빌드·보안, 설계 결정, 겪은 문제 |
| [features.md](features.md) | 화면별 동작, 새싹 규칙, 예외 처리, 테스트 |
