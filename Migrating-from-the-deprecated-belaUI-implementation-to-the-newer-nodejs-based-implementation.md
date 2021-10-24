Update srtla first:

    cd srtla
    git pull
    make

Stop belaUI:

    sudo systemctl stop belaUI

Install some new dependencies:

    sudo apt-get install libssl1.0-dev nodejs npm

Make a copy of the existing belaUI installation:

    cd
    sudo mv belaUI belaUI-old

Set up the updated belaUI:

    git clone https://github.com/BELABOX/belaUI.git
    cd belaUI
    npm install
    cp ../belaUI-old/setup.json .

Set a web interface password by editing `config.json` (e.g. `nano config.json`) and replacing `changeme` with your chosen password.

Test the new installation and configure it by starting it with:

    sudo nodejs belaUI.js

Open `http://address_of_the_jetson` in a web browser.

If everything works, install it as a system service with:

    sudo ./install_service.sh
    sudo systemctl daemon-reload