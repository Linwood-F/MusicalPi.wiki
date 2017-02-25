*** Editing in progress to update it to Hyper-V technique - Do not use or use with that caveat *** 

These are the steps I used for my Pi setup. It contained a Dell Touchscreen hooked up via HDMI and USB, but no other outside hardware other than power; the Bluetooth and Wifi are used for connectivity.  The Piano I used has a midi player built in, and the program can (optionally) support one via ALSA and a USB Midi port.

I chose Ubuntu Mate as the distribution; I liked the clean interface. I have no reason to think other distributions will not work, but have not tested any others.

##Configure microSD Card

- Download Ubuntu Mate for Pi (as of this writing here), I used 16.04.02 ([general download page](https://ubuntu-mate.org/download/)

- Export the download using 7Zip or other programs to the IMG file.

- Copy the IMG file to the microSD; on Windows I used Win32 Disk Imager, this should produce a bootable disk on the Pi. There is lots of information on other alternatives on the Raspberry Pi site.

- You may want a keyboard and mouse plugged in; I used just the touchscreen for this config, and it did not align properly out of the box due to a setting in the Mate distribution. To correct this, before you move on to the Pi itself, re-mount (if needed) the microSD.

- Edit the config.text (in the root folder, or /boot if you already moved to the Pi and are trying to fix it later) and set disable_overscan to make the monitor fit properly (at least for mine), and also set hdmi_blanking=1 (it probably needs to be added) so it will support auto-powerdown mode on the monitor.

- Put the card in the pi and boot.

##Initial Pi Configuration

- Go through the startup. To use the visual keyboard you need to choose that profile from the top right corner.

- Set the computer name and ID, and set auto-login (so when the piano powers up it is available; if you prefer to have to log in that is fine also). 

- After it boots the first time, due to a bug in the distribution, wifi is not available; reboot a second time.

- Now you may need the keyboard; run this by using the universal access option from the left pulldown.

- Run the Raspberry Pi information option from the Welcome screen, and look a page or so down and run the option to expand the disk space.

- Now you should be able to select the wifi from the pull down menu on the top right, and connect. If entering a long password, you may not have time to do so with the touch keyboard, but you can edit the connection manually and enter the password there.

- Once you get wifi connected it is likely easier to do the rest from a ssh terminal session. SSH may not be installed on desktop by default, if not, open a terminal session and do **sudo apt-get install ssh** to get it available (I think it will come with the Mate Pi version, it is not on the default ubuntu for intel, but different versions may vary).

- Reboot so you get a clean book with full disk

- Once back up, start a terminal session and enter ifconfig and get the IP (or get it from your DHCP server) 

##Config Best Done from a Real Keyboard/Mouse (e.g. ssh session)

- You can use the wifi connection manager and let it connect automatically, or it may be better to hardcode the wlan info at this point by editing the /etc/network/interfaces file: 

        auto wlan0
        iface wlan0 inet dhcp
               wpa-ssid YOURSSID
               wpa-psk YOURPASSWORD

- If necessary put in a reservation.  You could also change the above to hard code the IP address in addition to the SSID/password.

- Consider updating the Pi firmware, e.g. from [here](https://github.com/Hexxeh/rpi-update). 

- Update the distribution: 

        sudo apt-get update     # I found it necessary to reboot before this would unlock
        sudo apt-get dist-upgrade

- The following commands generally update the onboard keyboard, lock screen, etc.: 

        gsettings set  org.mate.screensaver   lock-enabled      false
        gsettings set  org.onboard.auto-show  enabled           true 
        gsettings set  org.onboard.auto-show  hide-on-key-press false
        gsettings set  org.onboard.window     docking-enabled   false
        gsettings set  org.onboard            layout            "/usr/share/onboard/Full Keyboard.onboard"
        dbus-launch gsettings set org.mate.interface accessibility true
        dbus-launch gsettings set org.gnome.desktop.a11y.applications screen-keyboard-enabled false

- To run the keyboard in auto-show mode you need accessibility enabled.  The above tries (and a few other things I attempted) would not work, so the very first time you activate Onboard (and you should now on the touchscreen), it will prompt to enable accessibility.  Do so and log out/in.

- Install the software prerequisites:

        sudo apt-get git cifs-utils        # the latter needed of calibre is on a windows system (smb could be used) 
        sudo apt-get install qtcreator qt5-default qt5-doc qt5-doc-html qtbase5-examples qtdeclarative5-dev libqt5sql5-sqlite libpoppler-qt5-dev

##Configure Calibre share

- If you have Caibre on a windows system, set up a share for it.  This example points to a drive, and then lets the path be defined in the program; you could put to the explicit folder with Calibre in this as well, just adjust the code as appropriate for the path name.  This is not a terribly secure way to put in the password, but you can use other techniques if needed: 
 
        sudo mkdir -p /mnt/hostname/folder   
        sudo nano  /etc/fstab      # and add the line:   
            //hostname.domain/folder /mnt/hostname/folder cifs   username=yourwindowsname,password=yourwindowspassword,iocharset=utf8,sec=ntlm 0 0
        mount -a   # check for errors   

##Pull down software and build

If you are using a development system, you may want to copy software from there to this system.  If not, you can just clone the git repository to this system and build directly.  The latter can be done like this:

        git clone https://github.com/Linwood-F/MusicalPi.git
        cd MusicalPi
        qmake
        make

##Setup to start automatically

I find the simplest is to place an entry for auto-start.  

    nano ~/.config/autostart/startMusicalPi.desktop    # create file and add lines as follows
    [Desktop Entry]
    Type=Application
    Path=/home/useraccount/MusicalPi
    Exec=/home/useraccount/MusicalPi/MusicalPi
    X-MATE-Autostart-enabled=true
    Name=MusicalPi
    Comment=Sheet Music Reader
    Icon=/home/ferguson/MusicalPi/MusicalPi.gif
    Categories=Utility


This should automatically invoke the program on startup. I also found that despite having everything I could find set up, Onboard would not routinely start on startup, and needed to be manually invoked. This seemed to work around it:
 
    nano ~/.config/autostart/startOnboard.desktop    # create file and add lines as follows
    [Desktop Entry]
    Type=Application
    Exec=onboard
    Hidden=false
    X-MATE-Autostart-enabled=true
    Name=Virtual Keyboard
    Comment=Virtual Keyboard


Finally it is handy to have the application listed in the menus and on the desktop, that can be done as follows.  The same file can be used for all three purposes. This puts it into the Utilities (Accessories) menu, you can adjust as you prefer: 

    mkdir -p ~/.local/share/applications
    ln ~/.config/autostart/startMusicalPi.desktop  ~/.local/share/applications/MusicalPi.desktop
    ln ~/.config/autostart/startMusicalPi.desktop  ~/Desktop/MusicalPi.desktop
    chmod +x  ~/.config/autostart/startMusicalPi.desktop

##Reboot and try it

Hopefully it will start and run, and see the library.

Note that the above also should set up QTCreator so you could in theory edit on the pi, or you can set up a development environment on a more capable system.