# Dependencies

**Python Modules:**
1. [appJar](appjar.info) (preferably [next_release](https://github.com/jarvisteach/appJar/tree/next_release) branch)
2. [ttkthemes](https://github.com/RedFantom/ttkthemes)

**Florence keyboard:**
1. `sudo apt-get install florence`
2. Enable SPI
3. `sudo apt-get install at-spi2-core`

**Autorun files in `/home/pi/.config/autostart`:**
1. Florence launcher
2. SPI launcher
3. Solar Pi Welcome

**Xinput Calibrator:**
1. `sudo apt-get install libx11-dev libxext-dev libxi-dev x11proto-input-dev`
2. `wget http://github.com/downloads/tias/xinput_calibrator/xinput_calibrator-0.7.5.tar.gz`
3. `tar -xvzf xinput_calibrator-0.7.5.tar.gz`
4. `cd xinput_calibrator-0.7.5`
5. `./configure`
6. `make`
7. `sudo make install`
8. Launch xinput calibrator: `xinput_calibrator`
9. Output to: `/usr/share/X11/xorg.conf.d/01-input.conf`

**Main Menu Entries:**
* Solar Pi Folder
    * Solar Pi Welcome
    * Start Programming
    * Languages
    * Python Guides

**mkdocs:**
1. `sudo pip3 install mkdocs`
2. `sudo pip3 install mkdocs-material`
3. `cd /usr/local/bin/Solar Pi/Docs`
4. `mkdocs serve`
5. Go to 127.0.0.1:8000

**PyInstaller (only to build certain applications)**
**To Install:**
1. `wget https://github.com/pyinstaller/pyinstaller/releases/download/v3.1/PyInstaller-3.1.zip`
2. `unzip PyInstaller-3.1.zip`
3. `cd PyInstaller-3.1/bootloader`
4. `sudo python ./waf configure --no-lsb all`

**To use:**
`python3 /usr/local/bin/pyinstaller/pyinstaller.py --arguments --onefile --noconsole /path/to/file`