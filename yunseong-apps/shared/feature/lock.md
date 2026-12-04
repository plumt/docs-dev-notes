# lock 그룹

앱 잠금(패턴·PIN·생체 인증)을 계약, 구현, 화면 세 모듈로 나눈다. sogon 과 견본 앱 inventory 가 세 모듈을 함께 선언한다.

## lock-api

- **목적**: 모델과 계약만 담는다. 저장·해시·생체 인증 라이브러리 의존이 없다.
- **구현**: `LockType` 은 PATTERN / PIN / BIOMETRIC / NONE 이고 방식은 하나만 선다. `LockRepository` 는 저장소를, `BiometricAuthenticator` 는 `androidx.biometric` 을 숨기지만, 생체 계약은 `FragmentActivity` 를 받아야 해서 노출한다. 원문을 돌려주는 연산은 계약에 없고 저장과 대조만 있다.
- **의존**: `kotlinx-coroutines-android`(api), `androidx-fragment-ktx`(api).

## lock-impl

- **목적**: 잠금 설정 저장, PIN·패턴 단방향 해시, 생체 인증 실행. 밖에는 계약 바인딩만 내놓는다(구현은 `internal`).
- **기술**: DataStore Preferences(`lock_settings`), 솔트를 붙인 PBKDF2 해시, `androidx.biometric`, Hilt.
- **구현**: PIN·패턴은 사용자별 무작위 솔트로 해시한 값만 저장한다. 원문이나 되돌릴 수 있는 값은 남기지 않는다. 대조는 입력을 같은 조건으로 다시 해시해 상수 시간으로 비교한다(조기 반환은 타이밍 공격 경로). 해시 계산은 기본 디스패처로 옮긴다. 저장 형식에 버전과 알고리즘을 실어 나중에 다른 방식을 더할 수 있다. Keystore 를 쓰지 않아 기기 인증 유효기간 제약이 없다.
- **방식 변경**: 저장·방식 변경은 한 번의 쓰기 안에서 현재 방식이 아닌 비밀값의 해시를 지운다. 방식을 다시 PIN 으로 바꿔도 이전 PIN 이 살아나지 않는다. 잠김 여부는 값이 없으면 잠김으로 읽는다.
- **생체 인증**: 강한 등급(`BIOMETRIC_STRONG`)만 가용으로 본다. 사용자가 스스로 취소하면 오류 콜백을 부르지 않는다. 의도적 취소에 오류 문구를 띄우면 고장으로 읽힌다.
- **의존**: `lock-api`(api).

## lock-ui

- **목적**: 잠금 화면과 설정 화면. 계약만 의존하고 구현을 모른다.
- **구현**: `LockGuard` 가 상태홀더를 소유하고 `LockScreen` 에는 상태와 입력 콜백만 내려 단독 재사용과 미리보기가 쉽다. 액션은 `onIntent` 단일 진입점이고 처리 함수는 `private` 이다. 검증 실패 문구는 효과가 아니라 상태에 남긴다. 생체는 방식이 생체이고 가용할 때만 띄우며 호스트는 `FragmentActivity` 여야 한다.
- **복귀 잠금**: `LockResumeGuard` 는 백그라운드에 일정 시간 머문 뒤 돌아오면 내용을 떼지 않고 위에 해제 화면을 덮는다. 풀면 떠나기 전 화면과 입력 상태가 그대로 남는다. 덮개는 지역 플래그가 아니라 저장된 잠금 상태에서 파생해 재구성·프로세스 복원 뒤에도 잠긴 동안은 덮여 있다. 덮인 동안 아래 내용은 접근성에서 가리고 뒤로 키를 막는다.
- **문구·보조 경로**: 문구는 `LockTexts` 로 앱이 바꿀 수 있고 넘기지 않으면 기본 문구다. 지문 방식에서도 PIN 패드를 함께 그리는 선택지가 있어 지문이 실패·취소돼도 PIN 으로 연다.
- **의존**: `lock-api`(api), `core:fundamental:common`, `convention.feature`. 바인딩은 앱이 `lock-impl` 을 함께 넣어 붙인다.
