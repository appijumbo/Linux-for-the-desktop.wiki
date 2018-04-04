
* restart - unclick the welcome menu

* open up update manager; choose 'Always update'

* Choose Mirrors

* refresh updates; update 'mint-upgrade-info', and ok any any extras that might replace config files

* restart the machine

* open up synaptic package manger; preferences -> 'consider recommended package as dependences' -> ok

* find drivers in search; select driver manager. Select intelmicrocode or other drivers as required

----

## Install [Gufw (Graphical Uncomplicated Firewall)](http://gufw.org/)

<a href=https://help.ubuntu.com/community/Gufw>
<img src="https://help.ubuntu.com/community/Gufw?action=AttachFile&do=get&target=disabled.png" width="400" alt="Graphical uncomplicated firewall documentation">
</a>

To install from terminal

`sudo apt install gufw`

* Ensure Firewall is on

<a href=https://help.ubuntu.com/community/Gufw>
<img src="https://help.ubuntu.com/community/Gufw?action=AttachFile&do=get&target=enabled.png" width="400" alt="Graphical uncomplicated firewall documentation">
</a>

### Apply Rules to the Gufw

This is how we configure the Gufw, this is important because its often the reason why some programs or a printer for example, may appear not to work properly.

Click the 'rules' button and the Gufw should look like

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/gufw%20no%20rules2.png)

* For printers (CUPS) - ensure port 631 is enabled

* KDE Connect - ensure ports 1714 to 1764 enabled

A basic Gufw rule setup might look like

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/gufw%20rules.png)

----

## Uncomplicated Firewall (Ufw) - the terminal only version

**For advanced users only!**

[Ubuntu firewall setup](https://wiki.ubuntu.com/UncomplicatedFirewall?action=show&redirect=UbuntuFirewall)

[Ubuntu Community Ufw advice](https://help.ubuntu.com/community/UFW)

For [CUPS]() port 631 and for [KDE connect ports 1717 to 1764](https://community.kde.org/KDEConnect) 


Install the 'uncomplicated firewall' (ufw) on your system by opening a terminal windows and enter:

`Sudo apt-get install ufw gufw`

enabe the ufw and open ports as you desire

```
sudo ufw enable

sudo ufw allow 631/tcp
sudo ufw allow 1714:1764/udp
sudo ufw allow 1714:1764/tcp
sudo ufw reload

```
To disable the ufw

`sudo ufw disable`

and to see its current status

`sudo ufw status`

This will produce a table looking something like

```
Status: active

To                         Action      From
--                         ------      ----
631                        ALLOW       Anywhere                  
1764                       ALLOW       1714                      
631 (v6)                   ALLOW       Anywhere (v6)             
1764 (v6)                  ALLOW       1714 (v6)    

```

----

* Setup desktop theming using possibly previous screen system saves as a guide

----
## Firefox

* Setup bookmarks, tabs and for Firefox

* Install extensions into Firefox including 

  * ad-blockers

  * privacy tools

  * dictionaries/ language packs

## Ensure Firefox spellchecker set to your language (default is English US) 

 * Add dictionaries/ language packs

## Tweak Firefox

### Turn off push notifications

In Firefox search bar enter `about:preferences#privacy`

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/setting%20notifications%20---%20about:preferences%23privacy.png)

Click on permissions and notifications

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/setting%20notifications%20---%20about:preferences%23privacy%20---%20permissions%20--%20notifications.png)

Click on settings

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/setting%20notifications%20---%20about:preferences%23privacy%20---%20permissions%20--%20notifications%20---%20settings.png)

Tick the block requests box

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/setting%20notifications%20---%20about:preferences%23privacy%20---%20permissions%20--%20notifications%20---%20settings%20--%20block%20new%20requests.png)


   1. Get rid of the down arrows next to the folder icons in the bookmarks toolbar 
      
      * Navigate to your home directory and enable hidden files.

      * Then go to `/home/user/.mozilla/firefox/mwad0hks.default/chrome/`

        (mwad0hks.default, or similar, will be your profile folder) 

      * Next create a text file in the chrome directory and paste this once:

        `@namespace url("http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul");`

         `#personal-bookmarks .bookmark-item[container] > .toolbarbutton-menu-dropmarker { display:none !important; }`

      * Save the file as userChrome.css and restart Firefox 

    
   2. When you press the Backspace button, the web page should go to the previous page 

      * about:config || browser.backspace_action = 0 (zero) 

   3. When you click in the URL bar, the entire contents is selected 
      * about:config || browser.urlbar.clickSelectsAll = true﻿

   4. Set the [scrolling to be smoother](https://www.youtube.com/watch?v=kzKK2gLXUc4)

      about:config

      mousewheel.min_line_scroll_amount - 100

      general.smoothScroll.mouseWheel.durationMaxMS - 600

      general.smoothScroll.mouseWheel.durationMinMS - 400

* Install Chromium

  > [Chromium](https://www.chromium.org/) is an open-source browser project that aims to build a safer, faster, and more stable way for all users to experience the web. 

For the most part, Chromium is very similar to Chrome and because the licensing of Chromium is more open source, Linux distributions can make it available to install from their sites easily and directly via the software manger or terminal.

* Install Chrome

* Setup bookmarks, tabs and install extensions into Chrome

* Setup bookmarks, tabs and for Chrome

* Install extensions into Chrome including 

  * ad-blockers

  * privacy tools

  * dictionaries/ language packs

* Set up Thunderbird (or other email client). If Thunderbird install lightening plugin and setup google calendar details. Add email accounts. Theme Thunderbird.
(copy arccos thundibird folder from previous is easier). Change from USA to UK spelling or whatever language required. -options-spellcheck-thundribir add-on install

* Install software as require eg kdenlive, docky

* Add ppas for software including LibreOffice, Kdenlive etc

---

## LibreOffice 

### Install MS fonts

```
sudo apt-get install ttf-mscorefonts-installer`
sudo add-apt-repository ppa:libreoffice/ppa
sudo apt-get update
```


You will asked if you agree to the EULA. 

Click right arrow key '>' to highlight the '<ok> ' and 'enter'


![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/MS%20fonts%20EULA%20-%20right%20shift%20and%20enter%20to%20OK.png)


Now left arrow key '<' to highlight '<yes>' 'enter' then to agree

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/MS%20Eula%20-%20left%20shift%20and%20enter%20to%20agree.png)

The MS fonts should now be installed


### Add Google Fonts

1. Go to [Google Font site](https://fonts.google.com/). 
2. Choose your desired font
3. Click the Add to Collection button next to your favourite font
4. Now download the collection of fonts you made
5. Unzip the font file
6. Go to your fonts directory and create a folder for the downloaded font:
7. Creat a folder for your font eg. googlefonts

```
cd /usr/share/fonts/truetype/
sudo mkdir googlefonts
```
Move the content of the zip file to the newly created folder:

```
sudo mv ~/Escritorio/Font_file.ttf ./
```


### Set correct language to LibreOffice

Add local dictionary eg English-GB 

Note: If you just need just the [English GB dictionary click here](https://extensions.libreoffice.org/extensions/english-dictionaries/2018-03.01/@@download/file/dict-en-20180301.oxt) then skip to setup on LibreOffice

Set spell checker to correct language variant

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/extensions.png)

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/extensions%20website%202.png)

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/extensions%20website%203.png)

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/extensions%20website%204.png)

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/extensions%20website%205.png)

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/extensions%20website%206.png)

Now you can install the English GB dictionary for example

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/lo%20-%20tools-%20extension%20manager%20-%20click%20add.png)

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/lo%20-%20tools-%20extension%20manager%20-%20click%20add%20-%20select%20for%20example%20dict-en-20180301_oxt%20from%20Dowloads%20-%20click%20add%20-%20and%20restart%20.png)

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/set%20langauge%20to%20correct%20dictionary%202%20-%20LO%20tools%20-%20options-%20langauges.png)

### Add themes to LibreOffice

Install themes like Breeze to LibreOffice

----

* Install GIMP 2.8 gimp-plugin-registry from linux mint, set spell check to UK

* Add bluetooth devices, headphones, mouse and keyboard

* Turn sound effects on and adjust

* Fix login background in Mint 18.2

* Disable hibernation in shutdown menu

* If using SSD; Adjust TRIM from weekly to daily

* If SSD Adjust SWAP

* Add printers

* Setup back up option; Back in time or Grysnc

* Install older systems folders

----

# Install Development Tools via Terminal


* [curl](https://curl.haxx.se/)

* [nodejs](https://nodejs.org/en/download/package-manager/)

* [npm](https://www.npmjs.com/get-npm?utm_source=house&utm_medium=homepage&utm_campaign=free%20orgs&utm_term=Install%20npm)

```
sudo apt install curl
curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt install npm
sudo npm install npm@latest -g

```
check the node is now up to date with current [node](https://nodejs.org/en/) version.

```
node -v
npm -v

```

----

# Rename USB dives

When you install a USB hard disk it will be given a name that isn't human friendly.

To see your disks go to terminal and do a 'list block device' ie 'lsblk' but since we also want the mount points, we need the -f option too hence 

```
$ lsblk -f
```

This will produce an output of which part could look something like

```
NAME   FSTYPE  LABEL        UUID                                 MOUNTPOINT
|
|
sdc                                                              
├─sdc1 vfat    LINUXY       6A8A-C350                            
├─sdc2 swap    swap         cb645006-5f39-4ab0-b6e7-3b2446ec28c9 
└─sdc3 ext4                 a381e74b-0243-41fe-85fd-35b75efdf8d8 /media/tom/a381e74b-0243-51fe-62
sde                                                              
├─sde1 vfat                 181E-38F7                            
├─sde2 ext4                 fd9b7d11-06f8-460b-b88a-ff1e0965cc3e 
└─sde3 swap                 77efd0eb-210-4967-bec3-3bc5904c41e0 
```

### Long unhelpful mountpoint's

We see for /media/tom our external USB hard disk partition could do with being given a more useful name than '381e74b-0243-51fe-62' 

## To rename via GUI (mostly) method

Install 'KDE Partition Manager' or 'GParted' from your package manger

For Gparted in terminal
```
sudo apt update
sudo apt install gparted
sudo apt update && upgrade

```

[Instructions for Gparted here](https://gparted.org/display-doc.php%3Fname%3Dhelp-manual#gparted-name-partition)

Choose correct hard disk

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/gparted%20choose%20correct%20hard%20disk%202.png)


Choose correct partition

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/gparted%20choose%20correct%20partition%203.png)


Unmount

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/gparted%20unmount%204.png)

Re-label the partition

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/gparted%20re-label%20filesystem.png)

Apply changes

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/gparted%20Apply%20the%20change%205.png)


## To rename via terminal

The following comes from a more detailed note at the [Ubuntu community called 'Rename USB Devices'](https://help.ubuntu.com/community/RenameUSBDrive) 

Note that for here

<device>  =  your device eg. `/dev/sdc3`

<label>  =  the desired label eg. `my_external`


list your mounted devices to find disk your looking for

`mount`

Part of the output might typically look a bit like

```
/dev/sdc3 on /media/tom/a381e74b-0243-41fe-85fd-35b75efdf8d8 type ext4 (rw,nosuid,nodev,relatime,stripe=8191,data=ordered,uhelper=udisks2)

```
to unmount the device

`sudo umount <device>`

for example

`sudo umount /dev/sdc3`

To handle the different types of file systems , FAT16, FAT32, NTFS, ext2, ext3,ext4, JFS, XFS etc

Install the following 

`sudo apt install mtools && ntfsprogs && e2fsprogs && jfsutils && reiserfsprogs && xfsprogs`

But for just ext2/3/4 you just need 

`sudo apt install e2fsprogs`

To check the current label

`sudo e2label <device>`

for example

`sudo e2label /dev/sdc3`

and to change the label

`sudo e2label <device> <label>`

for example 

`sudo e2label /dev/sdc3 my_external`


----

# Kbuntu & KDE Plasma Desktop Installation Tips


## Add a Dock


![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/latte%20dock.png)


Many people like the MacOS style with the 'dock' at the bottom of the screen. This is easily added in all Linux desktops with a wide choice of apps including.

* [Cairo-Dock]()

* [Plank](https://www.omgubuntu.co.uk/2016/09/plank-dock-themes-pack)

* [Docky](http://www.go-docky.com/)

* [KSmoothDock](https://store.kde.org/p/1081169)

* [Latte dock](https://store.kde.org/p/1169519/)

Which can be installed using the terminal or graphically for example with 'discover'. 


Note: AS for all KDE, click on an empty part of the desktop and just type 'discover' to find and then use up and down arrows and 'enter' keys to select and it.


![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/discover%20docks.png)

### Latte Dock installation

To get latte dock go to the [KDE store](https://store.kde.org/p/1169519/). It is free though you can give a donation to the developers of course. Try the latest version, but for Kubuntu 17.10.1 version 0.6.2 worked well in testing

<a href="https://store.kde.org/p/1169519/"><img src="https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/Latte%20Dock%20download.png" width="800" alt="download latte dock"></a>


The [Latte dock installation guide](https://github.com/psifidotos/Latte-Dock/blob/master/INSTALLATION.md) says



#### Kubuntu only

From the terminal (click on desktop and type terminal)

```
sudo add-apt-repository ppa:kubuntu-ppa/backports
sudo apt update
sudo apt dist-upgrade
```

#### Kubuntu and KDE Neon

```
sudo apt install cmake extra-cmake-modules qtdeclarative5-dev libqt5x11extras5-dev libkf5iconthemes-dev libkf5plasma-dev libkf5windowsystem-dev libkf5declarative-dev libkf5xmlgui-dev libkf5activities-dev build-essential libxcb-util-dev libkf5wayland-dev git gettext libkf5archive-dev libkf5notifications-dev libxcb-util0-dev libsm-dev libkf5crash-dev libkf5newstuff-dev
```

#### Building and Installing

Now you can run the installation script

```
sh install.sh
```

## Global Shortcut keys

Type global or shortcut on desktop to find the global shortcut. 

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/global%20shortcut%201.png)

Select with up down keys and press enter. To create shortcuts for an app simply press the ' + ' key, then search for the app you want. Once select click on the central column under 'Global' and press the keys you want to become the shortcut keys.

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/gloabl%20shortcut%20key%20setup.png)


## Konsole + Yakuake

For both Konsole and Yakuake, open the app then on the app right hand click and select 'Edit current profile'

Konsole

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/konsole%20edit%20theme%201b.png)


Yakuake

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/yakuake%20edit%20profile%201b.png)

Now for both Konsole and Yakuake you should get a men u with tabs. Select the 'Appearance' tab then change the text size and select the theme of colours that you prefer

Konsole

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/konsole%20edit%20theme%202b.png)

Yakuake

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/yakuake%20edit%20profile%202b.png)

In Yakuake you may also wish to adjust the position and size of the terminal. To do this click on the configure icon at the bottom right of the Yakuake terminal

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/yakuake%20configure%201.png)

You should now be able to adjust the width height and position as you wish.

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/yakuake%20adjust%20width%20height%20and%20position.png)


## Thunderbird

Thunderbird may well be available from the Kubuntu repository. However in case its not available you may need to install directly from the Thunderbird project.

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/thunderbird%20download.png)


![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/thunderbird%20save.png)


![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/thunderbird%20extract%20with%20Ark%201.png)


![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/Ark%20extract%201.png)


![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/Ark%20extract%202.png)

Open up a terminal using Konsole or Yakuake and allow the share directory in root to be accessed by temporarily resetting its permissions with chmod 777

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/chmod%20777%20usr%20share.png)


Now drag the extracted thunderbird folder to share

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/copy%20thunderbird%20to%20usr%20share.png)

Then reassert permissions with 

$ chmod 755 /usr/share

You could also do all of this in terminal by typing

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/thunderbird%20terminal%20install.png)

#### Transferring a previous Thunderbird installation

The easiest way to do this is to go to the main home folder where Desktop, Download and other main folders are kept.

In Dolphin click on 'home'

Now click on the 'control' at the top of Dolphin and click on 'hidden files'

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/turn%20hiddenfiles%20on%201.png)

Now double click on the .thunderbird (note its 'dot' thunderbird) hidden folder which is slightly transparent looking.

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/double%20click%20on%20hidden%20thunderbird%20folder.png)

Note the random looking label for one of the folders. Put this random folder in the waste bin.

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/random%20labeled.png)

Find the same folder (though it will have a different random looking label) in your original operating system and copy the folder.

Now paste the folder into the new .thunderbird folder where the other random labeled folder used to be.

open up the ' profiles.ini ' file using Kate or other text editor (Kate is standard in KDE Plasma Linux).

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/change%20the%20default%20name%20in%20profile.png)

A thunderbird logo can be [found at wikimedia](https://commons.wikimedia.org/wiki/File:Thunderbird_Faenza.svg)

<a href="https://commons.wikimedia.org/wiki/File:Thunderbird_Faenza.svg"><img src="https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/thunderbird%20logo.png" width="800" alt="download latte dock"></a>

Download the 240x240 pixels png (right click -> save as)

```
sudo chmod 777 /usr/share/pixmaps
cd Downloads
mv Thunderbird_Faenza.svg.png /usr/share/pixmaps/thunderbird.png
sudo chmod 755 /usr/share/pixmaps

```

Now we need to create a desktop link to this image

If you open up /usr/share/applications in Dolphin you can find the desktop link files

```
sudo chmod 777 /usr/share/applications

```

Now click on an empty desktop and type 'kate' to open up kate text editor

In Kate text editor type

```
[Desktop Entry]
Name=Thunderbird
Type=Application
Categories=Office
Exec=/usr/share/thunderbird/thunderbird %F
Icon=thunderbird
MimeType=text/html;
Keywords= email

```
and save this file in /usr/share/applications

If you type 'thunderbird' on an empty desktop the thunderbird app with the thunderbird logo should pop up. Click enter to start it and if you have copied the 'random' folde inside the .thunderbird folder as previously instructed above, all the passwords and email settings of your old Thunderbird setup should be setup.


## Firefox

To [backup and restore firefox files](https://support.mozilla.org/en-US/kb/back-and-restore-information-firefox-profiles) open up your Firefox browser and type in the url search area


```
about:support
```

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/firefox%20about%20support.png)

Note the random looking folder name for the profile information

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/firefox%20profile%20folder.png)

In Dolphin, click control and turn on hidden files, then navigate to home/.mozilla/firefox

Delete the original 'random' folder and replace with the old one from the previous Firefox installation.

### Export and Import bookmarks

This can be dome easily in Firefox 

1) Ctrl+shift+o  (to 'o'pen the bookmarks library up)

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/firefox%20backup%20bookmarks.jpg)

2) click Import & Backup and Backup to a suitable location 

3) On new Firefox installation ctrl+shift+o , Import & Backup then Restore


## Brackets

In your old Brackets OS, open up Brackets and go to 

File -> Extension Manager

click on 'Available' tab and then in search type ' Extension Bulk Installation '

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/Bracket%20extension%20installer.png)

Click on install

When its installed restart Brackets then

File -> Extensions Bulk Installer 

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/Brackets%20export.png)

Repeat the same in your new Brackets but Importing

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/Brackets%20import.png)


## Atom

Atom is a little fiddly to transfer a profile. Make sure you have setup a Github account first.

[Install and use the sync-settings package](https://github.com/atom-community/sync-settings/blob/master/README.md)

<a href="https://github.com/atom-community/sync-settings/blob/master/README.md"><img src="https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/sync-settings%20Atom.png" width="800" alt="download latte dock"></a>

Find and run available commands using <kbd>cmd-shift-p</kbd> (macOS) or <kbd>ctrl-shift-p</kbd> (Linux/Windows) in Atom.

## Tomboy Notes

![](https://git.gnome.org/browse/tomboy/plain/data/icons/hicolor_apps_256x256_tomboy.png)

Install Tomboy notes from say Discovery or terminal ie

```
sudo apt update
sudo apt install tomboy
sudo apt upgrade

```

Tomboy notes are contained in the home directory i.e.

```
/home/tomdom/.local/share

```

If transferring old Tomboy notes to new OS copy and past this tomboy folder

## Git-it

A useful reminder of [git tools](https://github.com/jlord/git-it-electron)


<a href="https://github.com/jlord/git-it-electron/releases"><img src="https://cloud.githubusercontent.com/assets/1305617/14594613/23873f64-04ed-11e6-9d3b-72f424dd0842.png" width="800" alt="download latte dock"></a>

You can get the [Linux version of Git-it here](https://github.com/jlord/git-it-electron/releases/download/4.2.3/Git-it-Linux-x64.zip)

In Downloads folder find Git Git-it-Linux-x64.zip then right hand click it and 'extract here'.


Download the [git-it-electron icon](https://github.com/jlord/git-it-electron/blob/master/assets/git-it.png)

right hand click 'save as' to the Downloads directory

```
sudo chmod 777 /usr/share/applications
sudo chmod 777 /usr/share/pixmaps
mv ~/Downloads/git-it.png /usr/share/pixmaps
mv ~/Downloads/Git-it-linux-x64 ~/.local/share

```
Then open of Kate or other text editor and create

```
[Desktop Entry]
Name=Git-it
Type=Application
Categories=Git;Github;Development
Exec=~/.local/share/Git-it-linux-x64/Git-it %F
Icon=git-it
MimeType=text/html;
Keywords=Git;Github

```

In Kate  file-> save as ' git-it.desktop '

In directory Root -> usr -> share -> applications

![](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/create%20git-it_desktop%20script.png)

Now put permissions back as they were

```
sudo chmod 755 /usr/share/pixmaps
sudo chmod 755 /usr/share/applications

```

## Create an [Appimage](https://appimage.org/) directory

I prefer to keep all my appimages downloads in one place, namely a hidden directory in 'home'. 

```
mkdir ~/.appimages
```

Then to check
```
cd ~
ls -a
```

After downloading an appimage eg 'fooBar.AppImage'

```
cd ~
mv Downloads/fooBar.AppImage .appimages
chmod a+x .appimages/fooBar.AppImage
```

Remember ```chmod a+x``` assigns execute privilege to user, group and others (anybody can execute this file)

[Note that](https://stackoverflow.com/a/18596840/4793716)

```chmod a+x``` will add the exec bits to the file but will not touch other bits. For example file might be still unreadable to others and group.

```chmod 755``` will always make the file with perms 755 no matter what initial permissions were.

This may or may not matter in a bash script.


---

![](http://jonls.dk/assets/redshift-icon-256.png)

## Install Redshift

> [Redshift adjusts the color temperature of your screen](http://jonls.dk/redshift/) according to your surroundings. This may help your eyes hurt less if you are working in front of the screen at night. This program is inspired by f.lux (please see this post for the reason why I started this project).

> [Redshift Plasmoid](http://simgunz.org/projects/redshift-plasmoid/) provide a graphical configuration interface to redshift and it allows the user to start/stop the redshift daemon. The program automatically retrieves the user coordinates from the KDE settings, permitting redshift to determine the current position of the sun, needed to perform the color regulation.


```
sudo apt install redshift

```
you may also need to [install a widget](http://www.lostsaloon.com/technology/kde-plasma-5-how-to-add-and-remove-a-widget-from-panel-in-kde/). 

![](http://www.lostsaloon.com/wp-content/uploads/kde-widget-list.png)

Go to widgets and search for redshift, drag and drop into the tool bar then right click on the 'light bulb' icon to configure

----
## Install [Signal](https://signal.org/)

<a href="https://signal.org/">
<img src="https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/Signal%20Home.png" alt="signal messenger open source app" width="800px">
</a>

First install Signal on your phone as you would any other app. It is available for Android and iOS. You will have to register your phone number.

Next install Signal on your desktop. For Debian based Linux desktops like Mint or Ubuntu

```
curl -s https://updates.signal.org/desktop/apt/keys.asc | sudo apt-key add -
echo "deb [arch=amd64] https://updates.signal.org/desktop/apt xenial main" | sudo tee -a /etc/apt/sources.list.d/signal-xenial.list
```

  * curl -s  : Download from this URL in silent mode ie. don't show progress meter or error messages. 

  * apt-key  : Then authenticate the package downloaded using apt-key which uses the OpenPGP format, to become a trusted package.

  * tee -a  :  Finally pass this 'trusted package' result to the terminal as well as also append it to  /etc/apt/sources.list.d/signal-xenial.list

Assuming authentication successful
```
sudo apt update && sudo apt install signal-desktop

``` 
Signal will now install.

Start-up Signal as you would any other app, first time it will look to link to your phone

![Signal desktop wants to link to signal on your phone](https://github.com/appijumbo/linux_mint_and_Ubuntu_MATE_installation_recipe/blob/master/Signal%20-%20link%20to%20phone.png)

On your phone 

1. Tap on signal app
2. tap on the 'three dots' for the menu
3. tap on settings
4. tap on 'Linked devices'
5. tap on ' + ' sign
6. Carefully align box to image of the desktop black and white code; you should be about 30cm / 1ft from the screen. After a few seconds it should say its linked.
7. tap on the 'tick' sign to confirm

----

[OMGUbuntu: 10 things to do after installing ubuntu](http://www.omgubuntu.co.uk/2016/04/10-things-to-do-after-installing-ubuntu-16-04-lts)
