This method is quite flexible, I'll be adding notes where I can

## audio

If an invalid file id is sent, Telegram will return "Wrong persistent file_id specified: contains wrong characters or has wrong length." This means either the string is invalid or the id doesn't exist on their servers.

Telegram will **not** check if the file is valid audio but the clients will not view it properly.

## duration

If specified a negative value, it will display as 0 seconds. This duration may be ignored if the audio provided is an MP3 file. In many cases, this field may be ignored completely. An example of this is where the bot provided an invalid audio file.

## reply_to_message_id

If an invalid message id is sent, Telegram will respond with "chat not found"

## reply_markup

See [Markup Errors](https://github.com/mkotb/Telegram-Errors/wiki/Markup-Errors)