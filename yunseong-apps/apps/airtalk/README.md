<div align="center">

# 에어톡 · AirTalk

**대화는 기기에서 암호화하고, 게시판은 모두에게 열어 둔 채팅·커뮤니티 앱**

![Version](https://img.shields.io/badge/version-1.0.0-7c8cff)
![Status](https://img.shields.io/badge/status-in%20development-orange)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-3ddc84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7f52ff?logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285f4?logo=jetpackcompose&logoColor=white)
![E2EE](https://img.shields.io/badge/E2EE-Tink-555555)

[주요 기능](#주요-기능) · [기술 하이라이트](#기술-하이라이트) · [구조](#구조) · [기술 스택](#기술-스택) · [아키텍처](architecture.md) · [기능 상세](features.md)

</div>

---

> [!NOTE]
> 아직 출시하지 않은 개발 중인 앱입니다. 스토어 링크가 없습니다.

## 소개

에어톡은 종단간 암호화(E2EE) 채팅과 공개 게시판을 한 앱에 합쳤습니다. 친구 ID 로 친구를 맺고 1:1 대화나 그룹 채팅을 하며, 커뮤니티 탭에서는 누구나 읽는 글과 댓글을 씁니다.

채팅 메시지와 그룹 이름은 기기에서 암호화한 뒤 서버로 보내므로 서버에는 암호문만 남습니다. 게시판은 공개 공간이라 평문입니다. 한 계정은 한 기기에서만 활성이고, 로그인은 Google·카카오·네이버 소셜 계정과 이메일을 지원합니다.

| | |
|---|---|
| **패키지** | `com.plumt.airtalk` |
| **현재 버전** | 1.0.0 (개발 중, 미출시) |
| **지원 기기** | Android 10 (API 29) 이상, target 36 |
| **화면 구성** | 하단 탭 4개 (친구 · 채팅 · 커뮤니티 · 설정) + 스플래시 · 로그인 |
| **모듈** | 13개 (앱 조립 1 · core 6 · feature 6) |

## 주요 기능

| 화면 | 무엇을 보여 주나 |
|---|---|
| **로그인** | Google·카카오·네이버·이메일 로그인, 가입 때 약관·운영정책 동의와 프로필 설정 |
| **친구** | 친구 목록, 서버가 발급한 친구 ID 로 검색·추가, 내 친구 ID 공유, 사용자 신고 |
| **채팅** | 대화 목록, 1:1 대화와 그룹 채팅(본인 포함 10명), 메시지 페이징·날짜 구분선·읽음 표시 |
| **커뮤니티** | 공개 게시판 글 목록·상세·작성·수정·삭제, 댓글 |
| **설정** | 프로필 사진·닉네임·상태 메시지, 친구 ID 복사, 알림 내용 표시, 차단 목록, 공지·약관·처리방침, 광고 제거, 로그아웃·회원 탈퇴 |
| **안전 장치** | 사용자·글·댓글 신고, 사용자 차단(차단한 사람의 메시지·글·댓글은 숨김) |

화면별 동작과 예외 처리는 [features.md](features.md) 에 있습니다.

## 기술 하이라이트

### 1. 서버가 읽지도, 옮겨 붙이지도 못하는 메시지

| 문제 | 해결 | 결과 |
|---|---|---|
| 메시지는 서버를 거쳐 전달되지만 서버가 내용을 보거나 암호문을 다른 방·다른 보낸이로 옮겨 붙여서는 안 된다 | 방마다 대칭 방 키를 두고, 방 키는 멤버의 공개키로 감싸 배포한다(ECIES 계열). 암호문에 방·보낸이·키 세대를 인증 데이터로 묶는다 | 서버에는 암호문만 남고, 옮겨 붙인 암호문은 복호화에 실패한다. 메타데이터처럼 지키지 않는 범위도 문서로 밝혀 두었다 |

### 2. 밀려난 기기가 새 기기의 푸시를 가로채지 않게

| 문제 | 해결 | 결과 |
|---|---|---|
| 한 계정 한 기기 구조에서, 밀려난 이전 기기가 늦게 푸시 토큰을 등록해 새 기기의 토큰을 덮어썼다 | 활성 기기 확인을 통과한 뒤에만 토큰을 등록하고, 토큰 갱신 요청도 같은 확인을 거치게 했다 | 마지막으로 로그인한 기기만 푸시를 받는다. 등록 순서 규칙은 앱 모듈 테스트로 고정한다 |

### 3. 기기 이전 뒤 대화를 못 읽는 계정을 막았다

| 문제 | 해결 | 결과 |
|---|---|---|
| 기기 이전 때 키 설정 파일만 옮겨지고 Keystore 마스터 키는 옮겨지지 않아, 로그인은 되는데 대화를 하나도 못 읽었다 | 백업·기기 이전 규칙에서 DB 와 설정 영역을 통째로 제외했다 | 새 기기는 깨끗한 상태로 시작해 새 키를 만든다. 대가로 알림 내용 표시 같은 설정은 기본값으로 돌아간다 |

### 4. 탈퇴 도중 앱이 꺼져도 반쯤 지워진 계정이 남지 않게

| 문제 | 해결 | 결과 |
|---|---|---|
| 서버 계정이 살아 있는데 기기만 로그아웃되면 다시 로그인하지 못하는 계정이 된다 | 순서를 공용 탈퇴 조정자가 쥐고, 서버 삭제가 성공한 뒤에만 기기 상태와 소셜 연결을 정리한다. 정리 전에 계정을 "주인 미상"으로 먼저 표시한다 | 도중에 꺼져도 다음 실행이 먼저 지운다. 같은 모듈을 같은 개발자의 다른 앱(소곤)도 쓴다 |

## 구조

```mermaid
flowchart TD
    app[":apps:airtalk<br/>앱 조립 · 내비게이션 · DI"]
    subgraph features["feature 모듈 (화면)"]
        splash[splash]
        login[login]
        home[home]
        chat[chat]
        board[board]
        settings[settings]
    end
    domain["core:domain<br/>모델 · 저장소 계약 · 유스케이스"]
    data["core:data<br/>저장소 구현 · 동기화 · 발신 큐"]
    infra["core:database · crypto · remote<br/>Room · 암호화 설정 · Firebase"]
    shared["shared 모듈<br/>E2EE · 동기화 부품 · Firebase · 앱 셸"]
    sdk["공개 SDK<br/>소셜 로그인 · 딥링크 · 권한 · 이미지 압축"]

    app --> features
    app --> data
    app --> sdk
    features --> domain
    data --> domain
    data --> infra
    infra --> shared
```

- 앱 모듈은 조립(DI 바인딩, 딥링크, 내비게이션 그래프)만 하고, 화면은 feature 모듈이 소유합니다.
- 화면은 `core:domain` 계약만 보고 `core:data` 를 모릅니다. `core:domain` 은 Android·Room·Firebase 를 모르는 순수 계층입니다.
- Firebase SDK 타입은 `core:remote` 밖으로 나가지 않고, 암호화 구현은 공용 모듈에 있어 앱은 설정만 줍니다.

계층 경계, 암호화, 동기화, 세션과 탈퇴 설계는 [architecture.md](architecture.md) 에 있습니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| UI | Jetpack Compose, Material 3, 공용 Paper 디자인 시스템(소셜 로그인 버튼 포함) |
| 구조 | 멀티모듈(domain · data 계층 분리), Hilt, Navigation Compose, Kotlin Coroutines / Flow, WorkManager, 공개 SDK [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) (딥링크 검증) |
| 로컬 데이터 | Room + SQLCipher, Paging 3 |
| 암호화 | Tink 기반 공용 E2EE 모듈, Android Keystore |
| Firebase | Auth, Firestore, Realtime Database(읽음 위치), Functions, Cloud Messaging, Storage(프로필 사진), App Check, Crashlytics |
| 로그인 | 공개 SDK [sdk-kotlin-social-login](https://github.com/plumt/sdk-kotlin-social-login) (Google · 카카오 · 네이버), 이메일 |
| 수익화 | AdMob 배너·네이티브·종료 팝업, Google Play 결제 (광고 제거) |
| 품질 | 유닛 테스트(Robolectric · Turbine · MockK), 스크린샷 테스트, 봉투 형식 테스트 벡터, Appium E2E 시나리오 |

## 문서

| 문서 | 내용 |
|---|---|
| [architecture.md](architecture.md) | 계층 경계, 종단간 암호화, 동기화, 세션과 기기, 회원 탈퇴, 빌드·보안, 의존 모듈, 풀었던 문제 |
| [features.md](features.md) | 화면별 동작과 예외 처리 |
