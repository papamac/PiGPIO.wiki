![](https://raw.githubusercontent.com/papamac/PiGPIO/master/files/raspi4b.png)

This cookbook contains recipes to configure a Raspberry Pi with the hardware
and software needed to use the Pi GPIO plugin in your Indigo Home Automation
System. There are four recipes in the cookbook:

1. Select and configure hardware interface devices
2. Install and configure the Raspberry Pi Imager on the Mac
3. Install and configure Raspberry Pi OS Lite
4. Install and configure Raspberry Pi OS

Recipes 3 and 4 are mutually exclusive. If you only intend to use the pi with
the Pi GPIO plugin, recipe 3 provides a simple choice that has no Graphical
User Interface (GUI) or desktop. If you think that you might want to use the pi
for additional applications, choose recipe 4. It installls a comprehensive GUI
and desktop, similar to Mac OS or Windows. It also provides access to more
optional software. 

The four recipes require a Mac computer with a display, but do not require a
display on the pi. The pi is said to be "headless" and can be both configured
and operated in this mode provided that it has a good ethernet/internet
connection. Command line access to the headless pi is done using a secure shell
(SSH) connection from a Mac Terminal window. GUI access to the headless pi uses
a Virtual Network Computing (VNC) client on the Mac.

Each recipe has step-by-step instructions for configuring the pi organized in
enumerated or bulleted steps. Some steps are simple narratives describing how
to do something. Some are instructions to click items in GUI windows on the Mac
or the pi. Many steps require execution of shell commands in a Terminal window.
By convention all shell commands in this cookbook are preceded by a $ and
formatted in **bold text**. They may be executed in a Mac's Terminal window
using SSH or in a pi Terminal window on the VNC pi desktop. Sometimes, it may
be more convenient to use a Mac SSH because the shell commands can be copied
from the recipe and then pasted into the Mac Terminal.

Some of the steps in the four recipes are not needed to run the Pi GPIO plugin.
These are generally steps to create papamac's preferred environment on the pi.
They are labeled as [OPTIONAL] and you can choose to use them or not. You can
also substitute equivalent steps that suit you better. In any case, [OPTIONAL]
steps will not impact the use of the plugin.

You will need the following items to complete the recipes:

| Requirement                                 | Description                                                                                                        |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Macintosh computer<br/>for pi configuration | Large display preferred<br/>SD card reader                                                                         |
| Raspberry Pi                                | 4 model b with 1 GB RAM or more<br/>microSD card with 16 GB or more, U3 / A2 rated<br/>5V / 3A USB-C power adapter |
| Local Network                               | Wired network preferred (1000 Mb/sec)<br/>Wireless OK if faster than 50 Mb/sec                                     |
| Internet                                    | At least 25 Mb/sec for software downloads                                                                          |
| Hardware Interfaces                         | Raspberry Pi GPIO pins<br/>Pi I/O devices and HATs from above table                                                |

## 1. Select and Configure Hardware Interface Devices ##

### 1.1 Select interface devices ###

Review the I/O requirements of your system and compare them with the
capabilities of the devices and boards in the plugin's
[supported devices table](https://github.com/papamac/PiGPIO/wiki/Pi-GPIO-Plugin).
If your requirements can be met with supported boards, choose them first. Check
the I2C and SPI bus addressing for the boards to make sure that your selections
can be used together on the same pi.

![](https://raw.githubusercontent.com/papamac/PiGPIO/master/files/hardware.png)

## 2. Install and Configure Mac Software ##

### 1.1 Install the RealVNC VNC® Viewer ###

 * Launch "Safari" on the Mac.  
 * Go to the [Download VNC® Viewer](https://realvnc.com/en/connect/download/viewer) page.
 * Click on "Download VNC Viewer" and wait for the download to complete.
 * Double click on the "VNC-Viewer..." disk image file in the Downloads folder.
 * Drag the "VNC Viewer.app" file into the Applications folder.

### 1.2 Install and configure the Raspberry Pi Imager ###

![](https://raw.githubusercontent.com/papamac/PiGPIO/master/files/imager.png)

 * Continue working on the Mac using Safari.
 * Go to the [Raspberry Pi Software](https://raspberrypi.com/software) page.
 * Click on "Download for Mac OS" and wait for the download to complete.
 * Double click on the "imager_1.7.1.dmg" file in the Downloads folder.
 * Drag the "Raspberry Pi Imager.app" file into the Applications folder.
 * Double click on the "Raspberry Pi Imager.app" file to launch the imager.
 * Type "cntl-shift-X" to open the Advanced options menu.
 * If desired, select "to always use" so that this step need not be repeated for future configurations.
 * Check set hostname and enter "raspberrypi".
 * Check "Configure wireless LAN" and enter the "SSID" and "Password".
 * Select the "Wireless LAN country".
 * Check "Set locale settings" and select the "Time zone" and "Keyboard layout".
 * Check "Play sound when finished".
 * Check "Eject media when finished".
 * Check "Enable telemetry".
 * Click "SAVE".

## 3. Install and configure Raspberry Pi OS Lite (64-bit) ##
 
#### 1. Download the Raspberry Pi OS image to the microSD card ####

 * Insert the microSD card into the reader on the Mac.
 * Continue working on the Mac using the Raspberry Pi Imager.
 * Select the SD card/USB drive.
 * Select the Raspberry Pi OS (other) and then Raspberry Pi OS Full.
 * Select yes to utilize the configuration settings saved in step 1.
 * Click Write and then Yes to allowing the card/drive to be overwritten.
 * Wait for the card/drive to be written and verified (5-10 min).
 * Click Continue, remove the card/drive, and quit the imager.
 
#### 3. Boot the Raspberry Pi: ####

 * Optionally connect the pi to a wired ethernet port to facilitate initial software downloads over the internet.
 * Insert the micro SD card or connect the USB drive and apply power to the Pi.
 * Wait for the boot to complete. 

#### 4. Upgrade the image to the latest software: #####

  * On the Mac, launch a terminal window and login to the pi using SSH:
      * **$ ssh pi@raspberrypi.local** 
      * Enter the password saved in step 1.
  * Update the list of all available packages and then upgrade currently installed packages if newer ones are available.
    * **$ sudo apt update**
    * **$ sudo apt full-upgrade**
  * Wait for the upgrade to complete.  If it fails, run it again; it seems to work better the second time.
  * Remove unnecessary packages:
    * **sudo apt autoremove**
  * Verify that all installed packages have been upgraded.
    * **sudo apt full-upgrade**
 
#### 5. Use raspi-config to enable and configure remote access using VNC: ####

![](https://raw.githubusercontent.com/papamac/PiGPIO/master/files/raspi-config.png)

 * Launch the raspi-config app:
   * **sudo raspi-config**
 * Use the up, down, left right, and return keys to select and apply options.
 * From the main menu, select 2 Display Options.
 * Select D5 VNC Resolution, 1920x1080, and then Ok.
 * From the main menu, select 3 Interface Options.
 * Select I3 VNC, Yes to enable the VNC Server, and then Ok to acknowledge the setting.
 * From the main menu, select Finish and then Yes to reboot  the pi.
  
#### 6. Connect to the pi using the VNC server and setup the pi desktop: ####

    This step will create Papamac's preferred desktop. It is totally optional; do whatever pleases you.

 * Launch the Real VNC Viewer application on the Mac and create a connection to "raspberrypi.local".
 * Select the connection and login using the username pi and the password saved in step 1.
 * Right-click on the panel and then select Panel Settings. 
 * Click Geometry/Bottom to move the panel to the bottom of the screen.
 * Select Panel Applets and then click Add/Remove/Up/Down to configure the following applets: (1) Menu, (2) System Tray, (3) Application Launch Bar, (4) Spacer, (5) Task Bar - stretch, (6) Updater, (7) Ejector, (8) Bluetooth, (9) Wireless & Wired Network, (10) Volume Control, (11) CPU Usage Monitor, (12) CPU Temperature Monitor, (13) CPUFreq frontend, and (14) Digital Clock.
 * Select CPU Usage Monitor/Preferences and then click Show usage as percentage.
 * Select Application Launch Bar/Preferences and then click Add/Remove/Up/Down to configure the application launch bar as follows: (1) File Manager, (2) Task Manager, (3) Terminal (4) VNC Viewer, (5) Web Browser, (6) Claws Mail, (7) Text Editor, (8) PDF Viewer, (9) Mathematica, (10) Scratch 3, (11) Thonny Python IDE, and (12) Wolfram.
 * Close the Application Launch Bar and Panel Preferences windows.
 * Move the Trash to the lower right of the desktop.
 * From the Main Menu select Preferences, Appearance Settings, Desktop and then select a solid color desktop or new desktop photo.

7. Complete the configuration using menu options:
 * Right-click on the  VNC server icon in the panel and click Options.
 * Click Expert and scroll to the IdleTimeout parameter.
 * Set IdleTimeout to 0 and click Apply.
 * Click OK to close the VNC Server Options window.
 * From the Applications Menu select Preferences and then Raspberry Pi Configuration.
 * In the System tab change the password from the one entered in step 1 if desired.
 * Click in the Hostname box and set the Hostname for this Raspberry Pi.
 * Moving to the Interfaces tab, select Enabled for all interfaces except the Serial Console and 1-Wire which should be Disabled.
 * Moving to the Localisation tab, set the Locale, Timezone, Keyboard, and Wifi Country.
 * Select OK and then Yes when prompted to reboot.

## Configure local options ##

1. Install the afp server, printer software, comm, stress testing tools, et al:
 * Open a terminal window in the pi home directory.
 * **sudo apt install automake netatalk hplip-gui telnet ttf-mscorefonts-installer**
 * Reply Y to complete the installation.
 * **sudo apt autoremove**
 * Reply Y to complete the operation.
 
2. Install optional Python packages:
 * **sudo pip3 install adafruit-circuitpython-ssd1306**
 
3. Enable and start the pigpio server daemon (pigpiod):
 * **sudo systemctl enable pigpiod**
 * **sudo systemctl start pigpiod**
 * **systemctl status pigpiod**
 
4. Give the user pi permission to administer printers and faxes:
 * **sudo usermod -aG lpadmin pi**
 
5. Install the bash-scripts package, including papamac's bash aliases, scripts, and the netatalk afp.config file.
 * **git clone https://github.com/papamac/bash-scripts**
 * **chmod +x bash-scripts/p2pkg**
 * **cd /usr/local**
 * **sudo -E ~/bash-scripts/p2pkg -gio bash-scripts**
 * Reply Y to confirm the working directory.
 * **sudo rm -r ~/bash-scripts**
 
6. Reboot to enable bash-scripts:
 * **reboot**

## Add HP printers and faxes ##

1. Add Bonjour/avahi-discoverable devices:
 * From the Applications Menu, select Preferences and then HPLIP Toolbox.  A window will pop up with the message “No Installed HP Devices Found.”
 * Click “Setup Device…” and select the “Network/Ethernet/Wireless…” connection type.
 * Click Next and follow the instructions to add the first discoverable printer/fax.
 * After the first printer/fax is added, the HP Device Manager window will reappear.
 * Click the “+” icon, select the “Network/Ethernet/Wireless…” connection type, click Next, and repeat the process until all discoverable devices have been added.

2. Add non-discoverable devices (if any):
 * On the mac, use Network Radar to find the DHCP-assigned IP addresses of all non-discoverable devices.
 * In the HP Device Manager window, click the “+” icon and select the “Network/Ethernet/Wireless…” connection type.
 * Click Show Advanced Options, check Manual Discovery, and enter the IP address of the first non-discoverable device.
 * Click Next and continue to add the first non-discoverable device.
 * Repeat the process if needed for any additional devices.
 * Close the HP Device Manager window.

At this point the disk image can be cloned by launching the SD Card Copier from Menu/Accessories.  This is useful if boot disks for multiple Raspberry Pi's are to be created using this basic configuration.  The SD Card Copier requires an empty SD card or USB drive as the copy destination.  If needed, the Raspberry Pi Imager app can be used to erase an SD card or USB drive on the Mac.

Note that there are issues in cloning a disk image built on a Pi 4b and then using it on a Pi 3b+.  One issue is that the VNC screen resolution cannot be expanded on the Pi 3b+.  There may be other issues as well.  It's best to build/clone a disk image on the same Pi model as the intended target.
