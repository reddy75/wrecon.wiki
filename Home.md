# Wrecon (Weechat Remote Controll)

## Long story short

As I am doing maintenance of mother's PC remotely (_she have installed linux_), and I am doing it over Teamviewer, sometime there is an issue to establish connection with remote PC (_very often due to timeouts_).
And finally, when connection is established, then I usually start **terminal**, and then performing maintenance - updates, upgrades etc.

Couple years ago my brother introduced me with [weechat](https://weechat.org/), and also with possibility to encrypt #Channel communication by using [ircrypt](https://github.com/IRCrypt/ircrypt-weechat). Later he introduced me with [tmate](https://tmate.io/). Both applications are part of packages in most of linux distributions, and also you can install it on Android too, in [termux](https://termux.com/) also (_this possibility I found later_).

Once I was unable reach out mother's PC remotely, then I was finding a way how to ensure only **ssh** connection without owned public IP. Then I got idea to use somehow IRC, and write a script for **weechat** in **python**, which will ensure start of **tmate** session on remote PC and let me know about it.

Now you can use it also.
