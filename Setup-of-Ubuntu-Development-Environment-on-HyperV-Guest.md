If you wish to modify the code (and you likely will), you can do so directly on the Pi, but it is fairly slow. I find it easier to keep a development Ubuntu configured on a full scale computer that runs fast, and then compile on the Pi only for versions that are fairly stable.  It is also possible to cross-compile on Windows (or other system) and deploy on the Pi, but I have not done that. 

This is a script to configure a development environment as a Hyper-V Guest on Windows (windows 10 x 64 in my case), using Ubuntu Desktop 16.04.01. You could adjust to run in other VM's or physical hardware as needed; this is meant more as an example than a complete list.  This clones the repository, but you could download it as a zip if you do not want ot use git software.

##Create Hyper-V Guest

During HyperV Creation choose: 

- Generation 2
- Not Dynamic memory (sometimes corrupts processes), I used 8G which is generous
- Used Ubuntu 16.04.01 desktop image
- Set secure boot off, two processors (or more or less as you like) 

##Initial configure

During initial configuration, after connecting to the guest, choose defaults except as noted:

- Allow downloads while installing

- Use LVM (in case you want to increase disk size) 

- Continue in uefi mode

- Reboot (I had to power cycle the guest)

- Log in, open terminal and  

        sudo apt-get update
        sudo apt-get install ssh

- You can now SSH to it for further configuration which makes cut/paste and other features more usable.  Note that your SSH profile should include X11 forwarding. Do so, and:

        sudo apt-get dist-upgrade  
        sudo apt-get install git cifs-utils    # the latter needed of caliber is on a windows system (smb could be used)   
        sudo apt-get install qtcreator qt5-default qt5-doc qt5-doc-html qtbase5-examples qtdeclarative5-dev libqt5sql5-sqlite libpoppler-qt5-dev  

##Configure Calibre share

- If you have Caibre on a windows system, set up a share for it.  This example points to a drive, and then lets the path be defined in the program; you could put to the explicit folder with Calibre in this as well, just adjust the code as appropriate for the path name.  This is not a terribly secure way to put in the password, but you can use other techniques if needed: 
 
        sudo mkdir -p /mnt/hostname/folder   
        sudo nano  /etc/fstab      # and add the line:   
            //hostname.domain/folder /mnt/hostname/folder cifs   username=yourwindowsname,password=yourwindowspassword,iocharset=utf8,sec=ntlm 0 0
        sudo mount -a   # check for errors   

##Configure XWindows 

- Install your favorite X11 server on Windows; I used Xming, and am launching from the SSH terminal not the XLaunch but either can work.  Now see if qtcreator works: 

        qtcreator&

- If the above does not work, try xclock to see if the issue is in QT or otherwise.

##Configure git for your use: 

Using git is optional, you could also just download a zip from there. There are a myriad of ways to set git up, what to preset, etc.  This is just a starting point.  The clone gives the URL to the project. 

        git config --global user.email "your@email.domain"
        git config --global user.name "your-github-usename"
        git clone https://github.com/Linwood-F/MusicalPi.git

- At this point you should be able to open the project MusicalPi.pro inside of MusicalPi from QTCreator.

- You should be able to accept the default configuration

- Try doing a build all, it should build (+/- some unused parameter warnings) 

- Review the header file piconstants.h, this contains configuration specific information. In particular you must adjust the MUSICALPI_CALIBRE_PATH constant, maybe others.

###In your Calibre library:

- Put in PDF's that are music

- When scanning PDF's, crop TIGHT around the music to provide the largest image on screen

- Tag each PDF that is musing with the tag "Music" (you can change this if desired in the constants)

###Try It

- Now if you run the project you should see your library appear and be able to display musio	

- How you configure the X-11 server on your machine determines how this appears. The program triest to change to full screen mode, but in a debug environment probably cannot (and should not).  Your screen may appear too small and need to be made larger for display.	

- Review this (https://www.leferguson.com/musicalpi-piano-sheet-music-display-qt-version-runs/) for some running tips.
