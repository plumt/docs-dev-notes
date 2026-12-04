# 앱 문서 양식

새 앱 문서는 `apps/<앱>/` 폴더에 아래 파일로 나눠 쓴다. 완성된 본보기는 [루나](../apps/lunar/README.md)다.

| 파일 | 담는 것 | 필수 |
|---|---|---|
| `README.md` | 첫인상: 소개, 주요 기능, 기술 하이라이트, 구조 요약, 스택, 스크린샷 | 필수 |
| `architecture.md` | 모듈 경계, 내비게이션, 데이터 흐름, 빌드·보안, 의존 모듈, 설계 결정, 함정 | 필수 |
| `features.md` | 화면별 동작, 예외 처리, 테스트 | 화면 설명이 길 때 |
| `release-notes.md` | 버전별 변경 이력 | 이력이 있을 때 |

## 공개 원칙

키 이름, 설정 파일 경로, 토픽·컬렉션 이름, 딥링크 스킴, Firebase 프로젝트 정보, 광고 단위 ID 같은 앱 상수는 적지 않는다. "키는 빌드 때 NDK 로 숨긴다" 수준만 쓴다. 공개 링크는 Play 스토어 페이지와 공개 SDK 저장소만 건다.

## Markdown 규칙

- 도식은 Mermaid(`flowchart`, `sequenceDiagram`)로 그린다. 한글·괄호·공백이 든 라벨은 큰따옴표로 감싸고 줄바꿈은 `<br/>` 를 쓴다
- 미출시 변경·주의·함정은 GitHub 알림(`> [!NOTE]`, `> [!TIP]`, `> [!WARNING]`)으로 표시한다
- 긴 목록(의존 모듈 등)은 `<details>` 안의 표로 접는다
- 모든 문서 맨 위에 다른 문서로 가는 이동 줄을 둔다
- 이모지는 쓰지 않는다

---

## README.md

````markdown
<div align="center">

# 한글이름 · EnglishName

**한 줄 소개**

<!-- 프로덕션 출시 앱만. 내부 테스트·미출시 앱은 이 줄을 지운다 -->
<a href="https://play.google.com/store/apps/details?id=com.plumt.<app>"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/ko_badge_web_generic.png" height="72" alt="Google Play 에서 받기"></a>

![Version](https://img.shields.io/badge/version-1.0.0-7c8cff)
![Status](https://img.shields.io/badge/status-in%20development-orange)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [아키텍처](architecture.md) · [기능 상세](features.md) · [릴리스 노트](release-notes.md)

</div>

---

## 소개

무엇을 하는 앱인지 2~3문장.

| | |
|---|---|
| **패키지** | `com.plumt.<app>` |
| **현재 버전** | 1.0.0 (상태) · [변경 이력](release-notes.md) |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 하단 탭 n개 (...) |
| **모듈** | n개 (앱 조립 1 · core n · feature n) |

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **홈** | ... |

## 기술 하이라이트

### 1. 한 줄 제목

| 문제 | 해결 | 결과 |
|---|---|---|
| 무엇이 왜 문제였나 | 어떻게 풀었나 | 무엇이 나아졌나 |

## 구조

```mermaid
flowchart TD
    app[":apps:<app><br/>앱 조립 · 내비게이션 · DI"]
    subgraph feature["feature 모듈 (화면)"]
        home[home]
        settings[settings]
    end
    core["core 모듈"]
    shared["shared 모듈"]
    app --> feature
    feature --> core
    core --> shared
```

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 Paper 디자인 시스템 |
| 구조 | 멀티모듈, Hilt, Navigation Compose, Coroutines / Flow |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | ... |

## 스크린샷

<!-- screenshots/<앱>/ 에 이미지가 있을 때만 -->
````

## architecture.md

````markdown
# 앱이름 아키텍처

[← README](README.md) · [기능 상세](features.md) · [릴리스 노트](release-notes.md)

[모듈](#모듈-구성과-경계) · [데이터](#데이터-흐름) · [빌드·보안](#빌드와-보안-구성) · [의존](#의존-모듈) · [설계 결정](#주요-설계-결정) · [함정](#알려진-함정)

## 모듈 구성과 경계
## 화면 소유와 내비게이션
## 데이터 흐름
## 빌드와 보안 구성
### 빌드 명령
### 운영 메모
## 의존 모듈
<details><summary>앱 전용 모듈 n개</summary> 표 </details>
## 주요 설계 결정
## 알려진 함정
````

앱 모듈은 조립만 한다. `[Name]Application` 은 공용 `StartupApplication` 을, `MainActivity` 는 `ShellHostActivity` 를 상속하고 `AppShellSpec` 하나를 넘긴다. 앱 고유의 조립 차이가 있을 때만 적는다.

빌드 명령은 아래 넷을 기본으로 둔다.

```bash
./gradlew :apps:<app>:assembleDevDebug      # 개발 빌드
./gradlew :apps:<app>:assembleProdRelease   # 운영 릴리스
./gradlew :apps:<app>:installDevDebug       # 기기 설치
./gradlew :apps:<app>:testDebugUnitTest     # 단위 테스트
```

새 앱은 0.0.1(1)에서 시작하고 1.0.0 은 첫 출시 때 올린다. 플레이버는 `dev`(applicationId 에 `.dev` 접미사)와 `prod` 이며 규약 플러그인이 만든다.

## release-notes.md

````markdown
# 앱이름 릴리스 노트

[← README](README.md)

| 버전 | 배포 | 요약 |
|---|---|---|
| [1.0.0](#100) | YYYY-MM-DD | 첫 출시 |

## 1.0.0

`YYYY-MM-DD` Google Play 프로덕션 배포

- 변경 1
````

아직 배포하지 않은 변경은 맨 위 `## 다음 버전 (개발 중)` 절에 `> [!NOTE]` 와 함께 둔다.
