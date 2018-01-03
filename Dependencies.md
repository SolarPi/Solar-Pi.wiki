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

**apache2:**
1. `sudo apt-get install apache2`
2. Move site to /var/www/html
3. Change `Listen 80` in `/etc/apache2/ports.conf` to `Listen 127.0.0.1:80`
4. When site changes, do `sudo service apache2 restart`

**PyInstaller (only to build certain applications)**
**To Install:**
1. `wget https://github.com/pyinstaller/pyinstaller/releases/download/v3.1/PyInstaller-3.1.zip`
2. `unzip PyInstaller-3.1.zip`
3. `cd PyInstaller-3.1/bootloader`
4. `sudo python ./waf configure --no-lsb all`

**To use:**
`python3 /usr/local/bin/pyinstaller/pyinstaller.py --arguments --onefile --noconsole /path/to/file`