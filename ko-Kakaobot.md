## Kakaobot

별도의 객체에 소속되지 않고 모듈에서 자체적으로 제공하는 전역변수 및 함수의 목록입니다.

### `log_append( chat_id (string), text (string), maintype (string), sudtype (string) )`

이 함수는 필수적인 요소가 아니고 내부에서 사용하는 함수이지만, 별다른 로그 작성 방법을 사용하지 않으신다면 대신 사용하실 수 있도록 문서로 작성해두겠습니다.

이 모듈은 자체적으로 로그를 작성해 이 모듈을 호출한 파일의 디렉토리에 `kakaobot_log` 라는 폴더를 만든 후 저장하게 되어 있습니다. Client 클래스를 선언하고 run으로 작동시키기 까지의 로그가 이 함수로 동작하며, 챗봇 제작시에 이 함수를 호출해 로그를 계속 작성할 수도 있습니다.

로그는 다음과 같은 구조로 작성됩니다.

`[(time)] trgd [<maintype>_<subtype>] from [<chat_id>] : <text>`