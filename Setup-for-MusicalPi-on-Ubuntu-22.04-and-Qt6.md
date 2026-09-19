My Z83 system seemed increasingly slow (changing perspective I guess), and I decided it was time for a change. I purchased a Intel NUC11TNHV50L kit system, added some memory and nvme disk, and had FAR less trouble getting things working than with the knockoff Z83 system. On the other hand, five years or so later, Qt had changed quite a lot, and bringing the code up to date was more of a challenge (rusty C++ skills did not help.

This is what should be a working version for a similar system; it is pretty hardware neutral so long as it is a modern system that works with Ubuntu 22.04.  I used wayland but I do not think it matters if you choose x-org. 
   
I use Viewsonic Touch Screen (TD2455) hooked up via HDMI and USB and a bluetooth pedal for page turns. The Piano I used has a midi player built in (it is a PianoDisc system), and the program can (optionally) support one via ALSA and a USB Midi port. I also used the media capabilities in Linux for playing Pianodisc music (which is audio-encoded midi, for which they have a large collection). 

This version will just presume you also use midi and pianodisc; you might not, just ignore those portions.

In this case I did all the development on the Hyper-V version because it was easier and faster, and pulled down the code for a final compile on the NUC.  You could just do the development on the NUC, I think; the way I installed Qt and pre-requisites should have everything there.

Note that in the below, the scripts can be copied and pasted as you go, but there are some replacements you should do first.  The simple way is to copy this entire script to a text editor and then replace as follows: 

```
MYACCT = your unix account (and in the CIFS section the file server account)
MYDOMAIN = your local DNS domain (if applicable, or use IP addresses) 
MYFILESERVER = the server name portion of the CIFS server
MYDISKDRIVE = the drive share name of your CIFS share 
MYWINDOWSACCT = Windows account for file share
MYSMBPASSWORD = password for file share
MYIPCIDR = IP Address desired (x.x.x.x/b)
MYROUTER = IP address of router 
MYETHERNET = Ethernet device name 
```

**Load Ubuntu and Initial Install**

- You will want a keyboard plugged in to get started (the touchscreen makes for a decent mouse though you might prefer a real one) notably if you need bios changes, or to do the initial install. 

- Download Ubuntu 22.04 (or later) and copy to a bootable flash drive (balenaEtcher is what I used). 

- Put the USB Drive in the PC and boot from the USB.  This requires you hit F2 at a particularly lucky moment, so keep trying until you can manage to hit it. Configure machine to auto-boot after power failure (it defaults to stay off), and any other changes you like in the UEFI.  Surprisingly I found secure boot still worked with the Linux distro. 

- Start the install, I used Minimal Installation, Download updates, erase disk, Install without LVM (you may want it if you think you might change configurations), no encryption of disk, and set auto-login when it asks.

**Ubuntu Configuration**

- Hook up ethernet to internal network (I did not try using wifi, but it should be obvious how to configure; over the long haul I find ethernet much more reliable for a system that just sits and runs 24x7). 

- After first boot, you can open a terminal window and use:

```
ip addr   # note address, update to static reservation if desired 
sudo apt install ssh 
```

- At this point you can do the rest of the configuration from ssh from a real computer if you prefer, or continue from the touchscreen and/or a keyboard plugged in.

- Get to a shell prompt and run the following (you should not try to copy/paste the entire thing as some may prompt and will screw up the paste-in):

```
sudo apt update 
sudo apt dist-upgrade
sudo apt install -y libxcb-xinerama0    # required for installer from QT to even run
```

- Go to the QT site and download the installer, should be something like: qt-unified-linux-x64-4.5.1-online.run

```
chmod +x ./Downloads/qt-unified-linux-x64-4.5.1-online.run
```

- Run it.  You need an account on their site to download, it's free, do the open source options.

- We are going to build everything here, since otherwise it's painful to get all the libraries and such in the right place, and ensure you have matching versions.  Run the installer and select Qt/QT6.4.2 (remove android and sources, 3D and QT 5), Qt Developer / Creator 9.0.1, CMake 3.24.2 (or possibly later versions though you'll need to work out any compatibility issues). 

- Now edit the file **/etc/apt/sources.list** and change all the lines containing **# deb-sec** to remove the comment character, so they are active (this is needed to download some of the items below).  

```
sudo apt install -y git cifs-utils    # the latter needed of calibre is on a windows system (smb could be used also)   
sudo apt install -y libasound2-dev  # needed for midi player ASLA sequencer 
sudo apt install -y libfontconfig1-dev libfreetype6-dev libx11-dev libxext-dev libxfixes-dev libxi-dev 
sudo apt install -y build-essential perl git  '^libxcb.*-dev' libx11-xcb-dev libglu1-mesa-dev libxrender-dev libxi-dev
sudo apt install -y libatspi2.0-dev libdbus-1-dev libxrender-dev libxcb1-dev libx11-xcb-dev libxcb-glx0-dev 
sudo apt install -y libsqlite3-dev sqlite3 sqlite libsqlite0-dev  cifs-utils libegl1-mesa-dev
sudo apt install -y cmake libjpeg-turbo8-dev libtiff5-dev 
sudo apt install -y libnss3-dev libboost-all-dev libcairo2-dev libqt6dbus6
sudo apt install -y libgirepository1.0-dev libgtk-3-dev libcurl4-openssl-dev  libopenjp2-7-dev liblcms2-dev
sudo apt autoremove 
```

- Change from network manager to netplan and hardcode the IP addresses (you do not HAVE to do this, but it makes management easier).  To do so use something like this (use ip link to get the ethernet device).  

```
sudo nano /etc/netplan/50-my-netplan.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    MYETHERNET:
      dhcp4: false
      addresses: [ MYIPCIDR/24 ]
      routes:
        - to: default
          via: MYROUTER
      nameservers:
        addresses: [ MYROUTER ]
        search: [ MYDOMAIN.COM ]

sudo mv /etc/netplan/01-network-manager-all.yaml /etc/netplan/01-network-manager-all.yaml.save
 
sudo netplan apply   # check for errors, you might have to do it twice 
```

- The following commands update the lock screen, etc. : 

```
# Be sure you are not in root 
gsettings set org.gnome.desktop.screensaver lock-enabled false
gsettings set org.gnome.desktop.session idle-delay 1800
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
```

- Do a reboot and make sure all this stuff works and it comes back up OK.

**Configure Calibre share**

- If you have Caibre on a windows system, set up a share for it.  This example points to a drive, and then lets the path be defined in the program; you could put to the explicit folder with Calibre in this as well, just adjust the code as appropriate for the path name.  This is not a terribly secure way to put in the password, but you can use other techniques if needed: 

```
sudo mkdir -p /mnt/MYFILESERVER/MYDISKDRIVE 
sudo nano  /etc/fstab      # and add the line:   
//MYFILESERVER.MYDOMAIN/MYDISKDRIVE /mnt/MYFILESERVER/MYDISKDRIVE cifs   vers=3.0,username=MYWINDOWSACCT,password=MYSMBPASSWORD,iocharset=utf8,uid=MYACCT,gid=MYACCT,nobrl 0 0

sudo mount -a   # check for errors   
```

- The "nobrl" (No Byte Range Locking) is required for write access to the database. It is worth noting that concurrent write access to a SQLite database on a share is not recommended, and using the write feature may introduce a corruption risk to the shared database, especially if you update Calibre at the same instant MusicalPi updates it.  MusicalPi reduces that risk by holding the database open only for the instant it needs to write. 

**Pull down software and build**

- You will need MidiFile, which is a project at Github at craigsapp/midifile, but I made some slight changes, so unless it has been updated, use my fork and branch as follows. The change is addition of two more logical functions for determining midi item types:

```
# if in root exit out to unprivileged mode
cd ~
git clone https://github.com/Linwood-F/midifile.git
cd midifile
git checkout addKeyTimeSignatures
make library 
```

- Next Poppler 

```
#Exit any sudo so this is a non-root ID
cd ~
git clone https://anongit.freedesktop.org/git/poppler/poppler.git
cd ~/poppler
mkdir build
cd build
cmake .. -G 'Unix Makefiles' -DCMAKE_INSTALL_PREFIX:path=/usr -DENABLE_QT6=TRUE -DENABLE_QT5=FALSE -DTESTDATADIR=../../poppler_test/test -DCMAKE_PREFIX_PATH=/home/ferguson/Qt/6.4.2/gcc_64
make 
sudo make install 
```

- If you are using a development system, you may want to copy software from there to this system.  If not, you can just clone the git repository to this system and build directly.  Or if you fork my release, you can clone that.  We pulled this down earlier, so let's build: 

```
#Be sure you are not in root 
cd ~
git clone https://github.com/Linwood-F/MusicalPi.git
cd ~/MusicalPi
../Qt/6.4.2/gcc_64/bin/qmake
make 
```

- If you want it, enable remote access (these seem to obviate changes in settings/sharing, not sure why):  

```
sudo apt install -y xrdp
sudo systemctl status xrdp   # check running
sudo adduser xrdp ssl-cert
sudo systemctl restart xrdp
```

**Kodi and Pianodisc music** 

Here begins a long story I will just skip, of trying to get this computer to take the place of the Apple Airport Express that comes with every Pianodisc system. Instead just some solutions. I decided we wanted to move our Pianodisc music library (over 1000 songs of piano or piano + accompaniment) onto the new MusicalPi system, so one could play not only Midi from there, but also the purpose-arranged Pianodisc music.  That music is audio, not midi, and no converter (other than their hardware) could be found for changing to Midi.  Plus many tracks have accompaniment, e.g. orchestra, and that requires audio. The Pianodisc standard is iTunes, through Airplay.

I experimented with various iTunes look-alike, but Apples encryption made actually using the Airplay problematic, so I shifted to using the Pi's output itself, and playing directly there. Doing that offered several alternatives, like Rhythmbox (in the distro), Audacious, etc.  I settled on the relatively straightforward path of Rhythmbox at first, then later (as mentioned far below) ended up using Media Monkey as an organizer, and Kodi as a player. 

If using Kodi for Pianodisc music, where one channel is encoded midi and one is audio, you can use the balance to change the relative loudness of the piano and the included audio.

Install KODI for pianodisc music (if you plan to use it): 

```
	sudo apt install kodi 
```

If using Kodi, I also suggest (Note: Kodi seems to hang with RDP for reasons unclear): 

    - Settings, Interface, Skin - use default, estouch was flakey but you can try it
    - Settings, Interface, Skin, Configure Skin, Home Menu, Remove everything but Music
    - Settings, Interface, Skin, Configure Skin, General, Enable touch mode
    - System, Display mode = windowed
    - Services, Control, Allow Control via HTTP 8080,  username kodi password kodi (or as you prefer) 
    - Interface, Screensaver: none
    - Exit settings, Select Music, sources, Add the pianodisc music share - it should scan when done.

- Go to the Ubuntu Gui, Settings, About, Software Updates, Updates, Check = Never

**In your Calibre library:**

- Put in PDF's that are music

- When scanning PDF's, crop TIGHT around the music to provide the largest image on screen

- Tag each PDF that is musing with the tag "Music" (you can change this if desired in the constants)

**Try It**

- Now if you run the project you should see your library appear and be able to display music.  You should run it the first times from terminal (e.g. open terminal, then ./MusicalPi/MusicalPi) as the debug info will appear in this window, and any problems may be more readily apparent. 

- Note that most settings are not in piconstants.h but in the settings file, which has defaults contained in the oursettings.cpp file.  However, rather than changing them there, just run the program (let it fail on the library -- hopefully it will at least run), and go into settings and correct paths, midi ports, etc.  Midi port only matters if you have an external midi keyboard.

**Setup Desktop and to start automatically**

Create the desktop entries for Musical Pi:  

```
mkdir -p ~/.local/share/applications
mkdir -p ~/.config/autostart

cat << [EOF] > ~/.local/share/applications/startMusicalPi.desktop
[Desktop Entry]
Type=Application
Path=$PWD/MusicalPi_Kit
Exec=$PWD/MusicalPi_Kit/MusicalPi
X-MATE-Autostart-enabled=true
Name=MusicalPi
Comment=Sheet Music Reader
Icon=$PWD/MusicalPi/MusicalPi.gif
Categories=Utility
[EOF]
```

This should put the program as an application (we'll autostart in a minute). 

Do the same for Kodi.  Kodi might already be there, delete it from the GUI if so.  

```
cat << [EOF] > ~/.local/share/applications/startKodi.desktop
[Desktop Entry]
Type=Application
Exec=/usr/bin/kodi
Name=Kodi
Comment=Kodi Pianodisk Player
Categories=Utility
Icon=/usr/share/icons/hicolor/48x48/apps/kodi.png
[EOF] 
```

Get rid of the system version (will this come back?): sudo rm /usr/share/applications/kodi.desktop

The above put the items in as applications, now set as executable, and auto-start. 

```
chmod +x  ~/.local/share/applications/startMusicalPi.desktop
chmod +x  ~/.local/share/applications/startKodi.desktop
ln ~/.local/share/applications/startMusicalPi.desktop  ~/.config/autostart/MusicalPi.desktop
ln ~/.local/share/applications/startKodi.desktop       ~/.config/autostart/Kodi.desktop
```

You can put them on the dock bar by using the GUI, just long press (or right click) on Kodi and MusicalPi and "Add to favorites". 

**Reboot and try it**
    
**Other info** 

If desirable install network monitoring: 

```
sudo apt install zabbix-agent
sudo nano /etc/zabbix/zabbix_agentd.conf  # modify as needed
```

I used the following program to build playlists (which then also builds scripts for Home Assistant).  Before running it, you need to set up a couple more items: 

```
sudo apt install sqlite3 libdbd-sqlite3-perl

#!/usr/bin/perl -w
  
    use strict;
    use warnings;
    use Data::Dumper;
    #use File::Basename;
    use DBI;
    #use lib dirname($0);
    
    my $playlistPath = "/home/ferguson/.kodi/userdata/playlists/music/";
    my $mm5Path = "/mnt/lef/t/MediaMonkey 5/portable/MM5.db";
    my $pdPath = '\\mnt\\lef\\t\\';
    my $dbh = DBI->connect('dbi:SQLite:dbname='.$mm5Path,'','',{AutoCommit=>1,RaiseError=>1,PrintError=>0});
    
    # Get rid of existing playlists (all!)
    
    my $errors;
    while ($_ = glob($playlistPath . "*" ) )
    {
       next if -d $_;
       unlink($_)  or ++$errors, warn("Can't remove $_: $!");
    }
    exit(1) if $errors;
    
    # Get a list of playlists
    
    my $stmt1 = qq(select IDPlaylist,replace(pl.PlaylistName," ","_")  from Playlists pl where PlaylistName like 'Pianodisc%');
    my $sth1 = $dbh->prepare( $stmt1 );
    my $rv1 = $sth1->execute() or die $DBI::errstr;
    
    while(my @row1 = $sth1->fetchrow_array())
      {
        my $alias = $row1[1];           # Call it "Piano" not "Pianodisc"  in Home Assistant for the activate command
        $alias =~ s/Pianodisc/Piano/g;
        $alias =~ s/_/ /g;
    
        print "play_". lc  $row1[1] . ":\n";
        print "  alias: " . $alias . "\n";
        print "  sequence:\n";
        print "  - data:\n";
        print "      method: Player.Open\n";
        print "      entity_id: media_player.notes\n";
        print "      item: { file:  \"special://profile/playlists/music/" . $row1[1] . ".m3u\"}\n";
        print "    service: kodi.call_method\n\n";
    
        # Dump into the playlist all the titles
    
        my $filename = $playlistPath  . $row1[1] . ".m3u";
        open (my $fh, ">", $filename) or die "Could not open file $filename due to $!";
        my $stmt2 = "select replace(replace(s.SongPath,':\\',\"$pdPath\"),'\\','/')  " .
                    "from Playlists pl " .
                    "inner join PlaylistSongs ps on ps.IDPlaylist = pl.IDPlaylist  " .
                    "inner join Songs s on s.ID=ps.IDSong  " .
                    "where pl.IDPlaylist =  " . $row1[0] . " " .
                    "order by ps.SongOrder";
        my $sth2 = $dbh->prepare( $stmt2 );
        my $rv2 = $sth2->execute() or die $DBI::errstr;
        while(my @row2 = $sth2->fetchrow_array())
        {
          print $fh $row2[0]. "\n";
        }
        close $fh;
      }
    
    $dbh->disconnect();
```


**Home Assistant and Remote Control**

In late 2019 I decided to redo some of this to get remote control of the playback from the pianodisc library, notably from Home Assistant, which I had been using for automation. This turned out to be surprisingly difficult. My goal was to have a media library somewhere, and be able to play it from a decent UI on the piano, but also to play items from it from something Home Assistant could control. And Rhythmbox did not look controllable, at least not with anything out of the box. 

I went through a number of attempts - mopidy had an awful user interface, and did not seem to bring much to the party, though it did have a renderer that I could access.  I tried setting up the attached linux box as itself a renderer with gmediarender without success -- it would just hang.  I then tried the source version (gmrender-resurrect) which was a bit later, and it worked fine so long as I was running it manually, I could not get it working as a server (pulse audio issues).  I did get to work, but decided it did not really solve my problem, as it was not itself a client.  I could probably have made it work, somehow extracting info from Rhythmbox, building static lists in Home Assistant, but I would still be using Rhythmbox also.  See, I wanted a media library that I could incorporate regular music into as well, for use on other speakers but with Home Assistant.

Clementine -- it had a Home Assistant control but... astoundingly... it could not play tracks.  Why someone thought a remote control that ONLY could do volume, etc. was useful, but no track selection, boggles my mind.

Plex - I spent a lot of time on plex, and besides being incredibly aggressive at wanting me to set up an account, it just did not solve my problems.  I could play music locally from it, with a 3rd party player, but I could not seem to remote control that player.  And you cannot (as best I can tell) tell the server to play music on its own. Pass.

I finally ended up with good ole Kodi, and MediaMonkey (beta 5.0). I had been using MediaMonkey for a while for regular audio tracks, and thought I could finagle it to solve this problem.  Ideally I would use their server, and a MM linux client, and have remote control...  yeah, they are FAR from that.  But, I can use MM5 to be an organizer, then with a bit of SQL magic and overlaying the library folders, let Kodi handle the pianodisc tracks and playing.

Anyway, the above has been modified a bit to include Kodi in it, for that reason, and remove Rhythmbox.

**Update 9/29/2026 - Music Assistant & Squeezelite**

Squeezelite installed using Ubuntu package squeezelite-pulseaudio.

Disabled the packaged system-wide squeezelite service because audio is managed by the logged-in ferguson user's PipeWire/PulseAudio session.

Squeezelite instead runs as the auto logged in user systemd user service and outputs to:

alsa_output.usb-Google_USB-C_to_3.5mm-Headphone_Adapter_FLK71002052020A79W046ED-00.analog-stereo

mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/squeezelite.service

    [Unit]
    Description=Squeezelite Music Assistant Player
    After=pipewire.service pipewire-pulse.service
    Wants=pipewire.service pipewire-pulse.service
    
    [Service]
    ExecStart=/usr/bin/squeezelite -n Piano -o alsa_output.usb-Google_USB-C_to_3.5mm-Headphone_Adapter_FLK71002052020A79W046ED-00.analog-stereo
    Restart=on-failure
    RestartSec=5
    
    [Install]
    WantedBy=default.target


Got RDP working by setting the keyright (Passwords / Seahorse) to a blank password, then forcing in the actual passwords with 

    sudo -u ferguson \
      XDG_RUNTIME_DIR=/run/user/1000 \
      DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus \
      grdctl rdp set-credentials myusername 'MY-RDP-PASSWORD'

Also set the system volume for this path to 100% (and control it in Music Assistant): 

    wpctl set-volume @DEFAULT_AUDIO_SINK@ 1.00

That is sticky and survives reboots. 
