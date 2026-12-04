# shared/feature

여러 앱이 함께 쓰는 기능 모듈 묶음이다. 비즈니스 로직과 화면(Compose UI)을 함께 제공하며, 인프라는 `shared/core` 에 맡긴다. 모듈별 상세는 [feature/](feature/) 아래 문서를 본다.

## 모듈 표

채택 앱의 "8개 앱"은 출시 대상 8개(airtalk, diding, fxrate, lottomate, lunar, moduta, qrscanner, sogon) 전부를 뜻한다. inventory 는 비출시 견본 앱이다.

| 그룹 | 모듈 | 목적 | 채택 앱 | 상세 |
|---|---|---|---|---|
| app-update | `app-update` | 버전 API(대체 출처 Remote Config)로 강제 업데이트·점검 안내 판정, 외관 교체형 안내 다이얼로그 | 8개 앱 | [app-update](feature/app-update.md) |
| | `splash-base` | 스플래시 상태홀더·화면 공통 뼈대 | 8개 앱 상속 | |
| | `security-root` | 루팅 흔적 검사(값싼 1차 필터) | 출시 앱 없음(inventory) | |
| lock | `lock-api` / `lock-impl` / `lock-ui` | 앱 잠금(패턴·PIN·생체) 계약 / 저장·해시·생체 인증 / 화면 | sogon, inventory | [lock](feature/lock.md) |
| notification | `notification-inbox-api` / `-impl` | 알림함 계약 / 저장·수신 | lottomate, lunar, sogon | [notification](feature/notification.md) |
| | `notification-inbox-ui` | 알림함 화면 | lottomate, lunar | |
| | `notification-settings` | FCM 토픽 토글 UseCase | lottomate, lunar | |
| image | `image-picker` | 갤러리 선택 후 축소 디코딩, 또는 Uri 만 전달 | qrscanner, airtalk, lottomate, sogon | [image](feature/image.md) |
| | `image-saver` | MediaStore 로 PNG 저장 | qrscanner, sogon | |
| | `share` | FileProvider 이미지 공유 인텐트 | qrscanner | |
| 계정 | `account-deletion` | 회원 탈퇴 대화상자와 상태 전이 뷰모델 | airtalk, sogon | [account-deletion](feature/account-deletion.md) |
| UI 컴포넌트 | `chart` | 월별 꺾은선·막대 차트 | sogon, lottomate | [ui-components](feature/ui-components.md) |
| | `coachmark` | 스크림·구멍·말풍선 안내 오버레이 | 출시 앱 없음(inventory) | |
| | `onboarding` | 스와이프 온보딩 화면 | 출시 앱 없음(inventory) | |
| | `legal` | 약관 화면과 표시 방식 포트 | lottomate 를 뺀 7개 앱 | |
| | `notice` | 공지사항 목록·설정 행 배지·정책 변경 팝업·시작 팝업 | 8개 앱 | |
| | `permission-notice` | 접근권한 사전 고지 화면과 최초 1회 게이트 | fxrate 를 뺀 7개 앱 | |
| | `remove-ads` | 설정 화면용 "광고 제거"·"구매 복원" 행 | 8개 앱 | |
| | `oss-licenses` | 오픈소스 라이선스 화면 | 8개 앱 | |
| | `settings-ui` | 설정·더보기 화면 골격 | 8개 앱 | |
| | `webview` | 범용 WebView 화면 | 8개 앱 | |

총 24개 Gradle 모듈이다.

### 공개 SDK 로 옮긴 모듈

| 이전 그룹 | 처리 | 지금 쓰는 것 |
|---|---|---|
| QR 스캔·생성(5개) | 2026-11 에 공개 SDK 로 옮기고 저장소에서 삭제 | [sdk-kotlin-qr](https://github.com/plumt/sdk-kotlin-qr) — qrscanner 와 lottomate 일부 화면이 사용 |
| 소셜 로그인(`social-login-core`·`-base`·`-google`·`-kakao`·`-naver` 5개) | airtalk 이 2026-11 에 SDK 로 옮기고(sogon 은 처음부터 SDK), 마지막 소비처였던 inventory 탐침 연결을 끊어 2026-12 에 삭제 | [sdk-kotlin-social-login](https://github.com/plumt/sdk-kotlin-social-login)(Maven Central `net.plumt.sociallogin`) — airtalk, sogon 이 필요한 수단만 붙여 조립 |

소셜 계정 연결 해제·재인증의 공용 구현은 `shared/core` 의 `social-account` 가 SDK 위에 얹는다.

## 공통 패턴

- **api / impl / ui 분리**: 저장·수신 등 무거운 의존이 있는 기능은 계약(`-api`), 구현(`-impl`), 화면(`-ui`)으로 나눈다. api 는 Room·KSP·Hilt·SDK 를 끌어오지 않아 배지나 적재처럼 일부만 필요한 소비자가 가볍게 쓴다. 화면은 계약만 의존하고 구현 바인딩은 앱이 함께 넣어 붙인다. (lock, notification-inbox)
- **구현 라이브러리는 `implementation`**: `api` 로 선언하면 소비자에게 전파되므로, 계약 모듈이 노출해야 하는 타입(`Flow`, `FragmentActivity` 등)만 `api` 로 둔다.
- **포트와 슬롯**: 문구·이미지·저장 여부는 모듈이 갖지 않고 호출부가 주입한다(`legal`, `onboarding`, `coachmark`, `account-deletion` 의 경고 문구). 열람 여부·탈퇴 순서 같은 앱별 동작은 포트 인터페이스만 두고 구현은 앱이 한다.
- **교차 참조 가드**: 서로 다른 그룹의 shared-feature 를 직접 참조하면 빌드가 막는다. 같은 그룹 안(예: `lock-impl` → `lock-api`)은 허용한다. 조합(예: 약관 URL이면 webview, 아니면 내장 화면)은 앱의 NavGraph 가 한다.
- **규약 플러그인**: 화면 모듈은 `convention.feature` 가 `presentation-base`·`ui-base`·`designsystem` 을 붙여 준다. 계약·구현 모듈은 `convention.android.library`(+ `convention.android.hilt`)를 쓴다. 버전은 Version Catalog 로만 참조한다.
- **MVI 상태홀더**: 화면은 `state` 와 `onIntent` 단일 진입점을 쓰고, 처리 함수는 `private` 으로 둔다. 재시도 전에 사라지면 안 되는 문구는 1회성 효과가 아니라 상태에 둔다.
- **취소 전파**: 넓은 `catch` 의 첫 줄에서 `rethrowIfCancellation()` 을 호출해 코루틴 취소를 실패로 바꾸지 않는다.
- **실패는 값으로**: 버전 확인의 `FetchFailed`, 저장·공유 계열의 실패 `Result` 처럼 예외 대신 값으로 돌려줘 호출부 분기를 단순하게 한다. 모듈은 보고하지 않고, 값을 받은 경계(Activity·ViewModel)가 보고한다.
- **모듈 문서**: 각 모듈은 얇은 `AGENTS.md` 와 `docs/`(API, DESIGN, CAVEATS, DECISIONS 등)를 갖는다.
