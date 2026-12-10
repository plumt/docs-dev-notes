# shared/core/common

58개 모듈. Gradle 경로는 `:shared:core:common:<이름>` 입니다. 공통 규약은 [../core.md](../core.md) 를 봅니다.

## 요약 표

| 모듈 | 목적 | 핵심 기술 | project 의존 |
|---|---|---|---|
| account-deletion-core | 계정 탈퇴 순서 조정자와 앱 포트(데이터 삭제, 로컬 정리, 소셜 해제, 재인증) | 코루틴 | 없음 |
| admob | 공개 광고 SDK 위의 얇은 어댑터 (배너, 네이티브, 종료 팝업, 동의) | `net.plumt.ads`, Compose | designsystem, fundamental/common |
| admob-testing | 광고 유무 화면 캡처 헬퍼와 보상형 광고 테스트 더블 (`testImplementation` 전용) | Roborazzi, Robolectric | admob |
| air-quality | 에어코리아 실시간 대기질 조회 | Retrofit, Gson, Hilt | network |
| analytics | 분석 이벤트 계약과 방송 Registry | Hilt Multibinds | 없음 |
| app-shell | 바텀 탭 바, Scaffold 셸, 딥링크 호스트, 셸 명세로 배선을 파생하는 셸 호스트 | Compose, Navigation | navigation-base, designsystem, fundamental/common |
| astro-event | KASI 천문현상 일정과 해설 | Retrofit, 문자열 파서 | network |
| backoff | 지수 백오프 간격 계산과 재시도·재구독 루프 | 코루틴 | 없음 |
| backup | zip 백업과 검증, 복원 | JDK zip, 체크섬, 코루틴 | 없음 |
| billing | Play 결제 기반 "광고 제거" 구매·보유 판정 | Play Billing, Hilt | fundamental/common |
| calendar | 시스템 캘린더 삽입 화면 호출과 월 달력 이동 한계 규칙 | Intent.ACTION_INSERT, 순수 함수 | fundamental/common |
| chart | 월별 꺾은선·막대 차트 | Vico, Compose | designsystem |
| clipboard | 클립보드 복사와 피드백 필요 여부 | ClipboardManager | 없음 |
| cloud-sync | 로컬 우선 앱의 암호화 클라우드 동기화 엔진, 병합 규칙, 사진 저장소, 탈퇴 삭제 포트 | WorkManager, 코루틴 | fundamental/common |
| coachmark | 스크림·구멍·말풍선으로 UI 요소를 단계 안내하는 오버레이 | Compose | designsystem |
| connectivity | 네트워크 상태 Flow 와 배너용 끊김 유예 연산자 | ConnectivityManager, Flow | 없음 |
| crypto-e2ee | 종단간 암호화 봉투·키 금고 | Tink, Android Keystore | fundamental/common |
| daily-reminder | 하루 한 번 조건부 리마인드 골격(알람 예약, 재부팅 재예약) | AlarmManager, 코루틴 | fundamental/common, fundamental/alarm |
| database | 암호화 Room 팩토리 | Room, SQLCipher, Keystore | fundamental/common |
| delta-sync | 커서 기반 증분 동기화 루프 | 코루틴 | 없음 |
| demo-seed | 스크린샷 촬영용 데이터 주입 포트와 debug 전용 수신기 | 코루틴 | 없음 |
| designsystem | 테마 토큰과 공통 컴포넌트 | Compose Material3 | 없음 |
| device-session | 한 번에 한 기기만 쓰게 하는 단일 활성 기기 세션 포트·인계 규칙·매니저 | lifecycle-process, 코루틴 | fundamental/common |
| favorites | 즐겨찾기 포트와 순서 계산 | 순수 Kotlin | 없음 |
| growth | 키우기 규칙(점수→단계, 쉬는 날, 시듦, 하루 인정 상한) | 순수 Kotlin | 없음 |
| growth-splash | 스플래시 → 홈 단계 성장 전환 층 | Compose, SplashScreen | 없음 |
| image-picker | 갤러리 선택 후 축소·EXIF 방향 보정 디코딩, 또는 Uri 만 전달 | Photo Picker, ExifInterface | 없음 |
| image-saver | Bitmap 을 MediaStore 로 PNG 저장 | MediaStore, 코루틴 | fundamental/common |
| image-thumbnail | 카메라 사진의 EXIF 방향 읽기와 비트맵 회전 | ExifInterface, Bitmap | 없음 |
| location-provider | 현재 GPS 위치 1회 조회 | Play Services Location, 코루틴 | 공개 권한 SDK, fundamental/common |
| mood-stats | 기분 5단계 척도와 기록 집계 | 순수 Kotlin | period-stats |
| moon-viewing | 달 보기 좋음 판단 | 순수 규칙 | weather-kma, 공개 달 계산 SDK |
| navigation-base | 딥링크 라우터의 Compose 구현, 하단탭 표시 상태, 셸 오버레이·관문 포트 | Navigation Compose, Hilt | 공개 딥링크 SDK, fundamental/common |
| network | OkHttp, Retrofit 공용 인프라 | OkHttp, Retrofit, Hilt | fundamental/common |
| outbox | 멱등 ID 전송 대기열과 재시도 | 코루틴 | 없음 |
| paging | Paging3 기본값과 목록 상태 분기 | Paging3, Compose | designsystem |
| period-stats | 연속 기록(스트릭)과 월 단위 합·누적 계산 | 순수 Kotlin | 없음 |
| permission | 공개 권한 SDK 의 Hilt 연결 | `net.plumt.permission`, Hilt | fundamental/common |
| recurrence | 매일·매주·매월 반복 규칙과 다음 발생 시각 | 순수 Kotlin | 없음 |
| search | 검색 디바운스, 최근 검색어 계약, 낱말 일치·기간 필터 규칙 | Flow, 순수 함수 | 없음 |
| service-day | 자정이 아닌 시각에 바뀌는 운행일(영업일) 달력 | 순수 Kotlin | 없음 |
| settings-ui | 설정·더보기 화면 골격과 "정보" 섹션·문의하기 행 | Compose, Material Icons | designsystem, fundamental/common |
| share | FileProvider 이미지 공유 인텐트 | FileProvider | 없음 |
| social-account | 소셜 계정 연결 해제와 재로그인 재인증 공용 구현 | `net.plumt.sociallogin`, Firebase Auth·Functions | account-deletion-core, fundamental/common, firebase/core·auth·functions |
| text-proofread | 온디바이스 한국어 문장 다듬기 | ML Kit GenAI Proofreading | 없음 |
| theme-mode | 라이트, 다크, 시스템 모드 계약 | 열거형, 포트 | 없음 |
| threshold-alert | 히스테리시스 임계값 알림 판정 | 순수 Kotlin | 없음 |
| theme-meadow | 가족 앱이 고르는 공용 테마 Meadow(물 주는 아침). 히어로 언덕·날짜 원·기분 칩 | Compose | designsystem |
| theme-stem | 가족 앱이 고르는 공용 테마 Stem(한 줄기 일기). 줄기 타임라인·단계 행·달력 날짜·막대·줄 노트 | Compose | designsystem |
| time-capsule | 타임캡슐 엔진(여는 날·열림 규칙과 열림 알림) | AlarmManager, lifecycle | fundamental/common, fundamental/alarm |
| transaction | 여러 쓰기를 한 DB 트랜잭션으로 묶는 포트와 Room 구현 | Room | 없음 |
| ttl-cache | 수명이 있는 메모리 캐시와 부재 캐시 | 코루틴 | fundamental/common |
| ui | 앱 공통 Compose 컴포넌트 | Compose, Material3 | fundamental/common, designsystem, navigation-base |
| ui-base | presentation-base 의 Compose 골격과 스플래시 → 홈 전환 창구 | Compose, lifecycle-compose | presentation-base, designsystem |
| weather-kma | 기상청 단기예보 | Retrofit, 격자 변환 | network |
| widget-base | Glance 홈 위젯 공통 골격 | Glance | designsystem |
| wikipedia | 위키백과 첫 단락 요약 | Retrofit | network |
| write-coalescer | 키별 단조 증가 쓰기 합치기 | 코루틴 | fundamental/common |

서버 시각 보정을 맡던 `time-sync`, 딥링크 계약 `deeplink`, 인앱 리뷰 시점 판정 `review-prompt` 는 2026-12 에 공개 SDK(`net.plumt.time`, `net.plumt.deeplink`, `net.plumt.growth`)로 옮기고 삭제했습니다([../core.md](../core.md) 의 "공개 SDK 로 옮긴 기능").

`chart`, `coachmark`, `image-picker`, `image-saver`, `settings-ui`, `share` 6개는 2026-12 에 `shared/feature` 에서 옮겨 왔습니다(아래 "화면 부품"). 배치 기준을 화면 유무에서 토대 성격으로 바꾼 결과이며, 패키지도 `com.yunseong.core.*` 로 바뀌었습니다. 규약 플러그인은 `convention.feature` 대신 `convention.android.library` 와 필요할 때 `convention.android.compose` 를 쓰고, 그동안 `convention.feature` 가 붙여 주던 `designsystem` 은 필요한 모듈이 직접 선언합니다.

## 인프라와 데이터

- **network**: 앱 전체가 공유하는 OkHttp 클라이언트와 Retrofit 팩토리, 표준 결과 타입을 둡니다. 인증 헤더 등 세 인증 포트는 `@BindsOptionalOf` 로만 선언해 기본 구현 없이 앱이 선택적으로 채우며, 셋 다 비면 클라이언트를 건드리지 않습니다. baseUrl 은 호출부가 넘기고, 본문 로깅은 debug 빌드에서만 켭니다. 취소 예외는 `rethrowIfCancellation()` 으로 전파합니다.
- **database**: Keystore 로 키를 관리하는 암호화 Room 데이터베이스 팩토리입니다. DB 이름당 한 번만 `createDatabase` 를 부르고 싱글턴으로 공유합니다. 마이그레이션을 먼저 작성하고, 키 획득이 복구 불가로 실패할 때만 열 수 없는 파일을 버리므로(일시 실패는 지우지 않고 던짐) 캐시가 아닌 데이터는 재동기 수단을 함께 둡니다.
- **backup**: 파일을 zip 으로 묶어 스트림에 내보내고, 버전과 체크섬 검증을 통과한 뒤에만 되돌려 씁니다. 교체 직전 사본을 남기고 실패하면 롤백합니다. DB, DataStore 지식은 `BackupSource` 구현부가 갖고 SAF 는 직접 부르지 않아(스트림과 경로만 받음) 의존이 없습니다.
- **connectivity**: 기본 네트워크 하나를 보고 온라인 여부, 연결 종류, 계량 여부를 `Flow` 로 냅니다. 온라인 판정에 검증 능력을 포함해 캡티브 포털을 온라인으로 보지 않습니다. 오프라인 배너용으로 잠깐의 끊김을 감추는 `debounceOffline` 연산자도 둡니다.
- **clipboard**: 텍스트를 복사하고 피드백 표시 필요 여부를 반환합니다(플랫폼이 자체 안내를 띄우는 버전 판별). 민감 정보는 `sensitive` 플래그로 표시합니다.
- **crypto-e2ee**: 종단간 암호화 계약과 Tink 기반 구현입니다. 앱별 봉투 이름공간과 Keystore 별칭은 `E2eeConfig` 로 주입받습니다.
- **delta-sync**: 커서로 이어 받는 증분 조회 루프와, 커서가 전진하지 않을 때 멈추는 진행 없음 가드를 둡니다.
- **outbox**: 멱등 ID 를 가진 전송 대기열의 상태 전이, 재시도 한도, 전송 중 상태 복구를 맡습니다.
- **write-coalescer**: 키별로 값이 커지기만 하는 쓰기(읽음 표시 등)를 디바운스하고 최소 간격과 실패 재시도로 합쳐 씁니다.
- **billing**: Play 결제로 "광고 제거" 1회 상품의 구매·보유를 판정해 7개 앱(Sogon, Inventory 제외)에 공급합니다. 광고 노출 판단은 `adsVisible` 하나로 하며, 보유 판정의 정본은 Play 의 구매 조회이고 캐시는 오프라인 폴백일 뿐입니다. 구매는 반드시 승인합니다. 판매 스위치가 꺼져 있으면(기본값) Play 결제 구현을 만들지 않습니다. 화면은 `shared/feature/remove-ads` 가 맡습니다.
- **admob-testing**: 광고가 있는 화면과 없는 화면을 같은 규격으로 캡처하는 테스트 헬퍼와 보상형 광고 테스트 더블입니다. 앱 코드가 아니라 테스트에서만 의존합니다.
- **calendar**: 런타임 권한 없이 시스템 캘린더 앱의 이벤트 삽입 화면을 `Intent.ACTION_INSERT` 로 띄웁니다. 앱이 없을 때의 `ActivityNotFoundException` 은 실패 결과로 돌려줍니다. 월 달력 화면이 쓰는 칸 계산과 이동 한계 규칙도 현재 시각을 읽지 않는 순수 함수로 둡니다.

## 공공 API 클라이언트 (모두 network 위에 구현)

- **weather-kma**: 기상청 단기예보를 격자 단위로 받아 시간별 하늘상태, 강수, 기온으로 변환합니다. 앱은 서비스 키(한정자)나 프록시 바인딩 중 하나를 고릅니다(Lunar 는 프록시). 발표 시각 선택은 한 함수로 모았으며, 응답은 문자열로 받아 전용 파서로 해석합니다.
- **air-quality**: 에어코리아 측정소별 실시간 대기질을 `AirQualityInfo` 로 돌려주는 data, domain 모듈입니다. 키와 baseUrl 은 앱이 한정자로 제공합니다. 화면은 없습니다.
- **astro-event**: 한국천문연구원 천문현상 API 에서 한 달치 해설과 일정을 받아 종류별로 분류합니다. 키 또는 프록시 중 하나를 앱이 고릅니다. 일시적 실패만 재시도하고, 발표 전 달(빈 응답)은 캐시하지 않으며, 실패는 `AstroEventException` 하나로 던집니다.
- **wikipedia**: 한국어 위키백과 문서의 첫 단락 요약으로 용어 설명을 제공합니다. 동음이의, 없는 문서는 `null` 이며, 표시 시 출처, 라이선스, 원문 링크를 함께 둬야 합니다. 요청에는 ASCII 로만 구성한 User-Agent 가 필요합니다.
- **moon-viewing**: weather-kma 예보와 공개 달 계산 SDK 의 위치 타입을 받아 달을 볼 시각의 하늘상태, 강수로 "좋음, 구름 사이로, 어려움" 판단을 냅니다. 문구는 두지 않고 예보 실패는 `null` 입니다.

## 광고, 분석, 알림 판정

- **admob**: 광고 로직은 공개 SDK [sdk-kotlin-ads](https://github.com/plumt/sdk-kotlin-ads) 로 옮겼고, 이 모듈은 앱이 쓰던 배너·네이티브·종료 팝업·동의 API 를 그대로 유지하는 어댑터만 남았습니다. 덕분에 SDK 로 옮기는 동안 앱 코드는 바뀌지 않았습니다. 광고 결함은 이 모듈이 아니라 SDK 에서 고칩니다.
- **analytics**: 이벤트 타입 계약(`AnalyticsLogger`)과 이를 방송하는 Registry 만 둡니다. SDK 연동은 앱이 만들어 `@Binds @IntoSet` 으로 등록하고, 문자열 기반 `logEvent(name, params)` 를 금지해 오타를 컴파일로 잡습니다.
- **threshold-alert**: 히스테리시스가 붙은 순수 임계값 판정만 담습니다. 도메인 어휘 없이 문자열 키 하나로 대상을 다루며 경계값은 포함입니다. 서버 구현과 짝으로 변경합니다.
- **location-provider**: 현재 GPS 위치를 1회 조회하며 실패는 `LocationResult.Failure` 로 돌려줍니다. 권한 확보는 공개 권한 SDK 에 위임하고, 권한 확보와 조회를 한 번에 하는 `RequestCurrentLocationUseCase` 도 둡니다. 지역 이름은 시도, 시군구까지만 만듭니다(위치 과노출 방지). Lunar, Moduta, Sogon 이 사용합니다.

## 공용 순수 로직 (앱 중복 구현 승격)

여러 앱이 각자 구현하던 로직을 2026-11 에 공용 모듈로 올리고 앱 구현을 교체했습니다. "두 번째 앱이 필요로 할 때 승격한다"는 원칙을 따른 결과입니다.

- **recurrence**: 반복 일정의 다음·직전 발생 시각과 남은 시간 분해. 알람 앱(Diding), 로또 카운트다운(Lottomate), Moduta 가 씁니다.
- **backoff**: 재시도 간격 계산과 재시도·재구독 루프. 환율 동기화, 채팅 재연결이 씁니다.
- **transaction**: 여러 테이블 쓰기를 한 트랜잭션으로 묶는 포트. 도메인 계층은 Room 을 모르고 포트만 봅니다.
- **ttl-cache**: 수명이 있는 단일 값 캐시와 "없음"을 기억하는 부재 캐시. 같은 조회가 반복되는 네트워크 호출을 줄입니다.
- **period-stats**: 기간 번호로 세는 연속 기록과 월 단위 합계. mood-stats 의 평균 반올림도 이 모듈을 씁니다.
- **service-day**: 자정이 아닌 시각에 하루가 바뀌는 운행일 달력. 막차 시간대 처리에 씁니다.

모두 Android 의존이 없거나(순수 Kotlin) 최소라 단위 테스트로만 검증합니다.

## 동기화와 계정 엔진 (서버 구현은 firebase 그룹)

엔진과 규칙은 Firebase·Room·앱 엔티티를 모르게 두고, 서버 쪽은 포트로 받습니다. Firebase 구현은 [firebase](firebase.md) 의 `*-firebase` 모듈에 있습니다.

- **cloud-sync**: 로컬 우선 앱의 클라우드 동기화 엔진입니다. 병합 기준은 마지막 수정 시각 하나이고, 본문은 봉인해 올려 평문을 서버·로그에 보내지 않습니다. 다만 데이터 키를 서버에 두므로 종단간 암호화(E2EE)는 아니며, 이 사실을 설계 문서와 사용자 방침에 남깁니다. 재시도는 WorkManager 워커가 맡고 실패 보고는 워커 경계 한 곳에서 합니다.
- **device-session**: 한 계정을 한 번에 한 기기에서만 쓰게 하는 세션 포트와 인계 규칙입니다. 인계 판정은 한 함수에 모으고, 서버 구현은 읽기-판정-쓰기를 트랜잭션 안에서 합니다. 기기 식별값은 설치별 무작위 값이라 하드웨어 식별자를 쓰지 않습니다. 세션을 열기 전에 다른 기기 세션이 있는지 먼저 물어야 하는 앱을 위해, 세션을 쓰지 않고 읽기만 하는 조회(`peekOtherDevice`)도 둡니다.
- **account-deletion-core**: 계정 탈퇴 순서를 조정합니다. 서버 데이터 삭제가 끝나기 전에는 기기 상태와 소셜 연결을 건드리지 않고, 삭제는 멱등입니다. 성공 뒤 정리 실패는 보고서로 올려 화면 경계가 보고합니다. Android·Firebase 타입이 없습니다.
- **social-account**: 소셜 로그인 SDK 로 연결 해제와 같은 계정 재인증을 구현해 탈퇴 포트를 채웁니다. 앱별 키와 수단 설정은 앱이 조립해 넘깁니다. AirTalk, Sogon 이 씁니다.

## 기록 앱 엔진 (현재 Sogon 이 사용)

Sogon(2026-11-28 추가)을 만들며 앱에 묶이지 않는 규칙을 공용으로 뺐습니다. 모두 문구·이름·그림은 앱이 넘기고 모듈은 값과 규칙만 갖습니다.

- **growth**: 키우기 규칙의 순수 계산입니다. 점수에서 단계를, 쉬는 날·목마름·시듦과 하루 인정 상한을 계산합니다. 시들어도 점수는 줄지 않고, 시든 정도에 따라 되살리는 물 횟수(1·2·3번)가 정해집니다. 날짜는 epochDay, 단계는 번호이고 앱 상수는 생성자로만 받아 잘못된 값은 앱 시작 때 드러납니다.
- **growth-splash**: 시스템 스플래시에서 홈으로 넘어갈 때 단계 프레임을 차례로 그리다 멈출 단계에서 멈추고, 그 모양을 홈의 대상 슬롯 자리로 이어 줍니다. 움직임 줄이기 설정이면 그리지 않고 바로 끝냅니다.
- **mood-stats**: 기분 5단계 값과 색, 시간대 구분, 분포·비교·평균을 집계합니다. 평균은 정수 연산으로만 구해 기기마다 반올림이 갈리지 않게 합니다.
- **time-capsule**: 여는 날·열림·D-N 규칙과 열림 알림(알림함에 한 번만, 가장 가까운 한 건만 알람 예약)을 맡습니다. 저장소·문구·알림 모양은 앱 포트입니다.
- **daily-reminder**: 하루 한 번 조건부 리마인드의 골격입니다. 시각·하루 한 번·늦은 울림 건너뛰기 규칙을 한 곳에 두고, 알람 예약과 재부팅 뒤 재예약을 맡습니다. 정확 알람 권한이 없으면 허용 창이 있는 비정확 알람으로 내려갑니다. 무엇을 알릴지는 앱 포트가 정합니다.
- **text-proofread**: ML Kit GenAI Proofreading 으로 기기 안에서 한국어 문장을 다듬습니다. 글을 서버로 보내지 않고, 지원하지 않는 기기는 예외 대신 "사용 불가" 상태로 알려 앱이 버튼을 숨깁니다.
- **image-thumbnail**: 카메라 사진의 EXIF 방향을 읽고 비트맵을 돌립니다. 읽기 실패는 기본 방향으로 봅니다. 썸네일 생성 자체는 공개 이미지 압축 SDK 가 하므로 이 모듈에 없습니다.

## 개발 지원

- **demo-seed**: 스토어 스크린샷 촬영용 데이터를 넣는 포트와 debug 빌드 전용 수신기입니다. 앱마다 `core:demo-seed` 가 이 포트를 구현하고 debug 에만 의존하므로 운영 APK 에는 들어가지 않습니다.
- **permission**: 권한 처리는 공개 SDK [sdk-kotlin-permission](https://github.com/plumt/sdk-kotlin-permission) 으로 옮겼고, 이 모듈은 SDK 진입점(`PermissionManager`) 하나를 Hilt 에 바인딩하고 앱 시작 때 만듭니다. 앱은 의존만 추가하면 됩니다.

## 포트 계약 (구현은 앱)

- **favorites**: 대상 타입과 무관한 즐겨찾기 포트와 순서 계산 함수. Room 은 제네릭 DAO 가 불가능해 저장소는 앱이 구현합니다.
- **theme-mode**: 라이트, 다크, 시스템 모드와 해석 함수. 저장은 `ThemeModeStore` 포트, 시스템 모드 값은 파라미터로 받습니다.
- **search**: 검색 디바운스, `RecentSearchStore` 포트, 일치 구간 계산과, 기록 검색용 낱말 일치·기간 필터·결과 글 조각·날짜 묶음 규칙. 규칙은 현재 시각과 앱 모델을 모르고(앱이 람다로 값을 꺼내 줌) Compose 도 의존하지 않습니다. UI 는 designsystem 컴포넌트를 조합합니다.

## 딥링크와 내비게이션

딥링크의 파싱, 화이트리스트 검증, 발신자 신뢰 수준 판정은 공개 SDK [sdk-kotlin-deeplink](https://github.com/plumt/sdk-kotlin-deeplink) 가 맡습니다(옛 `deeplink` 모듈은 2026-12 삭제). 이 계층은 Compose 와 Navigation 에 닿는 부분만 둡니다.

- **navigation-base**: 딥링크 SDK 계약의 Compose 측 구현이며 SDK 를 `api` 로 노출해 소비 앱이 따로 선언하지 않아도 되게 합니다. 파싱·신뢰 판정은 하지 않습니다(SDK 가 이미 마침). 링크 대기열은 SDK 의 소비 함수로 화면이 재개된 동안에만 꺼내고, 라우터의 이동은 동기로 끝냅니다(취소되면 SDK 가 되돌려 다시 처리). 딥링크 라우터와 화면 자가등록(`FeatureDestinationModule` 의 멀티바인딩)을 제공하고, 중복 route 는 예외로 알립니다. 하단탭 표시 상태와, NavHost 밖에 그리는 셸 오버레이·시작 관문 포트도 둡니다.
- **app-shell**: `BottomNavDestination` 데이터로 받는 바텀 탭 바, Scaffold 셸, `DeepLinkHostActivity` 와 라우터 별칭 바인딩을 제공합니다. 앱이 셸 명세(`AppShellSpec`) 하나만 선언하면 `ShellHostActivity` 가 탭·관문·테마·오버레이·딥링크 배선을 파생합니다. 앱 스스로 띄우는 링크(SELF 신뢰 수준)는 호스트 Activity 한 곳에서만 만들어, 외부에서 온 문자열(FCM·채팅·웹)이 SELF 로 올라가지 않게 합니다. 앱별 분기는 두지 않습니다.

## UI

- **designsystem**: 앱별 강조색만 주입하면 색, 타이포, 간격, 형태, 컴포넌트가 따라오는 디자인 시스템입니다. 앱 루트는 `AppThemeHost(appTheme)` 하나로 세우고, `AppTheme` 추상 함수에는 기본값 인자를 두지 않습니다(`AppThemeDefaults.kt` 확장으로 제공). 소셜 로그인 버튼의 색·치수·로고는 각 사 가이드 그대로 두고 팔레트로 대체하지 않습니다(심사 규정). 공개 컴포저블은 기본값을 붙인 인자 추가만 허용합니다.
- **theme-stem, theme-meadow**: 2026-12 에 designsystem 의 `AppTheme` 계약 위에 올린 가족 앱 공용 테마 모듈 둘입니다. 각각 `StemAppTheme`·`MeadowAppTheme` 이 `AppTheme by base` 위임 구조라 계약 인터페이스에 멤버를 더하지 않고, 계약 밖 부품(타임라인, 히어로 언덕 등)은 모듈 패키지의 함수로 둡니다. 브랜드 색은 앱이 넘기고 모듈에 박지 않으며, 식물·마스코트 그림은 앱 몫입니다. 모든 컴포저블에 `@Preview` 를 두고 문구·접근성 설명은 인자로 받습니다. 현재 Stem 을 Sogon 이 쓰고, Meadow 는 의존하는 앱이 없는 재고입니다.
- **ui**: 다이얼로그, 바텀시트, 버튼, 하단탭 상태, debug 전용 E2E 확인 표식 등 공통 Compose 컴포넌트. 소비처 없는 컴포넌트는 추가하지 않고 빈 상태와 로딩은 designsystem 을 씁니다.
- **ui-base**: `presentation-base` 계약(UiState, Effect, LoadState)을 Compose 에서 구독해 렌더링하는 골격입니다. 효과 수집은 라이프사이클 게이트 안에서만 합니다. 스플래시 → 홈 전환 창구(`SplashHomeBridge`)도 두며, 앱이 하나만 만들어 셸과 화면에 같은 인스턴스를 건넵니다.
- **paging**: Paging3 기본 설정과 Compose 목록 상태 분기(로딩, 빈 상태, 에러)를 표준화하며 페이지 소스는 두지 않습니다.
- **widget-base**: Glance 홈 위젯의 공통 골격으로 `PaperPalette` 변환과 위젯 루트, 공통 조각을 담습니다. 앱 어휘와 의미 색은 두지 않고 위젯에는 `@Preview` 를 붙이지 않습니다.

## 화면 부품 (2026-12 shared/feature 에서 이동)

여러 화면 모듈이 가져다 쓰는 Compose 부품과 비트맵 입출력입니다. 서로 참조하지 않고 조합은 앱이 합니다. 문구·데이터는 호출부가 주입합니다. core 는 feature 를 의존할 수 없으므로, feature 와 엮이는 곳(설정 화면의 라이선스 행 등)은 슬롯으로 받습니다.

| 모듈 | 핵심 구현 | 채택 |
|---|---|---|
| chart | 꺾은선은 Vico `CartesianChartHost`(축·포맷터를 라이브러리가 제공), 막대는 순수 Compose `Box`/`Row`(최댓값 뱃지·강조가 Vico 축 API 밖). 앱 도메인 타입 없이 컬렉션과 포맷터만 받고 색은 호출부가 `ChartTheme`(Paper 팔레트) 또는 `MaterialTheme` 로 감싸 주입. 막대마다 뜻이 있는 색은 `barColors` 로 받고, 주면 최댓값 강조를 끈다 | Sogon(월 리뷰 막대 차트). Lottomate 는 선언만 하고 호출하지 않음 |
| coachmark | `coachMarkTarget` 이 `boundsInRoot()` 를 수집하고 오버레이는 대상과 같은 최상위 `Box` 의 형제로 둔다(Dialog 는 좌표가 어긋남). 회전 시 단계 인덱스만 저장하고 좌표는 재수집. 문구는 `CoachMarkStep`, 완료 여부는 `CoachMarkCompletedStore` 포트 | 출시 앱 없음(견본 Inventory 만) |
| settings-ui | `SettingsScaffold` 가 배경·여백(20dp)·섹션 순서(앱 섹션 → 정보 → 꼬리말)를 고정하고 앱은 제목과 고유 섹션만 정함. 정보 섹션은 버전 → 문의 → 앱 고유 행 → 약관 → 처리방침 → 개인정보 옵션 → 라이선스 순. 값이 없으면 행을 그리지 않는 것이 계약. 라이선스 행은 슬롯(`oss-licenses` 를 직접 의존하면 빌드가 막음) | 출시 앱 8개 |
| image-picker | 아래 설명 | QRScanner(Bitmap 경로), AirTalk·Lottomate·Sogon(Uri 경로) |
| image-saver | 아래 설명 | QRScanner, Sogon |
| share | 아래 설명 | QRScanner. AirTalk 설정 모듈은 의존만 선언하고 호출하지 않음 |

- **image-picker**: 시스템 갤러리에서 이미지를 고르는 컴포저블 둘입니다. 긴 변 약 1024px 이하 Bitmap 으로 돌려주는 것(`rememberImagePicker`)과, 디코딩 없이 Uri 만 넘기는 것(`rememberImageUriPicker`)입니다. Photo Picker 라 저장소 권한이 필요 없어 매니페스트에 갤러리 읽기 권한을 넣지 않습니다. Bitmap 경로는 IO 스레드에서 크기만 먼저 읽고 2의 거듭제곱으로 표본화해 디코딩한 뒤, EXIF 방향대로 돌려 바로 세운 비트맵을 메인에서 한 번 넘깁니다(사진이 눕거나 사진 위 QR 좌표가 어긋나던 문제의 해결). 취소와 실패는 null 이고, 실패 원인(메모리 부족 포함)은 필수 인자 `onFailure` 가 먼저 받습니다. 모듈은 보고하지 않고 받은 경계(Activity·ViewModel)가 보고합니다. 크롭·반복 압축처럼 무거운 가공은 Uri 경로로 받아 호출부가 백그라운드에서 합니다.
- **image-saver**: Bitmap 을 MediaStore 로 갤러리에 PNG 저장하고 원인을 담은 `Result` 로 돌려줍니다. minSdk 29 라 MediaStore 경로 하나만 둡니다. 대기 상태로 삽입하고 압축한 뒤 공개하며, 실패 갈래(메모리 부족 포함)에서는 대기 항목을 지워 빈 행을 남기지 않습니다. 저장 위치는 `Pictures/{하위 폴더}` 입니다. `overwrite` 를 켜면 같은 이름의 기존 항목에 쓰되 인코딩을 메모리에서 먼저 끝내므로 실패해도 전의 그림이 남습니다. 코루틴에서는 IO 로 전환하는 UseCase 를 씁니다.
- **share**: Bitmap 을 캐시 아래 공유 전용 디렉터리에 쓰고 FileProvider content URI 로 바꿔 읽기 권한을 붙인 공유 인텐트를 만듭니다. 입출력·URI 발급·인코딩 실패와 처리할 앱이 없을 때의 실행 예외까지 실패 `Result` 로 돌려주며, 호출부는 그 실패를 경계로 올려 보고합니다. FileProvider authority 는 코드와 매니페스트를 함께 바꿔야 합니다. AndroidX 외 의존이 없습니다.
