## Message

사용자에게 전달한 메시지 객체입니다. 커맨드 등록 데코레이터로 데코레이팅된 모든 함수들은 이 객체를 반환해야만 합니다.
`주의 : 이 객체를 반환할 때 text, photo, message_button 3가지 중 하나 이상이 Message 객체에 지정되어 있어야만 합니다.`

| 매개변수 | 타입 | 필수여부 | 설명 |
| ---- | ---- | -------- | ----------- |
| text | string | Optional | 전달할 텍스트 입니다. 1000자 제한이 있습니다. |
| photo | [Photo] | Optional | 말풍선에 들어갈 이미지 정보입니다. |
| message_button | [Mbutton] | Optional | 말풍선에 붙는 링크버튼입니다. |
| keyboard | [Kboard] | Optional | 이 메시지를 받은 사용자의 키보드 영역에 표현될 메시지 입력방식에 대한 정보를 담습니다. 생략시 빈 Kboard 가 적용됩니다. |

### `set_text(text)`

메시지 객체의 텍스트를 교체합니다.

| 매개변수 | 타입 | 필수여부 | 설명 |
| ---- | ---- | -------- | ----------- |
| text | string | Required | 교체할 텍스트 입니다. |

### `set_photo(photo)`

메시지 객체의 사진을 교체합니다.

| 매개변수 | 타입 | 필수여부 | 설명 |
| ---- | ---- | -------- | ----------- |
| text | [Photo] | Required | 교체할 Photo 객체입니다. |

### `set_button(message_button)`

메시지 객체의 링크버튼을 교체합니다.

| 매개변수 | 타입 | 필수여부 | 설명 |
| ---- | ---- | -------- | ----------- |
| text | [Mbutton] | Required | 교체할 Mbutton 객체입니다. |


### `set_keyboard(keyboard)`

메시지 객체의 입력방식을 교체합니다.

| 매개변수 | 타입 | 필수여부 | 설명 |
| ---- | ---- | -------- | ----------- |
| text | [Kboard] | Required | 교체할 Kboard 객체입니다. |

[Kboard]: https://github.com/Katinor/kakaobot.py/wiki/ko-Kboard
[Photo]: https://github.com/Katinor/kakaobot.py/wiki/ko-Photo
[Mbutton]: https://github.com/Katinor/kakaobot.py/wiki/ko-Mbutton