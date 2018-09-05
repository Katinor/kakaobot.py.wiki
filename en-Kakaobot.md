## Kakaobot

Functions and variables that are not in class.

### `log_append( chat_id (string), text (string), maintype (string), sudtype (string) )`

This module writes own log-file on `<code directory>/kakaobot_log` (make this folder automatically). If you don't have any way to write a log, You can use this function.


Log message will be shown as
`[(time)] trgd [<maintype>\_<subtype>] from [<chat\_id>] : <text>`
<br>If there are no subtype, make sure subtype is integer "0". this is only exception subtype can get to know there are only maintype.