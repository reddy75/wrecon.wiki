# Download

Following commands are performed in [BASH](https://www.gnu.org/software/bash/).

Download latest released version of script in terminal into `/tmp` directory. You can check it from [https://github.com/reddy75/wrecon/releases](https://github.com/reddy75/wrecon/releases).

For example, the latest version is _`v1.02`_, and we want archive type _`tar.gz`_

    cd /tmp
    BASE_NAME=reddy75/wrecon
    BASE_URL=https://github.com/${BASE_NAME}/archive
    API_URL=https://api.github.com/repos/${BASE_NAME}/releases/latest
    LATEST_VERSION=$(curl --silent "${API_URL}" | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/')
    ARCHIVE_FILE=${LATEST_VERSION}.tar.gz
    WRECON_DIR="wrecon-${LATEST_VERSION#*v}"
    DOWNLOAD_URL=${BASE_URL}/${ARCHIVE_FILE}; echo "SCRIPT DOWNLOAD FROM : ${DOWNLOAD_URL}"
    wget ${DOWNLOAD_URL}
   


# Extract

Extract archive by command

    tar -xvf ${ARCHIVE_FILE}

and output will be similar like

    wrecon-1.02/
    wrecon-1.02/README.txt
    wrecon-1.02/gpl-3.0.txt
    wrecon-1.02/wrecon.py
    wrecon-1.02/wrecon.py.sig

Then go into `wrecon-1.02` directory,

    cd ${WRECON_DIR}/


# Verify script code by signature file

To verify the script code is signed by author (using by [gpg](https://www.gnupg.org/gph/en/manual/x135.html)), you ensure by command(s)

    gpg --verify wrecon.py.sig

or

    gpg --verify wrecon.py.sig wrecon.py

When you see last line like '`gpg: Good signature from "Radek Valášek <radek.valasek.75@gmail.com>"...`', then script is prepared for copy into your _weechat_.


# Copy script into weechat

Configuration for user of _weechat_ is usually located in default directory `${HOME}/.weechat/`. This may be different based on your setup of system, or installation of _weechat_. You need copy script into python subdirectory of _weechat_, usually by command

    cp wrecon.py ${HOME}/.weechat/python/

If copy was successful then all is prepared.


# Autoload of script

You can also ensure script can be loaded automatically when _weechat_ is started, then follow last step (making a link for autoload)

    ln -s ${HOME}/.weechat/python/wrecon.py ${HOME}/.weechat/python/autoload/wrecon.py
