This method can throw a [formatting error](https://github.com/mkotb/Telegram-Errors/wiki/Formatting-Errors), or a set of errors based on input:

### text

If not provided, Telegram will return "Message text is empty."

If misformatted, Telegram will throw a [formatting error](https://github.com/mkotb/Telegram-Errors/wiki/Formatting-Errors)

### chat_id

If not provided, Telegram will return "chat_id is empty"

If the bot doesn't have access to the chat, or it doesn't exist, Telegram will return "chat not found"

### reply_to_message_id

If the message id is invalid, Telegram will return "message not found"

### reply_markup

Refer to [Markup errors](https://github.com/mkotb/Telegram-Errors/wiki/Markup-Errors)