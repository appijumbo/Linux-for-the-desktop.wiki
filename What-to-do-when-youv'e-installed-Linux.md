
* restart - unclick the welcome menu

* open up update manager; choose 'Always update'

* Choose Mirrors

* refresh updates; update 'mint-upgrade-info', and ok any any extras that might replace config files

* restart the machine

* open up synaptic package manger; preferences -> 'consider recommended package as dependences' -> ok

* find drivers in search; select driver manager. Select intelmicrocode or other drivers as required

* Check firewall is on

* Setup desktop theming using possibly previous screen system saves as a guide

* Setup bookmarks, tabs and install extensions into Firefox 

* Tweak Firefox

    1. Get rid of the down arrows next to the folder icons in the bookmarks toolbar 
      
      * Navigate to your home directory and enable hidden files.

      * Then go to /home/user/.mozilla/firefox/mwad0hks.default/chrome/ (mwad0hks.default, or similar, will be your profile folder) 

      * Next create a text file in the chrome directory and paste this once: 
        ``` @namespace url("http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul");```


        ``` #personal-bookmarks .bookmark-item[container] > .toolbarbutton-menu-dropmarker { display:none !important; } ``` 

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


* Install Chrome

* Setup bookmarks, tabs and install extensions into Chrome 

* Set up Thunderbird (or other email client). If Thunderbird install lightening plugin and setup google calendar details. Add email accounts. Theme Thunderbird.
(copy arccos thundibird folder from previous is easier). Change from USA to UK spelling or whatever language required. -options-spellcheck-thundribir add-on install

* Install software as require eg kdenlive, docky

* Add ppas for software including LibreOffice, Kdenlive etc

* To LibreOffice add
     * MS fonts
     * local disctionary
     * Set spellchecker to correct language varient
     * themes like Breeze to libreOffice

* Install GIMP 2.8 gimp-plugin-registry from linux mint, set spell check to UK

* Add bluetooth devices, headphones, mouse and keyboard

* Turn sound effects on and adjust

* Fix login background in Mint 18.2

* Disable hibernation in shutdown menu

* If using SSD; Adjust TRIM from weekly to daily

* If SSD Adjust SWAP

* Ensure Firewall is on and CUPS on port 631 is enabled. Also id KDE is installed ensure ports 1714 to 1764 enabled.

* Add printers

* Setup back up option; Back in time or Grysnc

* Install older systems folders

----

[OMGUbuntu: 10 things to do after installing ubuntu](http://www.omgubuntu.co.uk/2016/04/10-things-to-do-after-installing-ubuntu-16-04-lts)
