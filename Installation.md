Download latest released version of script from `https://github.com/reddy75/wrecon/archive/<version>.<zip|tar.gz>` in terminal (_for example version 1.01, archive type `tar.gz`_) into `/tmp` directory,

    cd /tmp
    wget https://github.com/reddy75/wrecon/archive/1.01.tar.gz

then extract archive

    tar -xvf 1.01.tar.gz

output will be similar like

    wrecon-1.01/
    wrecon-1.01/README.txt
    wrecon-1.01/gpl-3.0.txt
    wrecon-1.01/wrecon.py
    wrecon-1.01/wrecon.py.sig
    wrecon-1.01/wrecon.py.sig.asc

and go into `wrecon-1.01` directory,

    cd wrecon-1.01/

to verify the script code is signed by author (using by [gpg](https://www.gnupg.org/gph/en/manual/x135.html)),

    gpg --verify wrecon.py.sig wrecon.py && echo "CODE WAS SIGNED BY AUTHOR" || echo "!!! THIS CODE WAS NOT SIGNED BY AUTHOR !!!"

or

    gpg --verify wrecon.py.sig.asc wrecon.py && echo "CODE WAS SIGNED BY AUTHOR" || echo "!!! THIS CODE WAS NOT SIGNED BY AUTHOR !!!"

When you see last line '`CODE WAS SIGNED BY AUTHOR`', then you can copy script into your _weechat_ (_default directory of weechat is_ `${HOME}/.weechat/` _- this may be different based on your setup of system_)

    cp wrecon.py ${HOME}/.weechat/python/

If copy was successful then all is prepared.

You can also ensure script can be loaded automatically when _weechat_ is started, then follow last step (making a link for autoload)

    ln -s ${HOME}/.weechat/python/wrecon.py ${HOME}/.weechat/python/autoload/wrecon.py
