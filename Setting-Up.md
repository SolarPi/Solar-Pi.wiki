# Setting Up
**Raspberry Pi Interfaces (to be enabled):**
1. SPI
2. I2C
3. VNC *Dev only*

**PICO UPS HAT:**
1. Follow the instructions [here](https://github.com/modmypi/PiModules/wiki/UPS-PIco-Installation).
2. [PICO Repo](https://github.com/modmypi/PiModules)
3. To ensure that the RPi stays on infinitely: `sudo i2cset -y 1 0x6b 0x1b 0xff`

**Python Modules:**
1. [appJar](appjar.info) (preferably [next_release](https://github.com/jarvisteach/appJar/tree/next_release) branch) (`sudo pip3 install appjar --upgrade`)
2. [ttkthemes](https://github.com/RedFantom/ttkthemes) (latest version doesn't seem to play nice...) (`sudo pip3 install ttkthemes==1.5.2`)
3. Watchdog (`sudo pip3 install watchdog --upgrade`)
4. Pillow 5.1.0 (a Python 3 port of PIL) (`sudo pip3 install Pillow --upgrade`)

**Florence keyboard:**
1. `sudo apt-get install florence`
2. Enable SPI
3. `sudo apt-get install at-spi2-core`
4. Settings > Behaviour > Auto hide (checked)

**Autorun files in `/home/pi/.config/autostart`:**
1. Florence launcher
2. SPI launcher
3. Solar Pi Welcome
4. Battery Meter
5. Ramdisk setup
6. Power daemon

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

**apache2:**
1. `sudo apt-get install apache2`
2. Make folders in `/var/www/html` for each site
3. Change `Listen 80` in `/etc/apache2/ports.conf` to `Listen 127.0.0.1:80`. Add `Listen 127.0.0.1:81` and `Listen 127.0.0.1:82`
4. Open `/etc/apache2/sites-enabled/000-default.conf` and change `<VirtualHost *:80>` to `<VirtualHost 127.0.0.1:80>`
5. Change/Add `DocumentRoot` to `DocumentRoot /var/www/html/SiteName`
6. Repeat and create for each site:
```
<VirtualHost 127.0.0.1:port>
	DocumentRoot /var/www/html/sitename/
</VirtualHost>
```
*Note: you may want to change the path of the Solar Pi docs to `/usr/local/bin/Solar Pi/docs/site` - if you are getting issues, look at [this](https://askubuntu.com/questions/413887/403-forbidden-after-changing-documentroot-directory-apache-2-4-6)*

Edit `/etc/apache2/apache2.conf` by adding:
```
<Directory [write_your_dir_here]>
Options Indexes FollowSymLinks
AllowOverride None
Require all granted
</Directory>
```
`sudo service apache2 restart`

7. When site changes, do `sudo service apache2 restart`

**PyInstaller (only to build certain applications)** *Dev only*

**To Install:**
1. `wget https://github.com/pyinstaller/pyinstaller/releases/download/v3.1/PyInstaller-3.1.zip`
2. `unzip PyInstaller-3.1.zip`
3. `cd PyInstaller-3.1/bootloader`
4. `sudo python ./waf configure --no-lsb all`

**To use:**
`python3 /usr/local/bin/pyinstaller/PyInstaller-3.1/pyinstaller.py --arguments --onefile --noconsole /path/to/file`

**Main Menu:**  
**Welcome:** Introduces you to your Solar Pi  
**Start Coding:** Helps you start coding  
**Settings:** Allows you to change settings specific to your Solar Pi  
**Languages:** Changes the display language of your Solar Pi  
**Solar Pi Docs:** Find out even more about your Solar Pi  
**Raspberry Pi Docs:** Learn more about the Raspberry Pi  
**A Byte of Python:** A popular Ebook that'll help you learn Python  
**Java Guide:** A guide that'll teach you Java

**Splash Screen:**
1. Replace `/usr/share/plymouth/themes/pix/splash.png` with Solar Pi splash screen

**Fonts:**
1. Download [Roboto](https://fonts.google.com/specimen/Roboto) and [Dosis](https://fonts.google.com/specimen/Dosis) and copy the entire folder to `/usr/local/share/fonts`

**Moodle:**  
Main instructions are found [here](https://blogs.sequoiainc.com/raspberry-pi-moodle/) - some packages like php have different names; below are the commands that work
1. `sudo apt-get update`, `sudo apt-get upgrade`
2. Install LAMP stack:
3. `sudo apt-get install mysql-server mysql-client`
5. `sudo apt-get install php`
6. `sudo apt-get install php-mysql`
7. `sudo apt-get install libapache2-mod-php`
8. `sudo apt-get install php-curl`
9. `sudo apt-get install php-gd`
10. `sudo apt-get install php-xml`
10. `sudo apt-get install php-zip`
10. `sudo apt-get install php-intl`
10. `sudo apt-get install php-soap`
10. `sudo git clone -b MOODLE_35_STABLE git://git.moodle.org/moodle.git` - replace MOODLE_35_STABLE with the latest version
11. Set up the Moodle database (instructions [here](https://docs.moodle.org/35/en/Create_Moodle_site_database)):
4. `sudo mysql -u root -p`
12. `CREATE DATABASE moodle;`
13. `ALTER DATABASE moodle DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;`
14. `GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,CREATE TEMPORARY TABLES,DROP,INDEX,ALTER ON moodle.* TO moodleuser@localhost IDENTIFIED BY 'yourpassword';` - replace moodleuser and yourpassword with a proper username and password
15. `quit`
16. Create moodledata folder in `/var/www/html/moodledata`
17. Download latest stable from [here](https://download.moodle.org/releases/latest/)
18. Unzip to `/var/www/html`
19. Add to apache
20. Go to site and follow installation instructions

**Screensaver:**
1. `sudo apt-get update`
2. `sudo apt-get install xscreensaver`
3. `xscreensaver-demo`
4. Set it to blank screen, 5 mins
5. Ensure `screensaver.sh` is set to start at startup