# image 그룹 (image-picker, image-saver, share)

비트맵 입출력 세 모듈. 서로 참조하지 않으며 조합은 앱이 한다. qrscanner 가 셋을 모두 쓰고, 나머지 앱은 필요한 것만 고른다.

## image-picker

- **목적**: 시스템 갤러리에서 이미지를 고르는 컴포저블 둘. 긴 변 약 1024px 이하 Bitmap 으로 돌려주는 것(`rememberImagePicker`)과, 디코딩 없이 Uri 만 넘기는 것(`rememberImageUriPicker`)이다.
- **채택**: qrscanner 는 Bitmap 경로, airtalk(설정)·lottomate(내 번호)·sogon(글쓰기)은 Uri 경로를 쓴다.
- **기술**: Photo Picker(`PickVisualMedia`)이므로 저장소 권한이 필요 없다. 매니페스트에 갤러리 읽기 권한을 넣지 않는다.
- **구현**: Bitmap 경로는 `Dispatchers.IO` 에서 `inJustDecodeBounds` 로 크기만 읽고, 2의 거듭제곱 `inSampleSize` 로 표본화해 디코딩한 뒤 메인에서 콜백을 한 번 부른다. 취소와 실패는 모두 null 로 알리고, 실패 원인(메모리 부족 포함)은 필수 인자 `onFailure` 가 먼저 받는다. 모듈은 보고하지 않고 받은 경계(Activity·ViewModel)가 보고한다.
- **Uri 경로를 둔 이유**: 크롭·반복 압축처럼 무거운 가공은 메인 스레드 Bitmap 콜백에서 하면 안 된다. Uri 만 받아 호출부가 백그라운드에서 처리한다.
- 콜백 본문의 예외는 호출부가 잡아야 한다. 모듈이 삼키지 않는다.

## image-saver

- **목적**: Bitmap 을 MediaStore 로 갤러리에 PNG 로 저장하고 원인을 담은 `Result` 로 결과를 돌려준다.
- **채택**: qrscanner(생성한 QR 저장), sogon(월 카드 저장).
- **구현**: minSdk 29 라 MediaStore 경로 하나만 둔다. `IS_PENDING=1` 로 삽입, PNG 압축, `IS_PENDING=0` 으로 공개하며, 실패 갈래(메모리 부족 포함)에서는 대기 항목을 지우고 실패 `Result` 를 돌려준다. 실패와 빈 행 없음이 한 쌍의 계약이다. 저장 위치는 `Pictures/{subDirectory}`, 파일명은 `{prefix}_yyyyMMdd_HHmmss.png`. 무상태 `object` 이며 워커 스레드에서 부르고, 코루틴에서는 `SaveImageToGalleryUseCase`(IO 전환)를 쓴다.
- **덮어쓰기**: `overwrite` 를 켜면 같은 이름·같은 폴더의 기존 항목을 찾아 쓴다. 인코딩을 메모리에서 먼저 끝낸 뒤 쓰므로 실패해도 전의 그림이 남는다.
- **의존**: `core:fundamental:common`(api, `TimeProvider`), `kotlinx-coroutines-android`.

## share

- **목적**: Bitmap 을 캐시에 쓰고 FileProvider content URI 로 바꿔 공유 인텐트를 만든다.
- **채택**: qrscanner. airtalk 설정 모듈은 의존만 선언하고 호출하지 않는다.
- **구현**: 캐시 아래 `shared` 디렉터리에 `shared_image_<밀리초>.png` 로 쓰고 읽기 권한 플래그를 붙인 전송 인텐트를 만든다. 제목이 있으면 chooser 로 감싼다. 입출력·URI 발급·인코딩 실패, 처리할 앱이 없을 때의 실행 예외까지 모두 실패 `Result` 로 돌려준다. 호출부는 그 실패를 버리지 말고 경계로 올려 보고한다. authority 는 `${applicationId}.share.fileprovider` 이며 코드와 매니페스트를 함께 바꿔야 한다.
- **의존**: 없음(AndroidX 만 사용).
