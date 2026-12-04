This is an update (December 2026) to [Setup for MusicalPi on Ubuntu 22.04 and Qt6](Setup-for-MusicalPi-on-Ubuntu-22.04-and-Qt6). I am still using the Intel NUC11TNHV50L, ViewSonic TD2455 touchscreen (HDMI and USB), Bluetooth page-turn pedal and USB MIDI interface to the PianoDisc system.

The big change this time is that Qt, Qt Creator and Poppler are all available from the Ubuntu distribution. There is no longer a need for the Qt installer or to build Poppler from source. The changes I made to MidiFile years ago are also in the upstream version now, so my fork is no longer needed. This simplifies the setup and build considerably. 

I tested this on both my existing Hyper-V development VM and the production NUC, running Ubuntu 24.04.5 LTS. Both now build and run from the same GitHub master branch. The VM can also play the actual piano over the network. The fresh-install portions of these instructions are based on the previous setup; this time I upgraded existing installations rather than installing from scratch.

## Load Ubuntu and initial install

If starting from scratch, download Ubuntu 24.04 LTS and make a bootable USB drive. For the NUC, F2 gets into BIOS setup and F10 gets to the boot menu. I use Ethernet, automatic login, and have the BIOS configured to turn the computer back on after a power failure. I use Wayland on the NUC.

## Ubuntu configuration

From a terminal (or SSH after installing it):

```bash
sudo apt update
sudo apt dist-upgrade
sudo apt install openssh-server
```

Install the development packages:

```bash
sudo apt install build-essential git qt6-base-dev qmake6 qt6-wayland \
    libqt6sql6-sqlite libpoppler-qt6-dev libasound2-dev qtcreator
```

Add `gdb` if needed for debugging, `cifs-utils` if using a Windows share, and `alsa-utils` for MIDI testing. These packages were tested on both upgraded systems; a fresh installation may need other packages.

As of this writing the distribution provides Qt 6.4.2, Qt Creator 13.0, Poppler 24.02 and GCC 13. The distribution packages get their updates through APT. No separate Qt or Poppler installation is needed.

On the piano I do not want the screen locked or the computer suspended. Run these as the desktop user, not root:

```bash
gsettings set org.gnome.desktop.screensaver lock-enabled false
gsettings set org.gnome.desktop.session idle-delay 900
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
```

I keep the screen blanking enabled (15 minutes) so the monitor goes into standby, but the computer remains awake. See the appliance configuration appendix for disabling automatic update pop-ups.

## Configure Calibre share

MusicalPi reads the Calibre database and PDF files directly, not through the Calibre server. The library may be local or on a file server. If using a Windows share, install `cifs-utils` and arrange for it to be mounted at boot. For example, substitute your own names in the following:

```bash
sudo mkdir -p /mnt/MYFILESERVER/MYDISKDRIVE
sudo nano /etc/fstab
```

Add a line such as this (the credentials file should be root-owned and mode 600, containing `username=` and `password=` and, if needed, `domain=`). This read-only mount and separate credentials file are suggested improvements to the older example, not a newly tested configuration:

```text
//MYFILESERVER/MYDISKDRIVE /mnt/MYFILESERVER/MYDISKDRIVE cifs vers=3.0,credentials=/etc/samba/calibre.credentials,uid=MYACCT,gid=MYACCT,iocharset=utf8,ro,_netdev 0 0
```

```bash
sudo mount -a
```

## Pull down software and build

Do this as your normal user, not root. The two source directories need to be next to each other. Start with MidiFile:

```bash
cd ~
git clone https://github.com/craigsapp/midifile.git
cd midifile
make library
git log -1 --oneline
```

This produces `lib/libmidifile.a`, which gets linked into MusicalPi. No `make install` is needed. The upstream version reviewed for this update was `98917df5` (June 2025). Record the revision used if you want to reproduce a build later.

Now MusicalPi. All of the changes have been merged into `master`, which is the authoritative source.

```bash
cd ~
git clone -b master https://github.com/Linwood-F/MusicalPi.git
mkdir -p ~/build-MusicalPi ~/MusicalPi_Kit
cd ~/build-MusicalPi
/usr/bin/qmake6 ~/MusicalPi/MusicalPi.pro
make -j"$(nproc)"
```

The output is `~/MusicalPi_Kit/MusicalPi`. The project uses C++17 and qmake. Poppler, Qt and ALSA are dynamically linked; MidiFile is statically linked. If updating MidiFile, clean and rebuild its library and then do a clean rebuild of MusicalPi.

For an existing Git checkout, update the existing repository rather than cloning over it. Save any local changes first. For a clean checkout on master use `git pull --ff-only`. To push development changes I use GitHub SSH authentication (register an SSH public key and set origin to `git@github.com:Linwood-F/MusicalPi.git`). The piano itself can use the HTTPS URL for pulls. Neither machine has any unique source code.

## Qt Creator (optional)

Run `/usr/bin/qtcreator` from the desktop. In Edit / Preferences / Kits:

- Under Qt Versions, add `/usr/bin/qmake6` if not already detected.
- Under Kits, select the Desktop kit, the system GCC and G++ compilers and GDB if available. Be sure to select the Qt version just added (it may default to None).
- Open `~/MusicalPi/MusicalPi.pro` and configure it with this kit. The default shadow build directories under `~/MusicalPi/build/` are fine. Build and run. The Debug configuration is adequate for development.

Both the command line and Qt Creator build to `~/MusicalPi_Kit`. A rebuild in one may overwrite the executable from the other.

## In your Calibre library

- Put in PDFs of the music, cropped tightly around the music for the largest image on screen.
- Tag the music with the tag `Music` (or change the setting if desired).
- Put the associated MIDI files in the library if using MIDI playback.

## Try it

From a terminal on the graphical desktop:

```bash
cd ~/MusicalPi_Kit
./MusicalPi
```

The debug information will appear in the terminal. Go into settings to correct the library path, MIDI port, etc. Defaults are in `oursettings.cpp`. Try both scanned PDFs and PDFs from a notation program such as MuseScore.

If using MIDI, plug in the MIDI interface and use `aconnect -l` to see the ALSA client number. Select the appropriate client in MusicalPi's settings. The setting is called `midiPort`, but it actually holds the ALSA client number (20 for my USB interface), not the port within that client. MusicalPi uses port 0, so the endpoint in my case is `20:0`. It sends notes on MIDI channel 1 (0 internally) for the PianoDisc.

If ALSA reports permission denied on `/dev/snd/seq`, check `id` and `aconnect -l` as your normal user. On a dedicated piano or development system I added my user to the audio group:

```bash
sudo usermod -aG audio "$USER"
```

Log out and back in (on the development VM I had to reboot to get RDP to pick up the change). Do not run MusicalPi or the MIDI applications using sudo, audio applications do not handle a change of privilege well, stick to your main account except where explicitly needed.

## Setup desktop and start automatically

Run as the desktop user. For a new installation:

```bash
mkdir -p ~/.local/share/applications ~/.config/autostart
cat > ~/.local/share/applications/startMusicalPi.desktop <<EOF_DESKTOP
[Desktop Entry]
Type=Application
Path=$HOME/MusicalPi_Kit
Exec=$HOME/MusicalPi_Kit/MusicalPi
Name=MusicalPi
Comment=Sheet Music Reader
Icon=$HOME/MusicalPi_Kit/MusicalPi.gif
Categories=Utility;
EOF_DESKTOP
chmod +x ~/.local/share/applications/startMusicalPi.desktop
cp ~/.local/share/applications/startMusicalPi.desktop ~/.config/autostart/MusicalPi.desktop
```

On an existing system, check the existing desktop and autostart entries instead. Add MusicalPi to favorites if desired. Reboot and try it. Check the touchscreen, page-turn pedal and on-screen keyboard as well as PDF and MIDI playback.

## Remote desktop (GNOME / Wayland)

I use GNOME's Desktop Sharing (Settings / System / Remote Desktop), not Remote Login or xrdp on the NUC. This shares the actual piano desktop. Enable automatic login and configure the RDP credentials. See the [September 2026 notes](Setup-for-MusicalPi-on-Ubuntu-22.04-and-Qt6#update-9292026---music-assistant--squeezelite) for the keyring issue with automatic login. A blank keyring password is less secure; use only on a suitably protected system. Do not expose RDP to the Internet.

With the screen blanked, RDP originally failed with `Session creation inhibited`, despite screen locking being disabled. The following command, run as the desktop user from SSH, temporarily restored access:

```bash
gdbus call --session --dest org.gnome.ScreenSaver \
    --object-path /org/gnome/ScreenSaver \
    --method org.gnome.ScreenSaver.SetActive false
```

The persistent fix was to install Extension Manager:

```bash
sudo apt install gnome-shell-extension-manager
```

In Extension Manager / Browse, install and enable [Allow Locked Remote Desktop](https://extensions.gnome.org/extension/4338/allow-locked-remote-desktop/). Leave the other Ubuntu extensions and the display blanking settings alone. I verified that RDP works after reboot and after the screen blanks naturally. This extension deliberately removes GNOME's restriction on remote access to a shielded session; it is appropriate for my unlocked piano desktop, but consider the security implications on other machines.

Close the RDP client window to disconnect, rather than logging out of Ubuntu. If RDP hangs, use `loginctl list-sessions` and `journalctl --user -u gnome-remote-desktop -b` over SSH to check that the desktop session and server still exist.

## On-screen keyboard

Enable Screen Keyboard in Settings / Accessibility / Typing. I installed [GJS OSK](https://extensions.gnome.org/extension/5949/gjs-osk/) from Extension Manager for its more complete keyboard (Ctrl, arrows, etc.). Swipe up from the bottom of the touchscreen to display it. Touch the search field again if it loses focus. Leave MusicalPi's **Force dbus call to show OnBoard keyboard** setting off.

The keyboard opens automatically in GNOME Text Editor but not in MusicalPi or Qt Creator. Qt 6.4.2 lacks the Wayland text-input-v3 support GNOME uses; support was added in Qt 6.7. I tried normal (non-fullscreen) mode, XWayland (`QT_QPA_PLATFORM=xcb`) and the Qt Virtual Keyboard plugin, without success. The latter experiment also interfered with library list interaction. I returned to native Wayland, where manual activation and text entry work. No changes to MusicalPi were needed. Revisit this with a future distribution upgrade rather than installing a private Qt.

## Using MIDI over the network (development system)

This lets me test MusicalPi on the VM without changing the program on the NUC. Install `qmidinet` and `alsa-utils` on both systems. Stop MusicalPi on the NUC, then run the following as the normal user on both systems, leaving it running:

```bash
qmidinet --no-gui
```

Use one ALSA port, no JACK, and the default multicast address/port (225.0.0.37:21928) on both systems. On the NUC, in another terminal, connect QMidiNet to the USB MIDI interface:

```bash
aconnect -l
aconnect 128:0 20:0  # example only; use the actual client numbers
```

On the VM use `aconnect -l` and set the MIDI client in MusicalPi to its QMidiNet client (128 in my case). Test playback, including starting at a selected measure. No connection back from the piano is needed. If the VM reboots, just restart QMidiNet and check its client number. If the NUC's QMidiNet stops, its ALSA connection must be recreated. When done, stop QMidiNet and restart MusicalPi on the NUC normally.

## Notes on upgrading from the 2023 build

Both existing systems were modernized in place. Back up first (VM checkpoint or whole-disk backup), save the old `MusicalPi_Kit`, and stop the old program before replacing it. Install the Ubuntu packages above. Rename the old `~/midifile` to `~/midifile-legacy`, clone and build the upstream library, update MusicalPi to master, build and test. Keep the old Qt and Poppler trees until the new executable works.

The old Poppler was installed directly in `/usr`. **Do not delete the entire old installation manifest**: some files now belong to Ubuntu packages. On both systems 30 of the 82 entries were package-owned and 52 were unowned. The following procedure is for that specific manual installation; review the inventory on each machine before moving anything.

```bash
cp ~/poppler/build/install_manifest.txt ~/poppler-2023-install-manifest.txt
while IFS= read -r f || [ -n "$f" ]; do
    if [ ! -e "$f" ] && [ ! -L "$f" ]; then
        echo "MISSING: $f"
    elif dpkg-query -S "$f" >/dev/null 2>&1; then
        echo "PACKAGED: $f"
    elif [[ "$f" == /usr/lib/* || "$f" == /usr/bin/* || "$f" == /usr/sbin/* ]] &&
         dpkg-query -S "${f#/usr}" >/dev/null 2>&1; then
        echo "PACKAGED: $f"
    else
        echo "UNOWNED: $f"
    fi
done < ~/poppler-2023-install-manifest.txt | tee ~/poppler-cleanup-inventory.txt

dpkg-query -W -f='${Package} ${db:Status-Status}\n' '*poppler*' |
    awk '$2 == "installed" {print $1}' | xargs -r sudo dpkg -V
```

The package verification gave no output on either machine. Check library symlinks separately (`ls -l /usr/lib/x86_64-linux-gnu/libpoppler*.so*`). Only after reviewing the unowned files, quarantine them (recheck package ownership as well):

```bash
quarantine=$(mktemp -d "$HOME/poppler-quarantine.XXXXXX")
while IFS= read -r f; do
    if dpkg-query -S "$f" >/dev/null 2>&1; then continue; fi
    if [[ "$f" == /usr/lib/* || "$f" == /usr/bin/* || "$f" == /usr/sbin/* ]] &&
       dpkg-query -S "${f#/usr}" >/dev/null 2>&1; then continue; fi
    if [ -e "$f" ] || [ -L "$f" ]; then
        sudo mkdir -p "$quarantine$(dirname "$f")"
        sudo mv -- "$f" "$quarantine$f"
    fi
done < <(sed -n 's/^UNOWNED: //p' ~/poppler-cleanup-inventory.txt)
sudo ldconfig
ls -l /usr/lib/x86_64-linux-gnu/libpoppler*.so*
ldconfig -p | grep poppler
sudo find "$quarantine" \( -type f -o -type l \) | wc -l
```

Rename `~/Qt` and `~/poppler` to `Qt-legacy` and `poppler-legacy`. Check PATH and any Qt/QML/LD_LIBRARY_PATH/CMAKE_PREFIX_PATH overrides. `qmake6 -v` should report Qt in the distribution library directory and `command -v qmake6 qtcreator` should report `/usr/bin` paths. Close MusicalPi, clean and rebuild both MidiFile and MusicalPi, then test again. Check the resulting executable:

```bash
ldd ~/MusicalPi_Kit/MusicalPi | grep -E 'poppler|tiff|Qt6|not found'
readelf -d ~/MusicalPi_Kit/MusicalPi | grep -E 'RPATH|RUNPATH'
```

The libraries should be the distro versions (Poppler .134 and TIFF 6 on 24.04), nothing should be missing, and the second command should give no output.

Old personal Qt launchers can hide the new Qt Creator launcher. If these files still point to the removed `~/Qt` installation, delete them:

```bash
rm -- ~/.local/share/applications/org.qt-project.qtcreator.desktop \
      ~/.local/share/applications/Qt-MaintenanceTool.desktop
```

Configure Qt Creator as above. Use `git clean -ndX` to preview old ignored build files in the MusicalPi source tree; delete only obsolete files, preserving any new `build/` and `.pro.user` settings. After both command-line and Qt Creator builds and native playback tests pass, delete the legacy directories and quarantine. Keep the manifest and inventory. The old TIFF 5 packages (`libtiff5`, `libtiff5-dev`, `libtiffxx5`) can be purged if no other software needs them; preview with `apt-get -s purge` first. The old TIFF .deb files on my desktop were no longer needed either.

I also removed Kodi (including its Flatpak version), gmrender-resurrect, QMidiRoute and my old buildPlaylists script, none of which I use now. Keep QMidiNet if testing remotely, and Squeezelite if using Music Assistant. Review `apt-get -s autoremove` before removing unused dependencies.

## Other info

For playing the PianoDisc audio library (as opposed to MIDI), I no longer use Kodi or the old playlist scripts. I use Music Assistant and Squeezelite; see the [September 2026 update in the previous instructions](Setup-for-MusicalPi-on-Ubuntu-22.04-and-Qt6#update-9292026---music-assistant--squeezelite). That setup is independent of MusicalPi.

## Appendix: Appliance configuration — manual updates only

The piano is left on and logged in all the time. I want the monitor to go into standby, not have automatic update notifications light up the room. Ubuntu has several independent update mechanisms. These are optional changes for a dedicated appliance, not prerequisites for MusicalPi. They put the responsibility for regular security updates on the owner.

Run as the desktop user (sudo where shown). Disable APT periodic checks and upgrades:

```bash
sudo tee /etc/apt/apt.conf.d/99-local-manual-updates >/dev/null <<'EOF'
APT::Periodic::Enable "0";
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::Unattended-Upgrade "0";
EOF
sudo systemctl disable --now apt-daily.timer apt-daily-upgrade.timer
```

Disable the graphical Update Notifier's autostart without uninstalling Software Updater:

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/update-notifier.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Update Notifier
Hidden=true
EOF
pkill -x update-notifier
```

Hold automatic Snap updates, disable firmware notifications and scheduled firmware refreshes, and suppress new Ubuntu release prompts:

```bash
sudo snap refresh --hold=forever
sudo snap stop --disable firmware-updater.firmware-notifier
sudo systemctl disable --now fwupd-refresh.timer
sudo systemctl disable --now update-notifier-motd.timer
sudo sed -i 's/^Prompt=.*/Prompt=never/' /etc/update-manager/release-upgrades
```

These commands assume the corresponding packages/services are installed. Verify:

```bash
apt-config dump | grep 'APT::Periodic'
systemctl list-timers --all | grep -Ei 'apt|snap|fwupd|update'
systemctl --user list-timers --all
snap refresh --time
snap services
```

APT periodic activity should be disabled, the firmware notifier inactive/disabled, and Snap refresh held forever. I left the supplementary package-data download timer, crash reporting and other desktop services alone. This configuration was applied and verified on the NUC; longer-term absence of all pop-ups has not yet been established.

Update manually at convenient intervals:

```bash
sudo apt update
sudo apt dist-upgrade
sudo snap refresh
sudo fwupdmgr refresh
fwupdmgr get-updates
```

Review package removals before accepting a dist-upgrade. If firmware updates are offered and appropriate, use `sudo fwupdmgr update`. Reboot as needed. Leave phased APT updates alone until they become eligible. For a future Ubuntu LTS release upgrade, change `Prompt=never` back to `Prompt=lts` in `/etc/update-manager/release-upgrades` first. I am staying on 24.04 for now.
