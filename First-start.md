# Start weechat

If your _weechat_ in not running, start it in _terminal_ simply by command

    weechat


# Load script

All following commands will be performed in running _weechat_.

If the script is not started automatically, then load script by command

    /script load wrecon.py

How to ensure script will be loaded automatically, see the [installation](https://github.com/reddy75/wrecon/wiki/Installation#autoload-of-script), last section **Autoload of script**.

When it is first time you start the script, then it will generate automatically **BOT ID**, **BOT KEY** and **BOT NAME**. This information you can display by command

    /wrecon me

and output will be similar like

    12:33:42  [wrecon] | --- INFO (brad LrbOGJYSWt4qGT7k) ---
    12:33:42  [wrecon] | Bot Name  : brad
    12:33:42  [wrecon] | Bot ID    : LrbOGJYSWt4qGT7k
    12:33:42  [wrecon] | Bot KEY   : Lbo_L595UXKAqpJ_aUU_4SpWkedjpswtDMO9FlJDkwUYX_cEh8RxO14b590MTPh
    12:33:42  [wrecon] | VERSION   : 1.01
    12:33:42  [wrecon] | TIMESTAMP : 20200206205000CET


# Channel registration

Also for first time using _wrecon_ script you do not have registered any _#Channel_ on IRC server. So lets connect to an IRC server and join to a _#Channel_ (_choice a name you want, but verify if the #Channel is not occupied, and or owned by someone_). For example, you will choice a name `#handyman`. Join to the channel

    /join #handyman

Now you register your `#handyman` with _wrecon_ by command

    /wrecon register NH03zoYbCkOfmHc yFmWiYuSUqXZ8DEzahxlAg4e7ueqJ6lvyyuxAeAy9VWwxgFvZCGfGZXieDhLpc0

where first argument is **CHANNEL KEY** and second one is **CHANNEL ENCRYPTION KEY**. If registration was successful, you have your channel `#handyman` locked by key `NH03zoYbCkOfmHc`, and also encrypted by key `yFmWiYuSUqXZ8DEzahxlAg4e7ueqJ6lvyyuxAeAy9VWwxgFvZCGfGZXieDhLpc0`. The same procedure should be performed on both PCs - on local and on remote - with same parameters.

We can verify our registration again with command

    /wrecon me

and result will be like following example

    20:30:21  [wrecon] | --- INFO (brad LrbOGJYSWt4qGT7k) ---
    20:30:21  [wrecon] | Bot Name  : brad
    20:30:21  [wrecon] | Bot ID    : LrbOGJYSWt4qGT7k
    20:30:21  [wrecon] | Bot KEY   : Lbo_L595UXKAqpJ_aUU_4SpWkedjpswtDMO9FlJDkwUYX_cEh8RxO14b590MTPh
    20:30:21  [wrecon] | VERSION   : 1.02
    20:30:21  [wrecon] | TIMESTAMP : 20200208182816CET
    20:30:21  [wrecon] | --- REGISTERED SERVER and CHANNEL ---
    20:30:21  [wrecon] | SERVER                 : efnet
    20:30:21  [wrecon] | CHANNEL                : #handyman
    20:30:21  [wrecon] | CHANNEL KEY            : NH03zoYbCkOfmHc
    20:30:21  [wrecon] | CHANNEL ENCRYPTION KEY : yFmWiYuSUqXZ8DEzahxlAg4e7ueqJ6lvyyuxAeAy9VWwxgFvZCGfGZXieDhLpc0


# Remote PC registration and grant
TODO