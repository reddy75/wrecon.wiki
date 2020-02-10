# Recommendation

* Before using [wrecon](https://github.com/reddy75/wrecon/releases) ensure in your [weechat](https://weechat.org/) you have installed and automatically loaded [ircrypt](https://github.com/IRCrypt/ircrypt-weechat) also (_on your local and remote PC_). This is one necessary security layer to hide/encrypt communication in an IRC #Channel. Start of [wrecon](https://github.com/reddy75/wrecon/releases) without [ircrypt](https://github.com/IRCrypt/ircrypt-weechat) will fail.
* Keep in mind, and keep in save _**BOT ID**s_, _**BOT KEY**s_, _**CHANNEL KEY**_ and _**CHANNEL ENCRYPTION KEY**_, because this information is considered as confidential. Do not share or expose this information in public. Expose may lead your communication can be easily attacked.


# Security features

* Communication on an IRC #Channel is encrypted by _ircrypt_ (_[aes256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)_)
* Communication between BOTs (_local and remote PC_) is encrypted by itself also
* BOTs are communicating only over an IRC #Channel you register with _wrecon_