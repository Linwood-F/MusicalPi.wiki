If you wish to modify the code (and you likely will), you can do so directly on the Pi, but it is fairly slow. I find it easier to keep a development Ubuntu configured on a full scale computer that runs fast, and then compile on the Pi only for versions that are fairly stable.  It is also possible to cross-compile on Windows (or other system) and deploy on the Pi, but I have not done that. 

This is a script to configure a development environment as a Hyper-V Guest on Windows (windows 10 x 64 in my case), using Ubuntu Desktop. You could adjust to run in other VM's or physical hardware as needed; this is meant more as an example than a complete list.  This clones the repository, but you could download it as a zip if you do not want to use git software. You can also fork my distribution, then use your fork as a mechanism to transport changes to the Pi, which is quite convenient (and you could do pull requests here if you wish to contribute to my copy).

This set of instructions builds poppler and qt5 and qtcreator from source, so it is the most current. I do not think that is necessary, as I believe the code uses nothing that is not in QT5.5.1 which is what was present in the distro versions last time I looked.  Some details [here](https://wiki.qt.io/Building_Qt_5_from_Git) and [here](https://wiki.qt.io/Building_Qt_Creator_from_Git).

**Create Hyper-V Guest**

During HyperV Creation choose: 

- Generation 2
- Not Dynamic memory (sometimes corrupts processes), I used 8G which is generous
- Used Ubuntu 16.04.02 desktop image
- Set secure boot off, two processors (or more or less as you like) 

**Initial configure**

During initial configuration, after connecting to the guest, choose defaults except as noted:

- Allow downloads while installing

- Use LVM (in case you want to increase disk size) 

- Continue in uefi mode, with defaults and reasonable names, user ID's, etc.

- Reboot (I had to power cycle the guest)

- Log in, open terminal and  

        sudo apt-get update
        sudo apt-get install ssh

- You can now SSH to it for further configuration which makes cut/paste and other features more usable.  Note that your SSH profile should include X11 forwarding. Do so, and:

        sudo apt-get dist-upgrade  
        sudo apt-get install git cifs-utils    # the latter needed of calibre is on a windows system (smb could be used also)   
        sudo apt-get install libasound2-dev  # needed for midi player ASLA sequencer 

- Now edit the file **/etc/apt/sources.list** and change all the lines containing **# deb-sec** to remove the comment character, so they are active (this is needed to download some of the items below).  Then proceed with more installs

        sudo apt-get install libfontconfig1-dev libfreetype6-dev libx11-dev libxext-dev libxfixes-dev libxi-dev libxrender-dev libxcb1-dev libx11-xcb-dev libxcb-glx0-dev 
        sudo apt-get install build-essential perl python git  '^libxcb.*-dev' libx11-xcb-dev libglu1-mesa-dev libxrender-dev libxi-dev
        sudo apt-get install libatspi2.0-dev libdbus-1-dev
        sudo apt-get install libsqlite3-dev sqlite3 sqlite libsqlite0-dev  cifs-utils libegl1-mesa-dev
        sudo apt-get install libfontconfig1-dev
        sudo apt-get install cmake libjpeg-turbo8-dev libtiff5-dev libopenjpeg-dev

- Now create a build directory for QTCreator and QT itself, and pull those down and build.  They are built in "shadow" directories based on QT's recommendations.  First qt itself:

        mkdir ~/qt-build
        git clone git://code.qt.io/qt/qt5.git
        cd qt5
        git checkout 5.8       ## only if you wish a specific version 
        ./init-repository --module-subset=default,-qtwebkit,-qtwebkit-examples   
        cd ~/qt-build

- Continue with the configure, but note the documentation recommends using -no-gtkstyle, but I could not get that to work (it says there is no such parameter).    I tried a number of things for configure, some aimed at getting webkit to build (but not needed for this project). These should work, but by no means is it necessarily the best. Note this sets up for an install to the default (distro) location, NOT the usual /usr/local location for home-built code.

         ~/qt5/configure -confirm-license  -opensource -prefix /usr  -qt-pcre

        make -j4    # number of cores after the j

- All the rest assumes things go in the normal place; you could work from your shadow directory, but this installs:

        sudo make install 

- Now build creator:

        cd ~
        mkdir ~/qt-creator-build
        git clone --recursive https://code.qt.io/qt-creator/qt-creator.git
        cd ~/qt-creator-build
        qmake -r ../qt-creator/qtcreator.pro

        make -j3
        sudo make install 

- One reason I built poppler from source was to avoid the dependencies where it will pull down QT software on install, but another was to get the latest version.  Build it now: 

        cd ~
        git clone https://anongit.freedesktop.org/git/poppler/poppler.git
        cd poppler
        cmake -G 'Unix Makefiles' -DCMAKE_INSTALL_PREFIX:path=/usr
        make -j4
        sudo make install 

- Note that the above requests the path be the non-local default, but when I run it, poppler ignores the prefix and installs in /usr/local, so make sure there's not also a distro/ppa installed version in /usr.

**Configure Calibre share**

- If you have Caibre on a windows system, set up a share for it.  This example points to a drive, and then lets the path be defined in the program; you could put to the explicit folder with Calibre in this as well, just adjust the code as appropriate for the path name.  This is not a terribly secure way to put in the password, but you can use other techniques if needed: 
 
        sudo mkdir -p /mnt/hostname/folder   
        sudo nano  /etc/fstab      # and add the line:   
            //hostname.domain/folder /mnt/hostname/folder cifs   username=yourwindowsname,password=yourwindowspassword,iocharset=utf8,sec=ntlm,uid=linuxuser,gid=linuxuser,nobrl 0 0
        sudo mount -a   # check for errors   

- The "nobrl" (No Byte Range Locking) is required for write access to the database. It is worth noting that concurrent write access to a SQLite database on a share is not recommended, and using the write feature may introduce a corruption risk to the shared database, especially if you update Calibre at the same instant MusicalPi updates it.  MusicalPi reduces that risk by holding the database open only for the instant it needs to write. 

**Configure XWindows **

- Install your favorite X11 server on Windows; I used Xming, and am launching from the SSH terminal not the XLaunch but either can work.  Now see if qtcreator works: 

        qtcreator&

- If the above does not work, try xclock to see if the issue is in QT or otherwise.

**Configure git for your use: **

Using git is optional, you could also just download a zip from there. There are a myriad of ways to set git up, what to preset, etc.  This is just a starting point.  The clone gives the URL to the project. 

        cd ~
        git clone https://github.com/Linwood-F/MusicalPi.git

- You will need MidiFile, which is a project at Github at craigsapp/midifile, but I made some slight changes, so unless it has been updated, use my fork and branch as follows.  The change is addition of two more logical functions for determining midi item types: 

        cd ~
        git clone https://github.com/Linwood-F/midifile.git
        cd midifile
        git checkout addKeyTimeSignatures
        make

- I leave the midifile in the build directory, not installed, but you could adjust (and associated musicalpi.pro file)

- At this point you should be able to open the project MusicalPi.pro inside of MusicalPi from QTCreator.

- You should be able to accept the default configuration

- Try doing a build all, it should build (+/- some unused parameter warnings) 

- Review the header file piconstants.h, this contains configuration specific information. In particular you must adjust the MUSICALPI_CALIBRE_PATH constant, maybe others.

**In your Calibre library:**

- Put in PDF's that are music

- When scanning PDF's, crop TIGHT around the music to provide the largest image on screen

- Tag each PDF that is musing with the tag "Music" (you can change this if desired in the constants)

**Try It**

- Now if you run the project you should see your library appear and be able to display music.	

- Note that most settings are not in piconstants.h but in the settings file, which has defaults contained in the oursettings.cpp file.  However, rather than changing them there, just run the program (let it fail on the library -- hopefully it will at least run), and go into settings and correct paths, midi ports, etc.  Midi port only matters if you have an external midi keyboard.

- How you configure the X-11 server on your machine determines how this appears. The program tries to change to full screen mode, but in a debug environment probably cannot (and should not).  Your screen may appear too small and need to be made larger for display.  Conversely, mine sometimes comes up off screen and you have to use a trick to get it back (click Xming, right click on the icon for the new window you cannot see, click "move", touch the right or left arrow key (before moving the mouse), then move the mouse and it drags the window back on). 

- Review this (https://www.leferguson.com/musicalpi-piano-sheet-music-display-qt-version-runs/) for some running tips.

**Using Midi over network **

The Hyper-V obviously will not have a USB port for connection to a midi device.  If you have the Pi on a piano with a midi device, you can of course just play there, not in the Hyper-V environment.  There is another option however - qmidinet. 

- Install it on both HyperV and the Pi via:

        sudo apt-get install qmidinet   

- On Hyper-V, set up the master as follows in a terminal window that you leave up while debugging: 

        qmidinet --alsa-midi=1 --jack-midi=0 --no-gui

- Normally this will create a network port of 128, go into the Musical Pi settings on HyperV and use that.

- On the Pi itself, after installing qmidinet, do this: 


        qmidinet --alsa-midi=1 --jack-midi=0 --nogui
        aconnect -l   

- This should show you available ports.  Find your midi device (mine is 20), and the qmidiport (usually 128), and:

        aconnect 128:0 20:0

- The above connects the network port to the physical port.  Note that most of the documentation discusses using jack with qmidinet, but jack (jackd, jackd2) is not needed in this situation. 

The above works for me, but is a bit flakey.  periodically, if left overnight, it just stops working and you have to start over.  There are a couple of useful tools for debugging it.  Already mentioned is **aconnect -l** which should show ports. Also try pmidi on the pi (**sudo apt-get install pmidi**), in a couple ways: 

        pmidi -l  # show ports available
        pmidi -p20 somemidifile.mid 

The former will list available ports, to ensure you have a physical port visible, and to see if you can play to it. Once you have that working, do the qmidinet and the pmidi from the HyperV. If all that works, MusicalPi should work as well. If it doesn't, work on the configuration.  Note that aplay and similar ALSA utilities will NOT work on the HyperV system because there's no usable sound card, that's why aconnect is only mentioned for the Pi.