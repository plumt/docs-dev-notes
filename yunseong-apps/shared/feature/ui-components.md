# UI 컴포넌트 모듈

문구·데이터를 호출부가 주입하는 재사용 Compose 모듈들이다. 모두 `convention.feature` 를 쓰고 직접 선언한 project 의존이 거의 없다. 채택의 "8개 앱"은 출시 대상 8개(airtalk, diding, fxrate, lottomate, lunar, moduta, qrscanner, sogon) 전부다.

| 모듈 | 목적 | 핵심 구현 | 채택 |
|---|---|---|---|
| chart | 월별 꺾은선·막대 차트 | 꺾은선은 Vico `CartesianChartHost`(축·포맷터를 라이브러리가 제공), 막대는 순수 Compose `Box`/`Row`(최댓값 뱃지·강조가 Vico 축 API 밖). 앱 도메인 타입 없이 컬렉션과 포맷터만 받고 색은 호출부가 `ChartTheme`(Paper 팔레트) 또는 `MaterialTheme` 로 감싸 주입. 막대마다 뜻이 있는 색은 `barColors` 로 받고, 주면 최댓값 강조를 끈다 | sogon(월 리뷰 막대 차트). lottomate 는 선언만 하고 호출하지 않음 |
| coachmark | UI 요소를 스크림·구멍·말풍선으로 단계 안내 | `coachMarkTarget` 이 `boundsInRoot()` 를 수집하고 오버레이는 대상과 같은 최상위 `Box` 의 형제로 둔다(Dialog 는 좌표가 어긋남). 회전 시 단계 인덱스만 저장하고 좌표는 재수집. 문구는 `CoachMarkStep`, 완료 여부는 `CoachMarkCompletedStore` 포트 | 출시 앱 없음(견본 inventory 만) |
| onboarding | 스와이프 온보딩 | `HorizontalPager`, `PaperStepIndicator`, 건너뛰기 기본 콜백은 `onFinish`. 페이지는 `OnboardingPage` 로 주입, 열람 여부는 `OnboardingSeenStore` 포트이며 구현은 앱 몫. 빈 `pages` 는 `require` 로 거부 | 출시 앱 없음(견본 inventory 만) |
| legal | 약관 화면과 표시 방식 포트 | `LegalContentSource.Url`(웹뷰, 배포 없이 수정) 또는 `Embedded`(오프라인 가능)를 값으로 표현. 웹뷰는 다른 그룹이라 직접 부를 수 없어 앱 NavGraph 가 분기. `LegalDocumentScreen` 은 상태홀더 없이 조항을 카드로 펼침 | lottomate 를 뺀 7개 앱 |
| oss-licenses | 오픈소스 라이선스 화면과 설정 행 | AboutLibraries Gradle 플러그인이 의존 그래프에서 `aboutlibraries.json` 을 생성하고 닫힌(exported=false) Activity 가 `LibrariesContainer` 로 렌더. 진입은 `OssLicensesLauncher` | 8개 앱(설정 행은 7곳, fxrate 는 런처만 써서 자체 행을 그림) |
| settings-ui | 설정·더보기 화면 골격과 "정보" 섹션·문의하기 행 | `SettingsScaffold` 가 배경·여백(20dp)·섹션 순서(앱 섹션 → 정보 → 꼬리말)를 고정하고 앱은 제목과 고유 섹션만 정함. 정보 섹션은 버전 → 문의 → 앱 고유 행 → 약관 → 처리방침 → 개인정보 옵션 → 라이선스 순. 값이 없으면 행을 그리지 않는 것이 계약. 라이선스 행은 슬롯, 탭이 아닌 화면은 `onBack` 으로 뒤로 버튼 | 8개 앱 |
| notice | 공지사항 목록·설정 행 N 배지·정책 변경 팝업·운영자 시작 팝업 | 공지 카운터는 `app-update` 버전 API 응답에서 받아 앱이 이 모듈 저장소로 잇는다. 배지와 정책 판단은 `NoticeRules` 한 곳에서 한다. 정책 버전은 사용자가 확인했을 때만 저장하고 조회 실패는 다음 실행으로 넘긴다. 확인을 서버에 기록해야 하는 회원 앱은 기록 포트를 기여하고, 기록이 실패하면 기기에도 저장하지 않는다. 설정 UI·버전 확인·웹뷰는 의존하지 않고 섹션 포장과 라우트 등록은 앱이 한다 | 8개 앱 |
| permission-notice | 접근권한 사전 고지 화면과 "처음 설치·권한 추가 때만 한 번" 게이트 | 이 모듈은 권한을 요청하지 않고 알리기만 한다(실제 권한은 기능을 쓸 때 OS 창으로). 다시 띄울지는 항목 key(매니페스트 권한 이름) 집합으로만 판정하고, 매니페스트에 권한을 넣지 않는다. 게이트는 앱 셸 바깥에 두고 스플래시 중에는 끈다 | fxrate 를 뺀 7개 앱 |
| remove-ads | 설정 화면의 "광고 제거"·"구매 복원" 행 | 행만 내고 섹션 포장은 앱이 한다(`settings-ui` 를 의존하지 않음). 판매 여부는 빌드 스위치가 먼저이고, 켜진 빌드에서만 Remote Config 가 정한다(둘 다 기본 꺼짐). 결제는 `billing`, 광고 노출은 `admob` 의 포트로 잇는다. 진행 중 클릭은 무시한다 | 8개 앱 |
| webview | 제목과 URL 을 받는 범용 WebView 컴포저블 | `AndroidView` factory 에서 JS·DOM Storage 켜고 캐시 `LOAD_NO_CACHE`, 줌 끔. `WebViewSchemeValidator`(순수 문자열 판별, JVM 테스트 가능), `ExternalAppRegistry`(카드사·간편결제 스킴, URL 전체가 아니라 스킴 부분만 대조), `WebViewSchemeClient`(인텐트 실행·마켓 폴백), `WebViewPopupChromeClient`(새 창 URL 을 외부로), `WebViewFileChooserChromeClient`(파일 업로드 선택 결과 전달). 스킴 위임·팝업은 켠 화면만 쓴다. `intent://` 는 selector 를 지우고 `NEW_TASK` 만 남겨 실행. `INTERNET` 권한 선언 | 8개 앱 |

## 공통 설계 결정

- 문구·이미지·약관·페이지 같은 내용은 모듈에 두지 않고 호출부가 주입한다.
- 새 파라미터는 기존 채택 앱의 동작이 바뀌지 않도록 기본값을 보수적으로(webview 는 `false`, chart 의 `barColors` 는 미지정 시 기존 강조) 둔다.
- settings-ui 와 oss-licenses, notice 와 webview 처럼 다른 그룹끼리는 직접 의존하지 않고 슬롯과 콜백으로 연결한다. 조합은 앱이 한다.
