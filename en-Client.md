## Client

This class represents a client connection that connects to Kakaotalk API.
This module can used by declare `Client` and call `Client.run()` methods. Client.run() activate Client. 

| Parameter | Type | Req / Opt | Details |
| ---- | ---- | -------- | ----------- |
| port | int | Optional | Port number connected with web server. 5000 in default. |
| kboard | [Kboard] | Optional | Kboard apply to user when they use this bot for the first time. empty Kboard in default. |
| error_text | [Message] | Optional | When chatbot cannot answer because there are no matching command, chatbot send error message to user. this parameter represent it.<br>If there is function registed by set_extra(), this Message cannot be sent.|

### `명령어 등록시의 주의점`

모든 명령어 등록 데코레이터에 등록되는 함수는 정해진 숫자의 매개변수를 필요로 합니다.
그 함수에 전달되는 매개변수중 첫번째는 언제나 `사용자의 고유 토큰값` 이며, 나머지는 함수 소개부분에 설명해두었습니다.
`사용자의 고유 토큰값`은 주식회사 카카오 측에서 제공하는 정보입니다. 같은 사용자라도 다른 플러스친구라면 값이 달라지기 때문에, 토큰값이 이전의 사용자와 동일인임을 보장할 수는 있지만, 개인으로 특정하는데 사용할 수는 없습니다. [user_key에 대한 설명]을 확인하세요.

### `add_command(command_list)`

 - 명령어를 등록하기 위한 데코레이터입니다. 반드시 [Message] 객체를 반환해야만 합니다.
 - `command_list`에 전달된 `배열의 인자`들이 명령어가 됩니다. 생략하면 대상이 되는 `함수의 이름`이 명령어가 됩니다.
 - 이 데코레이터로 등록된 함수는 사용자가 `명령어를 정확히 말했을 때` 동작합니다.
 - 이 데코레이터로 등록된 함수는 `하나의 매개변수를 필요로 합니다.`

```py
@app.add_command()
def 안녕(user_key): # 챗봇이 "안녕" 이라는 말을 들을 경우
	return kakaobot.Message(text = "반가워") # "반가워" 라고 답합니다.

@app.add_command(["안녕","반가워"])
def greeting(user_key):
	return kakaobot.Message(text = "나도 반가워!")
```

### `add_prefix_command(command_list, preserve_prefix)`

 - 명령어를 등록하기 위한 데코레이터입니다. 반드시 [Message] 객체를 반환해야만 합니다.
 - `command_list`에 전달된 `배열의 인자`들이 명령어가 됩니다. 배열이 없으면 대상이 되는 `함수의 이름`이 명령어가 됩니다.
 - `preserve_prefix`를 생략하면 기본값인 False가 들어갑니다.
 - 이 데코레이터로 등록된 함수는 사용자가 `명령어를 첫 어절로 말했을 때` 동작합니다.
 - 이 데코레이터로 등록된 함수는 `두 개의 매개변수를 필요로 합니다.`

preserve_prefix가 기본값인 False일 경우, 명령어 부분이 잘린 문자열이 두 번째 매개변수로 들어가게 됩니다. 예시는 다음과 같습니다.
```py
@app.add_prefix_command()
def 따라해(user_key,content):
	return kakaobot.Message(text = content)
```
이 경우 "따라해"가 채팅의 첫 단어일 때 동작합니다. 그리고 "따라해"를 제외한 내용이 매개변수로 들어옵니다.
예를 들어 `"따라해 나는 똑똑하다"` 일 경우 따라해가 빠지고 `"나는 똑똑하다"` 가 매개변수로 들어옵니다.

반대로 preserve_prefix가 True라면 두 번째 매개변수에 모든 내용이 들어갑니다.
```py
@app.add_prefix_command(preserve_prefix = True)
def 따라해(user_key,content):
	return kakaobot.Message(text = content)
```
이 경우 "따라해"가 채팅의 첫 단어일 때 동작합니다.
예를 들어 `"따라해 나는 똑똑하다"` 일 경우 `"따라해 나는 똑똑하다"` 가 매개변수로 들어옵니다.

### `add_regex_command(regex_string)`

 - 명령어를 등록하기 위한 데코레이터입니다. 반드시 [Message] 객체를 반환해야만 합니다.
 - 데코레이터로 전달된 `정규식 표현`이 명령어가 됩니다.
 - 이 데코레이터로 등록된 함수는 사용자가 `명령어의 패턴을 만족하도록 말했을 때` 동작합니다.
 - 이 데코레이터로 등록된 함수는 `두 개의 매개변수를 필요로 합니다.`

정규식 표현에 의해 잘린 부분이 두 번째 매개변수로 들어가게 됩니다. 예시는 다음과 같습니다.
```py
@app.add_regex_command('^(?:((?:(?!에서).)*)에서 )?((?:(?! 찾아줘).)*) 찾아줘')
def temp_regex_com(user_key,content):
	return kakaobot.Message(text = "반가워")
```
이 경우 매개변수로 들어가는 내용은 2개의 원소를 가진 배열이 됩니다.
예를 들어 `"구글에서 카티노르 찾아줘"` 일 경우 `"구글"` 이 content[0], `"카티노르"`가 content[1]이 됩니다.
더 나아가서, `"카티노르 찾아줘"` 일 경우 `""` 이 content[0], `"카티노르"`가 content[1]이 됩니다.

### `set_extra()`

 - 명령어를 등록하기 위한 데코레이터입니다. 반드시 [Message] 객체를 반환해야만 합니다.
 - 이 데코레이터로 등록된 함수는 사용자가 `위의 세 데코레이터로 등록되지 않은 말을 했을 때` 동작합니다.
 - 이 데코레이터로 등록된 함수는 `두 개의 매개변수를 필요로 합니다.`

사용자가 한 말이 그대로 두 번째 매개변수로 들어가게 됩니다. 예시는 다음과 같습니다.
```py
@app.set_extra
def extra_func(user_key,content):
	return kakaobot.Message(text = content)
```

### `set_friend_add_event()`

 - `사용자가 챗봇을 친구로 추가할 경우` 수행되는 함수를 등록하기 위한 데코레이터입니다.
 - 반환값이 없어도 됩니다.
 - 이 데코레이터로 등록된 함수는 `하나의 매개변수를 필요로 합니다.`

[카카오톡 플러스친구 자동응답 API] 에서는 친구추가시의 챗봇의 대사를 바꿀 수 없도록 되어 있습니다. **등록된 함수에서 Message 객체를 반환하더라도 챗봇은 그 객체를 전달하지 않습니다.**

### `set_friend_delete_event()`

 - `사용자가 챗봇을 친구목록에서 제외할 경우` 수행되는 함수를 등록하기 위한 데코레이터입니다.
 - 반환값이 없어도 됩니다.
 - 이 데코레이터로 등록된 함수는 `하나의 매개변수를 필요로 합니다.`

[카카오톡 플러스친구 자동응답 API] 에서는 친구삭제시의 챗봇의 대사를 바꿀 수 없도록 되어 있습니다. **등록된 함수에서 Message 객체를 반환하더라도 챗봇은 그 객체를 전달하지 않습니다.**

### `set_chatroom_leave_event()`

 - `사용자가 챗봇과의 채팅방을 퇴장할 경우` 수행되는 함수를 등록하기 위한 데코레이터입니다.
 - 반환값이 없어도 됩니다.
 - 이 데코레이터로 등록된 함수는 `하나의 매개변수를 필요로 합니다.`

[카카오톡 플러스친구 자동응답 API] 에서는 채팅방 퇴장시의 챗봇의 대사를 바꿀 수 없도록 되어 있습니다. **등록된 함수에서 Message 객체를 반환하더라도 챗봇은 그 객체를 전달하지 않습니다.**

### `run()`

챗봇을 작동시키기 위한 웹서버가 켜집니다.

[Kboard]: https://github.com/Katinor/kakaobot.py/wiki/en-Kboard
[Message]: https://github.com/Katinor/kakaobot.py/wiki/en-Message