# image 그룹 (image-picker, image-saver, share) — shared/core 로 이동

비트맵 입출력 세 모듈(`image-picker`, `image-saver`, `share`)은 2026-12 에 `shared/feature` 에서 `shared/core/common` 으로 옮겼다. Gradle 경로는 `:shared:core:common:<이름>`, 패키지는 `com.yunseong.core.*` 다.

옮긴 이유는 배치 기준을 화면 유무에서 토대 성격으로 바꿨기 때문이다. 세 모듈은 그 자체로 동작하는 기능이 아니라 여러 화면이 가져다 쓰는 부품이다. 동작과 채택 앱은 바뀌지 않았고, 갤러리 선택 결과를 EXIF 방향대로 세워 주는 처리가 image-picker 에 더해졌다.

설명은 [../core/common.md](../core/common.md) 의 "화면 부품" 절을 본다.
