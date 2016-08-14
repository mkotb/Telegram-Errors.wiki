Send methods generally have the same fields and return the same errors for them, this page is a reference for them.

## chat_id

If not provided, Telegram will return "chat_id is empty"

If the bot doesn't have access to the chat, or it doesn't exist, Telegram will return "chat not found"

## reply_to_message_id

If the message id is invalid, Telegram will return "message not found"

## reply_markup

Refer to [Markup errors](https://github.com/mkotb/Telegram-Errors/wiki/Markup-Errors)

## InputFile parameters

These are parameters which accept Files either as a direct upload or, as a file id. If an invalid file id is sent, Telegram will return "Wrong persistent file_id specified: contains wrong characters or has wrong length." This means either the string is invalid or the id doesn't exist on their servers.

Refer to the corresponding method documentation itself to see the API's characteristics of managing the file uploaded.

## caption

These are for captionable types such as photos and videos. If the caption is over 200 characters long, Telegram will return "MEDIA_CAPTION_TOO_LONG"