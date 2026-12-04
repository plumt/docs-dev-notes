# [App Name]

## Basic Information

- **App Name**: (prod 런처 라벨. dev 빌드는 뒤에 " DEV" 가 붙는다)
- **Package ID**: (출시 앱만. 미출시 앱은 적지 않는다)
- **Version Code**: 
- **Version Name**: (새 앱은 0.0.1(1)에서 시작하고 1.0.0 은 첫 출시 때 올린다)
- **Min SDK**: 29
- **Target SDK**: 36
- **Status**: Active / In Development / Deprecated
- **Gradle 경로**: `:apps:[app-name]`

## Description

[Brief description of what this app does]

## 키와 설정값

키 이름, 설정 파일 경로, 토픽·컬렉션 이름, 딥링크 스킴 같은 앱 상수는 이 공개 문서에 적지 않는다. "키는 빌드 때 NDK 로 숨긴다" 수준만 쓴다.

## Features

- Feature 1
- Feature 2
- Feature 3

## Dependencies

### App-specific Modules
- `:apps:[app-name]:core:...` - 
- `:apps:[app-name]:feature:...` - 

### Shared Modules
- `app-shell`(앱 셸·딥링크), `designsystem`(Paper), `fundamental:common`, ...

### External Services
- Firebase (if applicable)
- AdMob (if applicable)
- 공개 SDK `net.plumt.*` (if applicable)
- Other APIs

## 앱 골격

앱 모듈은 조립만 한다. 기능은 `core/`·`feature/` 하위 모듈에 둔다.

- `[Name]Application` - 공용 `StartupApplication` 상속
- `MainActivity` - `ShellHostActivity` 상속, `AppShellSpec` 하나를 넘긴다
- `di/` - 딥링크 매핑, 오류 보고 바인딩, 환경 설정값 등 앱만 알 수 있는 바인딩
- `navigation/` - 탭 목록, 셸 명세, 테마(`BrandTheme`), NavGraph

[앱 고유의 조립 차이가 있으면 적는다. 예: 전용 딥링크 배선, 바텀바 위 배너]

## Build Configuration

### Build Commands

```bash
# Debug build
./gradlew :apps:[app-name]:assembleDevDebug

# Release build
./gradlew :apps:[app-name]:assembleProdRelease

# Install on device
./gradlew :apps:[app-name]:installDevDebug
```

### Flavors

`dev`(applicationId 에 `.dev` 접미사), `prod`. 규약 플러그인이 만들며 서명은 플레이버 기준이다.

## Testing

```bash
# Unit tests (dev+prod 를 묶은 집합 태스크)
./gradlew :apps:[app-name]:testDebugUnitTest

# Instrumented tests
./gradlew :apps:[app-name]:connectedAndroidTest
```

[무엇을 JVM 단위 테스트·UI 테스트·E2E 로 검증하는지 적는다]

## Release Notes

### v1.0.0 (YYYY-MM-DD)
- Initial release

## Notes

[Any additional notes, gotchas, or important information]
