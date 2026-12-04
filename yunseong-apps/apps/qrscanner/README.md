# QR Scanner (큐링, Q-RING)

## Basic Information

- **App Name**: 큐링 (Q-RING)
- **Package ID**: `com.plumt.qrscanner`
- **Version**: 1.0.6 (versionCode 7)
- **Min SDK**: 29
- **Target SDK**: 36
- **Status**: Google Play 내부 테스트 트랙 배포 중. 운영 빌드 최신은 1.0.5(6)(2026-12-02), 개발 빌드 최신은 1.0.6(7)(2026-12-03). 프로덕션 트랙은 아직 출시 전이라 공개 스토어 링크가 없다

상세 설계는 [architecture.md](architecture.md) 를 본다.

## Description

큐링은 QR 코드 스캔·생성·기록을 홈 하나에서 여는 독립 앱이다. 하단 탭은 없고, 기록·설정은 홈 머리 버튼, 만들기는 홈 타일에서 홈 위로 쌓인다. 스캔·생성·판별은 직접 만든 공개 QR SDK(`net.plumt.qr`)로 하고, 앱은 화면·기록 저장·링크 안전 확인을 맡는다. 앱 모듈은 조립만 하고 화면은 앱 전용 feature 모듈에 있다.

## Features

- **홈**: 날짜·「큐링」 머리와 기록·설정 원형 버튼, 가장 최근에 읽거나 만든 QR 을 보여 주는 큰 티켓, 「QR 스캔 | 사진에서 읽기」 막대, 만들기 타일(링크·Wi-Fi·연락처·텍스트·전체). 홈에서는 카메라를 켜지 않는다
- **스캔**: 「QR 스캔」을 누르면 권한을 확인한 뒤 전체 화면 스캔이 열린다. 화면 위 버튼은 손전등 하나이고 닫기는 뒤로 가기, 확대는 핀치다. 인식한 QR 마다 둥근 테두리와 꼬리표(종류·주소·열기)를 그리고, 누른 QR 의 결과만 연다. 아래 막대는 먼저 잡힌 QR 을 연다
- **사진에서 읽기**: 사진 속 코드가 하나면 바로 열고, 여러 개면 사진 위에서 고르게 한다(첫 코드를 자동으로 열지 않는다). 카메라와 같은 형식(QR·상품 바코드)을 읽는다
- **결과 시트**: 종류별 주 동작(열기·전화·문자·메일·지도·캘린더 추가, 텍스트는 복사)과 복사·공유·다시 스캔. 링크는 안전 확인 칸(확인 중·안전·주의·위험·확인 불가)을 두고, 그 밖에는 공개 Wi-Fi·060 유료 번호·지난 일정·OTP 등록처럼 주의가 필요할 때만 안내 칸을 둔다
- **링크 안전 확인**: 기기 규칙(단축 주소·http·IP 주소·퓨니코드)으로 「주의」를 바로 보이고, 단축 주소는 도착 주소까지 따라가 함께 본다. 서버 함수를 거친 Google Web Risk 조회가 위협을 찾으면 「위험」으로 바꾸고 주 버튼을 「열지 않기」로 둔다. 조회하지 못하면 규칙 판정만 남기고 「확인됨」이라 말하지 않는다
- **만들기**: 여덟 종류(링크·텍스트·Wi-Fi·연락처·전화·문자·메일·일정)를 종류별 입력으로 만들고, 만든 QR 화면에서 전경·배경 색, 로고, 저장 크기(512·768·1024px)를 정한다. 갤러리 저장(저장소 권한 불필요)과 공유
- **기록**: 「전체·읽은 것·만든 것」 보기와 날짜별 묶음 카드. 누르면 읽은 것은 결과 시트, 만든 것은 만든 QR 화면을 연다. 길게 누르면 상세 시트(동작·즐겨찾기·다시 만들기·복사·삭제). 즐겨찾기 화면, 조회 실패 재시도
- **설정**: 읽기 설정(읽으면 진동, 읽은 QR 기록에 남기기), 공지사항, 문의, 약관·처리방침, 개인정보 옵션(필요할 때만), 오픈소스 라이선스, 버전, 기록 전체 삭제
- **광고**: AdMob 배너·기록 목록 네이티브·종료 팝업. 설정 화면에 광고 제거·구매 복원 행은 두지 않는다
- **시작 관문**: 스플래시의 버전 확인(실패 시 진행 차단), 접근권한 안내, 정책 변경 팝업

## Dependencies

### App-specific Modules (9개)
- `:apps:qrscanner` — 조립 전용
- `feature:splash` · `home` · `history` · `more` · `generator`
- `core:history` (기록 모델·암호화 Room 저장소·읽기 설정) · `core:ui` (기록 줄·종류 아이콘·확인 대화상자·타입별 액션) · `core:demo-seed` (촬영용 데이터, debug 전용)

### Shared Modules
- `app-shell`, `ui-base`, `app-update`, `notice`, `permission-notice`, `remove-ads`, `settings-ui`, `oss-licenses`
- `image-picker`, `image-saver`, `share`, `webview`, `legal`
- `common:permission`, `common:database`, `common:admob`, `common:billing`, `designsystem`(Paper)
- `firebase:crashlytics`, `firebase:app-check`, `fundamental:common`

### 외부 SDK·서비스
- **QR SDK** `net.plumt.qr` (스캔·생성·판별), **권한 SDK** `net.plumt.permission`
- **Firebase**(앱 전용 프로젝트): Crashlytics, App Check, 버전 확인 API, 링크 안전 확인 함수(Web Risk 프록시). 서버 쪽은 별도 저장소에서 관리하고 Web Risk 키는 서버만 갖는다
- **AdMob**, **Google Play 결제** 모듈(연결만 돼 있고 설정 화면에 판매 행은 없다)

## Build Configuration

플레이버(`dev`, `prod`)·서명·빌드 타입은 Convention Plugin 이 만들며 앱은 재선언하지 않는다. 설정 값은 저장소에 두지 않고 빌드 때 NDK 로 구워 넣는다. 운영 릴리스는 약관·처리방침 주소나 운영 광고 키가 비면 빌드 전 검증에서 멈춘다.

```bash
./gradlew :apps:qrscanner:assembleDevDebug     # dev 디버그
./gradlew :apps:qrscanner:assembleProdRelease  # 운영 릴리스
./gradlew :apps:qrscanner:installDevDebug      # 기기 설치
```

운영 플레이버 AAB 는 Jenkins 가 Play 내부 테스트 트랙에 올리고, 개발 플레이버는 Firebase App Distribution 으로 나간다.

## Testing

```bash
./gradlew :apps:qrscanner:testDebugUnitTest    # 유닛·Robolectric 테스트
```

딥링크 화이트리스트와 라우터 매핑의 일치, 기존 기록 DB 를 그대로 여는지(스키마 호환), 화면별 레이아웃 안정성과 시안 대조용 렌더를 테스트로 고정한다. E2E 는 testTag 기반 Appium 하네스를 쓰며 dev 플레이버 고정이다. debug 빌드에만 인식 결과를 주입하는 진입점이 있어 카메라 없이 결과 시트를 검증한다.

## Architecture 요약

- **UI**: Jetpack Compose, 공용 Paper 디자인 시스템 위의 밝은 단일 테마(시스템 다크 모드를 따르지 않음). 강조색은 깊은 자두색 하나
- **DI**: Hilt
- **Navigation**: 공용 앱 셸(`ShellHostActivity`)이 테마·관문·딥링크를 파생하고 앱은 NavGraph 만 넘긴다. 셸 탭은 홈 하나라 나머지 화면은 홈 위에 쌓인다
- **Data**: SQLCipher 로 암호화한 Room
- **Build System**: Convention Plugins + Version Catalog
