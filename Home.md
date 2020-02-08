# Wrecon (Weechat Remote Controll)

## Long story short

As I am doing maintenance of mother's PC remotely (_she have installed linux_), and I am doing it over Teamviewer, sometime there is an issue to establish connection with remote PC (_very often due to timeouts_).
And finally, when connection is established, then I usually start **terminal**, and then performing maintenance - updates, upgrades etc.

Couple years ago my brother introduced me with [weechat](https://weechat.org/) (_and also with possibility to encrypt #Channel communication by using [ircrypt](https://github.com/IRCrypt/ircrypt-weechat)_). Later he introduced me with [tmate](https://tmate.io/). Both applications are part of packages in most of linux distributions, and also you can install it on Android too, in [termux](https://termux.com/) (_this possibility I found later_).

Once I was unable reach out mother's PC remotely, then I was finding a way how to ensure only **ssh** connection without owned public IP. Then I got idea to use somehow an IRC #Channel with encrypted communication by using a script, which will ensure start of **tmate** session on remote PC, and let me know about it. Then I started write a script in [python](https://www.python.org/) for [weechat](https://weechat.org/)...

By this way I want to big thank you for my brother for his ideas, suggestions and help.

Now you have possibility use the script also.
