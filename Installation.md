# Download

Download latest released version of script from `https://github.com/reddy75/wrecon/archive/v<version>.<zip|tar.gz>` in terminal (_for example version v1.01, archive type `tar.gz`_) into `/tmp` directory,

    cd /tmp
    wget https://github.com/reddy75/wrecon/archive/v1.01.tar.gz


# Extract

Extract archive by command

    tar -xvf v1.01.tar.gz

and output will be similar like

    wrecon-1.01/
    wrecon-1.01/README.txt
    wrecon-1.01/gpl-3.0.txt
    wrecon-1.01/wrecon.py
    wrecon-1.01/wrecon.py.asc

Then go into `wrecon-1.01` directory,

    cd wrecon-1.01/


# Verify code

To verify the script code is signed by author (using by [gpg](https://www.gnupg.org/gph/en/manual/x135.html)), you ensure by command(s)

    gpg --verify wrecon.py.asc

or

    gpg --verify wrecon.py.asc wrecon.py

When you see last line like '`gpg: Good signature from "Radek Valášek <radek.valasek.75@gmail.com>"...`', then script is prepared for copy into your _weechat_.


# Copy of script

For _weechat_ is usually default directory `${HOME}/.weechat/`. This may be different based on your setup of system, or installation of _weechat_. You need copy script into python subdirectory of _weechat_, usually by command

    cp wrecon.py ${HOME}/.weechat/python/

If copy was successful then all is prepared.


# Autoload of script

You can also ensure script can be loaded automatically when _weechat_ is started, then follow last step (making a link for autoload)

    ln -s ${HOME}/.weechat/python/wrecon.py ${HOME}/.weechat/python/autoload/wrecon.py
