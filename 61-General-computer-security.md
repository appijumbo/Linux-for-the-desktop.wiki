The advice on this section applies to any domestic or small business computer platform Windows, Mac Linux or any other. Though Linux has been designed to be a very secure operating system, simply using Linux is no guarantee of security if the basics aren't followed too.

# Executive Summary

* Everybody is impacted by cyber crime, far more than standard street crime.

* Expert advice on cyber security includes for example the [police](https://www.thamesvalley.police.uk/about-us/publications-and-documents/little-book-cyber-scams/), [national agencies](https://www.citizensadvice.org.uk/consumer/scams/scams/common-scams/computer-and-online-scams/how-scammers-can-take-over-your-computer/) and [other resources](https://www.getsafeonline.org/).

* Passwords should be a minimum of three random words with symbols interjected

* Password should be properly managed, not pinned as post-it-notes which is very dangerous.

* Passwords should be managed by using 
  * A physical book kept safely hidden somewhere
  * Use a software password manger

* Software password mangers come in 3 forms
  * Built in to browser (Firefox or Brave's password management are recommended)
  * Data stored in the cloud include LastPass, 1Password, BitWarden, Encryptr
  * Data stored locally include KeeWeb, KeyPassXC, KeyPass 2.36, Gnome Keyring and KWallet
  * No (or almost no) data stored (stateless) eg LessPass, Forgiva

  **recommend physical book for extremely important passwords (email, bank, Wifi), LastPass, 1Password, BitWarden or KeyPassXC for most typical passwords and possibly for low impact if hacked sites, LessPass**

* Always use two factor identification on important sites such as email, banks, social Media, Google accounts etc

* If your managing someone else's computer, consider what happens if they loose their mobile and can't use the authenticator.

* Consider purchasing a Yubi-key is Google authenticator becomes unworkable.

* Ensure your computers firewall is on

* Ensure your routers firewall is on

* Follow the [data backup 3-2-1 rule](https://youtu.be/rFO6NyLIP7M?t=11s): 
  * Have at least three copies of your data.
  * Store the copies on two different media.
  * Keep one backup copy off-site.

* If on Linux Mint, use [MintBackup](http://www.omgubuntu.co.uk/2017/09/linux-mint-bring-big-improvements-backup-tool) or [grsync](https://youtu.be/6nOojLe_CI0) to backup your home directory and (as from Mint 18.3) use Timeshift as a system restore.

* If using Ubuntu MATE use [DejaDup](https://wiki.gnome.org/action/show/Apps/DejaDup?action=show&redirect=DejaDup) which is designed for home and 'casual' users, [Cronopete](http://www.rastersoft.com/programas/cronopete.html) or [grsync.](https://youtu.be/6nOojLe_CI0)

* Also make a complete clone of your machine using [Clonezilla](http://clonezilla.org/) to guard against ransomware, theft or similar catastrophic loss.

* Schedule and test your backup and clone mechanism

* In Linux Mint set set system & Kernel updates to 'Always update everything' or if your or as a bare minimum 'Optimize stability and security'

* Familiarise yourself with email scamming techniques

* be careful what you click on in an email

* Use BCC instead of the TO box when replying to many people

* Ensure Thunderbird scam filter is on

* Make sure the spam filter is enabled and tell Thunderbird what is junk email so it can train the filter

* If Thunderbird warns you that your server dosen't use encryption then change your email provider to Google or similar

* Consider using signed and encrypted emails to guard against third parties reading your emails

* Always install from the software repository or trusted source such as a well known project like KDE or GNOME

* Be careful with PPA's. Again only add a PPA's if your confident its trustworthy.

* Ensure your WiFi is secure with firewall enabled and strong password. Use WPA2 and turn WPS off. Rename the router. 

* Consider if you want to install ClamAV to scan for viruses

* Add U-block origin, privacy badger and ad-block ultimate to your browsers.

* Use DuckDuckGo for search privacy as well as familiarising yourself with browser security capabilities eg Opera

* When reasonably comfortable with Linux try using Stacer or Ubuntu cleaner sytem cleaning tools.

* Ensure your machine is as physically secure as possible as well as its media.

* Familiarise yourself with social engineered cyber scams employed via email, telephone call and physically turning up at your residence. 

* Have a 'doomsday' plan for the worst case when everything is stolen 

* Know where and how you can report cyber crime in you nation.

-----

# Advice from the experts

## Question: How much are we effected by cyber crime? Answer: a lot

The UK's [Cyber Aware](https://www.cyberaware.gov.uk/) campaign reports that

<a href="https://www.cyberaware.gov.uk/blog/britons-urged-take-cyber-security-seriously-home-security"><img src="https://www.cyberaware.gov.uk/sites/cyberstreetwise/files/styles/header_image/public/isitsecure2.jpg?itok=Pf7dxR74" width="500" alt="Britons urged take cyber security seriously home security"></a>

> While 82% of British households have double locks or deadlocks, only 32% follow the latest government advice to use three random words to create a strong password and on average only 52% regularly download the latest software or app updates.

> Latest figures from Office of National Statistics show that cyber crime was one of the most common offences committed in 2016, with an estimated 2 million cyber crime incidents compared to [just under 0.7 million] domestic burglary offences.

> According to the National Cyber Security Centre, a part of GCHQ, the best ways to protect yourself from cyber crime are to:

Their basic advice is 

> * **Always download the latest software and app updates**, they contain vital security upgrades which help protect your devices from viruses and hackers. The most common reason respondents across the UK gave for not downloading software updates was that it takes too long. In reality, it only takes a few minutes compared to the time it can take to recover from a cyber hack. 

> * **Use three random words to create a strong password**. Weak passwords can allow hackers to use victims’ email to gain access to many of their personal accounts, leaving them vulnerable to identity theft and fraud.  


## Police and Citizens Advice on Cyber Crime

There is an abundance of advice regarding cyber security. We shall briefly focus on two key agencies, the Police and Citizens Advice.

### UK Police cyber advice

[The Little book of Cyber Scams is produced by the UK Police](https://www.thamesvalley.police.uk/about-us/publications-and-documents/little-book-cyber-scams/)

<a href="https://www.thamesvalley.police.uk/about-us/publications-and-documents/little-book-cyber-scams/"><img src="https://i1.wp.com/qureshi.me/wp-content/uploads/2017/07/thelittlebookofcybercrime.png?fit=1030%2C485&ssl=1" width="600" alt="the little book of cyber crime"></a>

> “..This booklet has been developed to inform businesses and residents ... about current risks and assist them in taking the necessary steps to protect themselves against cyber criminals.”

The booklet discusses

* Current cyber fraud trends

* Business risks

* Cyber dependent crimes including:

     * hacking
     * DDoS 
     * malware
     * social engineering
     * Data leakage

* Wi-Fi hotspot attacks


### UK Citizens Advice

The UK Citizens advice bureau has a site on [How scammers can take over your computer](https://www.citizensadvice.org.uk/consumer/scams/scams/common-scams/computer-and-online-scams/how-scammers-can-take-over-your-computer/) discussing the basic mechanisms.

* Scams to con you out of your money via post, phone call, text message, email, or even physically coming to your home.

* Viruses to to steal money, identity, then scam you.  

* Wi-Fi access to steal from and con you.
      
* Fake emails and websites to trick you

### [Get Safe Online](https://www.getsafeonline.org/)

Finally for a quality single resource on all sorts of areas of computer safety and security this is an excellent resource.

<a href="https://www.getsafeonline.org/"><img src="https://www.westyorkshire.police.uk/sites/default/files/images/crime-prevention/gso_logoweb_address_rgb_300dpi.jpg" width="500" alt="Action Fraud is the UK’s national fraud and cyber crime reporting centre. We provide a central point of contact for information about fraud and cyber crime"></a>

> “the UK’s leading source of unbiased, factual and easy-to-understand information on online safety.”

### Conclusion

For small business and organisations the 'little book of cyber scams' is excellent. For general domestic advice so to is the Citizens Advice.

There's no such thing as a perfectly secure and safe computer system because technology is constantly changing. However being aware of the basic advice from the experts is a big step to reducing yourself as a target and mitigating risk.

----
![cartoon joke on passwords where a man wearing an 'I love my dog' t-shirt has his password guessed](https://www.pwnieexpress.com/hubfs/password_vs_passphrase.jpg)

# Passwords

Lets start with something everybody understand and uses. What is the ideal password? What is a practical but effective password? And how should we manage these passwords in a properly organised way? This is what we'll look at now.

## Creating a password

We all have busy lives and these days passwords are a common part of them. It is very tempting therefore to make it easy on ourselves by remembering a password and re-using it. But this is extremely bad because this is one of the main ways hackers break into systems, by trying the same password eg your 'bee club' password as your 'email' password. They know our human weaknesses and prey on them, hence:

## Tip 1: NEVER USE THE SAME PASSWORD !
<!--
### So what is good password advice?

The UK's National Cyber Security Centre have looked at [how to avoid re-using passwords](https://www.ncsc.gov.uk/blog-post/living-password-re-use) and in brief suggest we consider
 
  1. Using a password manager
 
  2. Write passwords down and store them securely
 
  3. Make your accounts less valuable to attackers

Here is a video from IT security guy Quidsup giving an [overview of password creation](https://youtu.be/7p7NhRfECBk) having considered many of the options, methods and use case. It's slightly technical but essentially says if you can use a random sequence, use a password manager if that helps and make sure your really important stuff ie bank and yes wi-fi router password is long and very random.

-->

### Do NOT use the common passwords

What are the most common passwords? We'll _"thanks"_ to some massive security breeches over the years we now know

![common passwords such as 123456, 123456789, qwerty, 12345678, 111111, 1234567890, 1234567, password, 123123, 987654321, qwertyuiop, mynoob, 123321, 666666, 18atcskd2w, 7777777, 1q2w3e4r, 654321, 555555, 3rjs1la7qe, google, 1q2w3e4r5t, 123qwe, zxcvbnm, 1q2w3e](http://isbuzz.wpengine.netdna-cdn.com/wp-content/uploads/Image-28.png)

So whatever you do **DO NOT CHOOSE ONE OF THESE PASSWORDS!**

### Use Three Random Words

The UK's National Cyber Security Centre's basic password advice is that in many cases just [three random words is often a reasonable security and ease of use compromise](https://www.cyberaware.gov.uk/blog/three-random-words)

> "It is really hard for us to remember lots of complex, unique passwords. Instead we come up with methods to cope that are well known to cyber criminals. For example using ‘Pa55word!’ may follow the rules of using symbols and numbers but it’s easy for hackers to guess."

> Three well-chosen random words provide a good compromise between strength and memorability.

**BUT** three random words can be cracked with a so called 'dictionary' attack. Indeed **four** random English words randomly picked such as "sourceinterfacesgatheredartists", according to one security research blogger, [took security specialists just **5hrs 35mins** though it could have taken up to 4 days](http://www.netmux.com/blog/cracking-12-character-above-passwords). Introducing extra numbers and non alphanumeric characters would have scuppered this but it shows how easy it can be done with modern hardware.

---

## Overall basic minimum security password advice: Use 3 random words and include some symbols and numbers

### quality%medicine£PURCHASED!

----

Here's youTuber Quidsup who is an IT security engineer has produced a video showing [how easy it is to crack weak WiFi passwords](https://youtu.be/F6qmhcR-4Jk). Its a somewhat technical but at least it gives you an idea of how easy it can be if your not careful with passwords.


## How to manage your passwords

### The worst thing you can do!

<a href="https://arstechnica.com/information-technology/2015/04/hacked-french-network-exposed-its-own-passwords-during-tv-interview/"><img src="https://slpowers.files.wordpress.com/2015/04/dreamstime_m_15246603.jpg" width="400" alt="passwords on post-it notes"></a>

In one [broadcast TV interview, passwords written on post-it-notes were exposed to the public](https://arstechnica.com/information-technology/2015/04/hacked-french-network-exposed-its-own-passwords-during-tv-interview/) leading to the entire company, a TV network, being hacked and shut down.

**What happens if someone breaks into your house?**

* Will your passwords, which will be very valuable to criminals, be easily found? They certainly will if just put on post-it-notes.

* Can they be easily lost or destroyed, mislaid etc?
  This will certainly happen if you just pin them to your desk!

----

### **GET YOUR PASSWORDS MANAGEMENT ORGANISED !**

-----

### Physical Password Management

Probably the easiest approach is to have a physical book with passwords in it. Indeed there are password books for sale such as:

<a href="http://www.ebay.co.uk/bhp/password-book"><img src="https://images-na.ssl-images-amazon.com/images/I/91a-DnnN5WL.jpg" width="400" alt="a password book"></a>

though a **cheap blank book is just as good**, in fact sometimes better because its more inconspicuous. 

You might also want to consider miniature password books such as:

<br>
<br>

Kikkerland Password Keeper (NB01)

<a href="https://www.amazon.com/Kikkerland-NB01-Password-Keeper/dp/B014A79QE4/ref=pd_sbs_229_6?_encoding=UTF8&pd_rd_i=B014A79QE4&pd_rd_r=2JGCPV6JPZA3A5Z9F1E7&pd_rd_w=BZqIQ&pd_rd_wg=WhH3W&psc=1&refRID=2JGCPV6JPZA3A5Z9F1E7"><img src="https://images-na.ssl-images-amazon.com/images/I/41A3YtnYVVL._SX425_.jpg" width="400" alt="a password book"></a>

<br>
<br>

Etsy: Notebook necklace Book pendant Leather mini book Tiny notebook

<a href="https://www.etsy.com/uk/listing/272783122/notebook-necklace-book-pendant-leather?ga_order=most_relevant&ga_search_type=all&ga_view_type=gallery&ga_search_query=tiny%20blank%20book&ref=sr_gallery_1"><img src="https://img0.etsystatic.com/176/0/10227115/il_570xN.1082340150_ru0v.jpg" width="350" alt="a password book"></a>

<br>
<br>

Etsy: Plain Tiny Notebook, Tiny Journal, Handmade Tiny Diary and Jotter

<a href="https://www.etsy.com/uk/listing/192453541/plain-tiny-notebook-tiny-journal?ga_order=most_relevant&ga_search_type=all&ga_view_type=gallery&ga_search_query=tiny%20blank%20book&ref=sr_gallery_2"><img src="https://img0.etsystatic.com/032/0/9568544/il_570xN.614527614_siiz.jpg" width="350" alt="a password book"></a>



* Advantages of a physical book
    * Can't be hacked into
    * No batteries required
    * Easy to pass to a trusted family or friend
 
* Disadvantages of a physical book
    * Can be easily stolen 
    * Easily damaged (coffee)
    * Messier to change passwords - pages need to be torn out
    * Need to make sure handwriting is clear

However this is an excellent way forward if you don't have too many passwords to remember.


<!--
**Book Safe**

A blank book that's small enough to be hidden inside something disguised or inside a boring well read book safe that looks inconspicuous on a shelf could be an option. 

<a href="https://youtu.be/oW9cYSuNRoU"><img src="https://img1.etsystatic.com/005/0/5215851/il_fullxfull.364222377_qw8j.jpg" width="100" alt="Make a Book with a Secret Compartment"></a>

an example of a book safe
-->

<img src="https://upload.wikimedia.org/wikipedia/commons/4/41/Topsecretsidebar.jpg" width="350" alt="top secret logo">

**The golden rule:**

### _this book cannot fall into the 'enemies' hands!_

-----

## Password Manager software

These software tools not only store your passwords, but also help you create passwords too. So [what does the UK's National Cyber Security Centre, think of password managers?](https://www.ncsc.gov.uk/blog-post/what-does-ncsc-think-password-managers)

> ...[people could use “password managers” to help them deal with the problem and potentially have a single strong password for things that matter most to apply better protections to a smaller number of things.](http://www.independent.co.uk/news/uk/politics/uk-cyber-security-chief-gchq-internet-passwords-guidelines-ciaran-martin-national-centre-a7578976.html)

From [the NCSC password manager advice website](https://www.ncsc.gov.uk/blog-post/what-does-ncsc-think-password-managers)

> Should I use a password manager?

>  ### Yes. Password managers are a good thing

-----

### Browser based password managers

The [NCSC's advice on using the browser to store passwords](https://www.ncsc.gov.uk/blog-post/what-does-ncsc-think-password-managers) is

> Many web browsers now come with password managers built in, and they can be a very good choice. They are very convenient to use, as they are fully integrated with the web browser - so they know when you're on a website that needs a password, and they just pop up and do their thing. You don't even have to remember a separate master password. So feel free to use the built-in password manager, provided that:

> * You keep your web browser up-to-date.
> * You have some kind of access control on your device such as a PIN/password/biometric

> two things you should be doing anyway!

> "...if you have a Windows laptop, an iPad and an Android smartphone, your passwords may not follow you around everywhere - unless you use the same web-browser on all your devices and log into it. Also, if more than one person uses a device on the same user profile, they would all have access to the same password-protected content. You may not want that."

We will look at password managers built into:

* Chrome and Chromium
* Firefox
* Safari
* Edge
* Opera
* Brave
* Vivaldi


#### Chrome and Chromium

<a href="https://support.google.com/chrome/answer/95606?hl=en"><img src="https://www.dmxzone.com/downloads/images/chrome-chromium-logos.png" width="300" alt="Manage saved passwords in Chrome and Chromium"></a>

[Managing Passwords in Chrome and Chromium](https://support.google.com/chrome/answer/95606?hl=en)

Chrome and Chromium is available on all platforms, Windows, MacOS, Linux, Android and iOS. Chrome saves passwords and also synchronises them so they can be used across all your devices where Chrome or Chromium is stored so long as you are logged in.

[How safe is Chrome at storing passwords?](https://productforums.google.com/forum/#!topic/chrome/p0vglq4ZG-8)

> "...by default, Chrome encrypts your synced passwords with a key that is stored in your Google Account. You can choose to encrypt all of your synced data with a separate sync passphrase instead. You can learn more about how Chrome manages passwords here in the help center..."

#### Firefox

<a href="https://www.mozilla.org/en-US/firefox/features/sync/"><img src="https://www.mozilla.org/media/img/styleguide/identity/firefox/guidelines-logo.7ea045a4e288.png" width="150" alt="Manage saved passwords in Firefox"></a>

Firefox is available on all platforms, Windows, MacOS, Linux, Android and iOS. Firefox sync is the built in password facility. 

> ["...a “wrapped” version of your secret key, protected by your password, is stored alongside your Firefox Account. This means you can recover all your data, even if you lose all your devices at the same time. Setting up a new device only requires typing your Firefox Account email and password into it."](https://blog.mozilla.org/services/2014/04/30/firefox-syncs-new-security-model/)

> "The security of your data .. depends upon your password. If your password is guessable, somebody else could connect to your account and decrypt your data. Of course, the best passwords are randomly generated...."

> ["...Firefox Sync ensures that your sync data is encrypted before it ever leaves your machine, and that the password to unlock this encryption is never transmitted to the server. Not even Mozilla can access your sync data..."](https://medium.com/mozilla-tech/how-firefox-sync-keeps-your-secrets-if-tls-fails-14420d45885c)

#### Safari

<a href="https://support.apple.com/kb/PH21446?locale=en_GB"><img src="http://icons.iconarchive.com/icons/johanchalibert/mac-osx-yosemite/1024/safari-icon.png" width="150" alt="Safari password management"></a>

[Safari for Mac: Passwords preferences in Safari](https://support.apple.com/kb/PH21446?locale=en_GBn)

Tip: Safari is only available OSX/MacOS and iOS. So if your switching from Mac to Linux its wise to save your bookmarks in Safari and switch over to another browser and import your bookmarks into that browser whilst still in OSX.


#### Edge

<a href="https://support.apple.com/kb/PH21446?locale=en_GB"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d6/Microsoft_Edge_logo.svg/512px-Microsoft_Edge_logo.svg.png" width="130" alt="Safari password management"></a>

[Remember passwords in Microsoft Edge](https://support.microsoft.com/en-gb/help/4028534/windows-remember-passwords-in-microsoft-edge)

Tip: Edge is only available Windows. If your switching from Windows to Linux its wise to save your bookmarks in Edge and switch over to another browser and import your bookmarks into that browser whilst still in Windows.



#### Opera

The opera browser

<a href="http://www.opera.com/help/tutorials/security/password/"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/Opera_2015_icon.svg/512px-Opera_2015_icon.svg.png" width="150" alt="Opera password management"></a>

> ["....Password manager: You can use Opera's password manager to save username and password details so that you can easily log in to websites with one click, without having to remember your details each time. To protect your privacy, your details are scrambled. To view the password manager, select Settings… from the main menu. Click 'Privacy & security' on the left sidebar. Under 'Passwords', click Manage saved passwords..."](http://www.opera.com/help/tutorials/security/password/)

Opera is available on Windows, MacOS and Linux. A 'mini' (ie limited) version of Opera is also available for Android and iOS.

Note: Though it is closed source (which many will argue implies its inherently less secure) though it does have one major unique selling point; [Opera has a free VPN built in.](https://youtu.be/0_Ik5ociync)

<a href="https://youtu.be/0_Ik5ociync"><img src="https://i.ytimg.com/vi/0_Ik5ociync/hqdefault.jpg?sqp=-oaymwEXCPYBEIoBSFryq4qpAwkIARUAAIhCGAE=&rs=AOn4CLDnPChZxzvgrAhaYLPAaDU1t-ZH8A" width="300" alt="Opera VPN on youtube"></a>


#### Brave

<a href="https://brave.com/"><img src="https://upload.wikimedia.org/wikipedia/en/a/a5/Brave_Software_Logo.png" width="150" alt="Manage saved passwords in Brave"></a>

Brave is available on Linux, Windows, MacOS, Android, iOS. Brave has a password facility similar to Chrome's but not as good as Firefox's "master password" sync system; though that [feature will likely come soon.](https://community.brave.com/t/master-password/289)

Brave is open source and seeks to block website trackers and remove adverts automatically, though it will put its own adverts in instead. It has an extremely talented team behind it being founded by Brendan Eich, the creator of JavaScript and co-founder [and very briefly the CEO](https://www.theguardian.com/commentisfree/2014/apr/07/brendan-eich-has-the-right-to-fight-gay-rights-but-not-to-be-mozillas-ceo) of Mozilla, the foundation that creates Firefox. 

Canonical, the developer of Ubuntu, is also giving Brave some support too assisting with [full snap implementation](https://snapcraft.io/).


#### Vivaldi

<a href="https://forum.vivaldi.net/topic/9873/show-passwords-how"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e4/Vivaldi_web_browser_logo.svg/456px-Vivaldi_web_browser_logo.svg.png" width="150" alt="Manage saved passwords in Vivaldi"></a>

Vivaldi is not open source. It aim is to support [ heavy Internet users, and previous Opera web browser users](https://en.wikipedia.org/wiki/Vivaldi_(web_browser)).

Vivaldi is available on Linux, Windows, MacOS. As Vivaldi uses the Chrome engine, it has a password facility similar to Chrome's but probably not as good as Firefox's "master password" sync system

----



### Stand-alone password managers

[The NCSC advice on stand-alone password managers is](https://www.ncsc.gov.uk/blog-post/what-does-ncsc-think-password-managers)
> Compared to browser-based managers, stand-alone password managers tend to do a better job of keeping your passwords available to you on all your different devices, no matter what platform they're on. They give you a little more control over when and where you use your passwords, as you get to press a button to say 'I want to use the password please', rather than the web page in the browser requesting one when it feels like it.

> Importantly, with a stand-alone password manager you do have to create and remember a long master passphrase (unlike with a browser-based one). Stand-alone password managers may also include more advanced features, such as:

> notifications about compromised websites
> flagging up reused or weak passwords
> prompting you to change old passwords*
> helping you change passwords for some websites, by integrating with your browser
> multi-factor authentication

Stand-alone password managers fall into three categories

* Cloud based (they store some data on remote computers)
* Local database (they store some data localy)
* 'Stateless' or 'deterministic' (they store no data)

#### Cloud based password Managers

* LastPass
* 1Password
* Bitwarden

#### Local database password managers

* KeeWeb
* KeyPassXC
* KeyPass 2.36
* Gnome Keyring
* Kwallet

#### Stateless/ deterministic password managers

* LessPass
* Forgiva

-----
#### Cloud based password Managers

##### [LastPass](https://www.lastpass.com/)

<a href="https://www.lastpass.com/"><img src="https://lh3.googleusercontent.com/0VlfPMhEKP_VKwbWQc9OqPSCLPsrd1rQlYGRkstwWWu83rJGiHVLbMntWzIqH8GNobOi=w300" width="150" alt="Lass pass password manger"></a>

> ["...a freemium password management service that stores encrypted passwords in private accounts. LastPass is standard with a web interface, but also includes plug-ins for many web browsers and apps for many smartphones..."](https://en.wikipedia.org/wiki/LastPass)

A very popular password manage and easy to install as an extension on most browsers. You have to remember (or keep safe in a physical password book) a 'master password'. In March 2017 it was reported that a code exploit (which could allow passwords to be stolen) was discovered by a Google security analyst. [LastPass responded quickly to fix the issue]((https://blog.lastpass.com/2017/03/important-security-updates-for-our-users.html/)) and provided feedback to Lastpass users.

Though lastPass has been hacked a number of times so far it appears that its encryption and security has fended of the worst of the cyber attacks. However the big issue with LastPass is that you passwords , though heavily encrypted, are stored in the 'cloud' i.e. someone else's computer, in fact some other country and legal jurisdiction too.

-----

###### [1Password](https://1password.com/)

<a href="https://1password.com/"><img src="https://upload.wikimedia.org/wikipedia/en/thumb/1/15/1Password_Icon_%28RGB%29.svg/768px-1Password_Icon_%28RGB%29.svg.png" width="150" alt="1-Password password manger"></a>

1Password has a basic freemium password management service, storing encrypted passwords locally.

> ["...1Password has long supported the use of a local file to store encrypted passwords, and now offers synchronization, monitoring, and other benefits through an optional cloud service. 1Password also supports synchronization of password vaults using Dropbox (all platforms) or iCloud (MacOS and iOS only). If you would prefer not to use the cloud for password synchronization, 1Password can synchronize password vaults across Windows, MacOS, iOS, and Android clients directly via Wi-Fi..."](https://www.csoonline.com/article/3198507/security/the-6-best-password-managers.html)

-----

##### [BitWarden](https://bitwarden.com/)

<a href="https://bitwarden.com/"><img src="https://lh3.googleusercontent.com/3-iosoCIACLFWUQDdaKH9a8EBFqqNTMLTzcgfTlwr8drgaNnb3wMaz6786ozyyYGiF4=w300" width="150" alt="Bit warden password manager"></a>


> "The easiest and safest way for individuals, teams, and business organizations to store, share, and sync sensitive data" 

[Why should I trust bitwarden with my passwords?](https://help.bitwarden.com/article/why-should-i-trust-bitwarden/)

* bitwarden is 100% open source software. All of our source code is hosted on GitHub and is free for anyone to review. Hundreds of software developers follow bitwarden’s source code projects.

* The only store encrypted versions of your passwords that only you can unlock and sensitive information is encrypted locally before ever being sent to our cloud servers.

* As a business bitwarden claim that if they did anything questionable they would be out of business.

----

##### [Encryptr](https://spideroak.com/encryptr/)

> "a cloud-based password manager and e-wallet. It was built on the zero-knowledge Crypton framework and is currently available for Android, Linux, macOS, iOS and Windows. It is free, open source and uses client-side encryption"

<a href="https://spideroak.com/encryptr/"><img src="https://cdn.pixabay.com/photo/2013/11/21/07/30/keychain-214450_960_720.jpg" width="200" alt="Encrypt password manager"></a>

-----

#### Local database password managers

##### [KeeWeb](https://keeweb.info/)

> ["This webapp is a browser and desktop password manager compatible with KeePass databases. It doesn't require any server or additional resources. The app can run either in browser, or as a desktop app."](https://github.com/keeweb/keeweb/wiki/FAQ)

<a href="https://bitwarden.com/"><img src="https://avatars3.githubusercontent.com/u/18244763?v=4&s=400" width="150" alt="Kee web password manager"></a>

Judging by [KeeWeb's GitHub contributions](https://github.com/keeweb/keeweb/graphs/contributors) this was quite active until July 2017 though mostly has come from one person. However as they point out themselves

> ["Q: What will happen, if KeeWeb gets abandoned? A: You can switch to any other KeePass-compatible client. We don't lock you in."](https://github.com/keeweb/keeweb/wiki/FAQ)

------

##### [KeePassXC](https://keepassxc.org/)

<a href="https://keepassxc.org/"><img src="https://keepassxc.org/logo.png" width="150" alt="Key pass X C"></a>

> ["...a community fork of KeePassX, a native cross-platform port of KeePass Password Safe, with the goal to extend and improve it with new features and bugfixes to provide a feature-rich, fully cross-platform and modern open-source password manager"](https://keepassxc.org/project)

* Auto-Type on all three major platforms (Linux, Windows, macOS)
* Twofish encryption
* YubiKey challenge-response support
* TOTP generation
* CSV import
* Command line interface
* DEP and ASLR hardening
* Stand-alone password and passphrase generator
* Password strength meter
* Using website favicon as entry icons
* Merging of databases
* Automatic reload when the database was changed externally
* KeePassHTTP support for use with Firefox, Google Chrome, Chromium and Safari.

The development of KeypassXC seems to be very healthily and vibrant judging by the [GitHub contribution graph of KeyPassXC](https://github.com/keepassxreboot/keepassxc/graphs/contributors)

somewhat confusingly another password manager is called 'KeyPass' is also available

-----

##### [KeyPass 2.36 Professional Edition](http://keepass.info/)

<a href="http://keepass.info/"><img src="http://keepass.info/images/icons/keepass_512x512.png" width="150" alt="Key pass"></a>

Featuring

* Strong Security
* Multiple User Keys
* Portable and No Installation Required, Accessibility
* Export To TXT, HTML, XML and CSV Files
* Import From Many File Formats
* Easy Database Transfer
* Support of Password Groups
* Time Fields and Entry Attachments
* Auto-Type, Global Auto-Type Hot Key and Drag&Drop
* Intuitive and Secure Clipboard Handling
* Searching and Sorting
* Multi-Language Support
* Strong Random Password Generator
* Plugin Architecture
* Open Source!

to install use the software manager as per normal

------

##### Password and security Keyrings for Linux

If you've ever use Windows or [Apples Mac keychain](https://support.apple.com/kb/PH20093?locale=en_US), there are two Linux alternatives Gnome Keyring and KDE KWallet

### Gnome Keyring

<a href="https://wiki.gnome.org/action/show/Projects/GnomeKeyring?action=show&redirect=GnomeKeyring"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/12/Seahorse_icon_hicolor.svg/250px-Seahorse_icon_hicolor.svg.png" width="200" alt="g-nome keyring"></a>

> "a collection of components in GNOME that store secrets, passwords, keys, certificates and make them available to applications."

### KWallet

<a href="https://userbase.kde.org/KDE_Wallet_Manager"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b7/KWallet_icon.svg/128px-KWallet_icon.svg.png" width="150" alt="KDE KWallet"></a>

> "..a tool to manage the passwords on your KDE system. By using the KDE wallet subsystem it not only allows you to keep your own secrets but also to access and manage the passwords of every application that integrates with the KDE wallet."

-----

#### Stateless/ deterministic password managers

With these password managers , they don't have a database either in the cloud or locally stored. Instead you have a simple master password or phrase. Now the other passwords are formed uniquely from a deterministic (always the same) formula using the “master password” plus some public information. Nothing (ideally) is stored anywhere.

Some people have been [critical of these password managers](https://tonyarcieri.com/4-fatal-flaws-in-deterministic-password-managers)
These so called 'deterministic' password derivation schemes date back to around 2002. All passwords are derived for all sites from one single password but site passwords have to be tweaked to cater for individual site password requirements. This can make user experience less than ideal.
Another issue is what if we want to change a password because of some security breach such has happened with [Yahoo](https://en.wikipedia.org/wiki/Yahoo!_data_breaches) or [Adobe](https://nakedsecurity.sophos.com/2013/10/04/adobe-owns-up-to-getting-pwned-login-and-credit-card-data-probably-stolen-all-passwords-reset/)? How to change a password if its based solely on a site and a master password? Moreover you can't sore extra data in this password system such as security questions. Finally if one gets the master password then big problem! All passwords are lost.

In [response to these criticisms](https://rlindsgaard.github.io/rndphrase/2016/11/23/why-tony-arcieri-is-wrong-on-deterministic-password-managers.html) 

* [LessPass](https://lesspass.com/#/)

* [Forgiva](https://forgiva.com/)

----

##### [LessPass](https://lesspass.com/#/)

<a href="https://lesspass.com/#/"><img src="https://avatars3.githubusercontent.com/u/17266927?v=4&s=400" width="150" alt="Kee web password manager"></a>

> ["Stateless Password Manager: Stop wasting your time synchronizing your encrypted vault. Remember one master password to access your passwords, anywhere, anytime. No sync needed"](https://lesspass.com/#/)

[How does this compare with KeePass?](https://github.com/lesspass/lesspass/wiki/FAQ#how-does-this-compare-with-keepass)

| Keepass | LessPass |
| ---- | ---- |
store password in an encrypted vault | compute a unique password for every site based on a unique information you know
| While this is great, you need a way to sync your vault between all your devices | No need to sync your passwords.
| "fat client" | a web app, a Firefox and Chrome extension as well as a CLI tool

There have been some concerns raised about LessPass, one video in particular ["The Horror of LessPass"](https://youtu.be/sdlGy3kg2lM) found many problems.

However the creator and lead developer [Guillaume Vincent addressed these concerns very quickly and professionally](https://github.com/lesspass/lesspass/issues/88) and emphasised the power of open source to identify problems and strengthen security.

> ["We really like the idea of ​​an open culture: all bugs that we find are visible. We document our algorithms and our approach: no magic, no black box"](https://blog.lesspass.com/lesspass-how-it-works-dde742dd18a4)

[LessPass is **now a 'featured' 5 star add-on for Mozilla's Firefox**](https://addons.mozilla.org/en-US/firefox/addon/lesspass/), which exemplifies its quality as a project.

-----

##### [Forgiva](https://forgiva.com/)

<a href="https://forgiva.com/"><img src="https://forgiva.com/r2/fish-logo.png" width="150" alt="Forgiva password manager"></a>

> ["....What is Forgiva can be called in terms? It is called stateless (or deterministic) password manager...it's not a key-derivation algorithm but a "combination algorithm" which generates way-much stronger keys other than bcrypt,scrypt and argon2...."](https://forgiva.com/faq)

------

## Password Manager - Overall advice

* Passwords should be a minimum of three random words with symbols interjected

* Password should be properly managed, not pinned as post-it-notes which is very dangerous.

* Passwords should be managed by using 
  * A physical book kept safely hidden somewhere
  * Use a software password manger

* Software password mangers come in 3 forms
  * Built in to browser (Firefox or Brave's password management are recommend)
  * Data stored in the cloud include LastPass, 1Password, BitWarden, Encryptr
  * Data stored locally include KeeWeb, KeyPassXC, KeyPass 2.36, Gnome Keyring and KWallet
  * No (or almost no) data stored (stateless) eg LessPass, Forgiva

  **recommend physical book for extremely important passwords (email, bank, Wifi), LastPass, 1Password, KeyPassXC for most typical passwords and possibly for low impact if hacked sites, LessPass

------

## [Two factor identification (2FA)](https://en.wikipedia.org/wiki/Multi-factor_authentication) on sites or more simply "passwords for your passwords"

This is based on something you know (your password) and something you own (a mobile phone or similar). The mobile will typically produce a random 6 digit number every minute that is synchronised to your password.
Not only does a would be attacker need your password, but also your 6 digit number which, because its time based, means they would need to obtain your mobile too.

This makes it much more difficult to attack a site with 2FA set, and why all email and banking passwords should use 2FA.

Bluntly, its dangerous to rely solely on a password for important sites.

### Google's Authenticator

<a href="https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2"><img src="https://lh3.googleusercontent.com/XCnRvmucMApw3Xs27cMeR5I_Mx1qiiDLjq-9fGzjX6VfbVC4IztvTC7NwQUzBl-qhLaW=h900" width="200" alt="Google two factor authentication app at the play store"></a>

### Apple's iOS

<a href="https://www.macworld.com/article/3184650/ios/how-to-set-up-two-factor-authentication-for-your-apple-id-and-icloud-account.html"><img src="https://images.techhive.com/images/article/2017/03/two_factor_setup_iphone_2-100715155-orig.jpg" width="300" alt="Google two factor authentication app at the play store"></a>

### [Yubikey](https://www.yubico.com/)

<a href="https://www.yubico.com/"><img src="https://www.yubico.com/wp-content/uploads/2014/10/yubikey-blue-duotone1-444x224.jpg" width="300" alt="Yubi key two factor authentication"></a>

> "...[The YubiKey offers strong authentication with one touch or tap.](https://www.yubico.com/why-yubico/for-individuals/) Unlike two-factor authentication using SMS, the YubiKey does not require network connectivity or access to a mobile device. Just touch or tap the YubiKey to authenticate...."

> [LastPass, KeyPass and other password managers integrate well with the YubiKey](https://www.yubico.com/solutions/#password-management)
> "Yubico products work out of the box with hundreds of services and applications for personal and business use. Scroll over the logos to view instructions for each service."

##### This may suite someone who isn't comfortable, or is frustrated using Google authenticator
The Yubi-key can be easily removed from the PC and, for example, worn around the neck. You can have a clone that can remain with another user. This might suit a home user who's less technical and getting IT support from a family member perhaps.

-----

### 2FA - Overall advice


* Always use two factor identification on important sites such as email, banks, social Media, Google accounts etc

* If your managing someone else's computer, consider what happens if they loose their mobile and can't use the authenticator.

* Consider purchasing a Yubi-key is Google authenticator becomes unworkable.

-----

## Typical Cyber Attacks

Having a very strong password and managing those passwords is a very important security step. However it just the beginning of minimising your 'attack surfaces' in other-words addressing where your likely to be vulnerable.

To improve our security one obvious way is to look at how criminals typically attack computer systems and how we can mitigate these attacks.

we will look at

* Firewalls
* Ransomware Attacks
* Email attacks
* Infected installation attacks
* Local user attack
* Wi-Fi Router hacking
* Bluetooth attacks (BlueBorne)
* Infected media attack
* Drive by attack

### To filter out a lot of unwanted communications, use a Firewall

Ensure your Firewall is turned ON; Youtuber 'Average Linux User' shows [how to turn on the firewall called the Gufw](https://youtu.be/RXV6FXVL6xI?t=8m22s) (the Graphical Uncomplicated Firewall) in this video.

<a href="http://gufw.org/"><img src="https://help.ubuntu.com/community/Gufw?action=AttachFile&do=get&target=enabled.png" width="300" alt="Gufw firewall"></a>

### Ransomware attacks (and catastrophic loss)

### Fundamental strategy: Have data band system snapshots backups

[Linux Mints mintBackup Tool to Get Big Improvements](http://www.omgubuntu.co.uk/2017/09/linux-mint-bring-big-improvements-backup-tool)

![linux mint's mint backup tool](https://community.linuxmint.com/img/screenshots/mintbackup.png)

[Backup management for Linux Mint 18.3](http://blog.linuxmint.com/?p=3340) which is anticipated to be released around December 2017 will improve the Linux mint backup tool, MintBackup (for home directory backup) and also include a system restore facility called [Timeshift.](http://www.teejeetech.in/p/timeshift.html)

> Timeshift is an excellent tool which focuses on creating and restoring system snapshots. It’s a great companion to mintBackup which focuses on personal data. The two applications will be installed by default and complement each others in Linux Mint 18.3.

> [We’re currently working ...to improve translations and desktop integration for Timeshift, add window progress support into it and improve its support for HiDPI.](http://blog.linuxmint.com/?p=3340)

[Backup management for Linux Mint is discussed in this book](https://books.google.co.uk/books?id=AJ0uDwAAQBAJ&pg=SA9-PA63&lpg=SA9-PA63&dq=linux+mint+mintbackup&source=bl&ots=ct16WSe3zt&sig=2wS2ijN_kuUHA2UHnrUkx3baONo&hl=en&sa=X&ved=0ahUKEwiBvN-wksPWAhUiCsAKHVcGCfUQ6AEIZTAJ#v=onepage&q=linux%20mint%20mintbackup&f=false)
  
And for those who come from Mac's and using Ubuntu MATE, you may wish to try out [Cronopete](http://www.rastersoft.com/programas/cronopete.html)

> Cronopete is a Linux clone of Time Machine, the backup utility for Mac from Apple. It aims to mimic it as closely as possible.

<a href="http://www.makeuseof.com/tag/10-easy-ways-restore-linux-system/"><img src="http://cdn.makeuseof.com/wp-content/uploads/2016/03/linux-system-restore-cronopete.png?x45289" width="400" alt="cronopete backup tool review"></a>

> Cronopete combines the backup and snapshot paradigms and forces you to keep snapshots on an external device. By default, it checks your files for changes every hour, but you can change the interval in the configuration dialog. If a file has not changed, Cronopete will only hard-link to it instead of copying the file, which helps save disk space.

Another popular choice for backup is Déjà Dup

> [Déjà Dup aims squarely at the casual user. It is not designed for system administrators, but rather the less technically savvy.](https://wiki.gnome.org/Apps/DejaDup/Mission) 

Fedora have produced a guide ["Easy backups with Déjà Dup"](https://fedoramagazine.org/easy-backups-with-deja-dup/)

[Grsync](http://www.opbyte.it/grsync/)

![grsync](https://upload.wikimedia.org/wikipedia/commons/thumb/6/6d/Grsync_captura_de_pantalla.png/300px-Grsync_captura_de_pantalla.png)

You-tuber Joe Collins who is an avid Linux Mint user favours the Grsync tool and has produced a couple of video guides to [creating and restoring backups](https://youtu.be/NV3N2N1wIa8) and also how to [make backups with Grsync.](https://youtu.be/6nOojLe_CI0)

##### Check your system restore ability
If for some reason you cannot restore using the above mentioned tools, you may also wish to consider cloning your hard drive using [Clonezilla.](http://clonezilla.org/) this is a popular tool and works on Linux, Windows and Mac too. It is a bit by bit copy and employed properly should gaurentee full recovery. Aswith any other tool its best to keep this clone up to date. Regard this as your 'emergency' backup rather than your regular one.

#### Conclusion

Whatever backup tool you choose backups should be:

* Off-site  (protects from disasters in one location taking out your primary computer and your backup) 
* Encrypted (protects from unauthorized access to your personal data, especially since backup locations are not always trusted) 
* Regular (if you only backup when you remember to, you're not backing up frequently enough) 

#### Overall Backup advice

* Follow the [data backup 3-2-1 rule](https://youtu.be/rFO6NyLIP7M?t=11s): 
  * Have at least three copies of your data.
  * Store the copies on two different media.
  * Keep one backup copy off-site.

* If on Linux Mint, use MintBackup to backup your home directory and (as from Mint 18.3) use Timeshift as a system restore.

* If using Ubuntu MATE use [DejaDup](https://wiki.gnome.org/action/show/Apps/DejaDup?action=show&redirect=DejaDup) which is designed for home and 'casual' users.

* Also make a complete clone of your machine using [Clonezilla](http://clonezilla.org/) to guard against ransomware, theft or similar catastrophic loss

* Schedule and test your backup and clone mechanism

### System & Kernel updates

#### Linux Mint Security Settings

Some may disagree, but the 'always update everything' option at the bottom is likely the best option even for newbies

![select the always update everything option](https://mintguide.org/uploads/posts/2017-05/1494411019_linux_mint_001.png)this option will ensure the latest stable kernels are installed and therefore any security issues such as BlueBorne should be quickly addressed. 


### Malicious emails

<a href="https://www.getsafeonline.org/protecting-your-computer/spam-and-scam-email/"><img src="https://www.getsafeonline.org/themes/site_themes/getsafeonline/images/article_images//Spam---Scam-emailN.jpg" width="800" alt="email safety advice"></a>

Advice from [Get safe online](https://www.getsafeonline.org/protecting-your-computer/spam-and-scam-email/) is

##### email Scams

> Scams are generally delivered in the form of a spam email (but remember, not all spam emails contain scams). Scams are designed to trick you into disclosing information that will lead to defrauding you or stealing your identity. 

> email scams include emails offering financial, physical or emotional benefits, which are in reality linked to a wide variety of frauds. These include emails posing as being from ‘trusted’ sources such as your bank or anywhere else that you have an online account. They ask you to click on a link and then disclose personal information.

##### email safely

> * Do not open attachments from unknown sources.

> * **If in doubt, contact the person or organisation the email claims to have been sent by ... better safe than sorry.**

> * Do not readily click on links in emails from unknown sources. Instead, roll your mouse pointer over the link to reveal its true destination, displayed in the bottom left corner of your screen. Beware if this is different from what is displayed in the text of the link from the email.

> * Do not respond to emails from unknown sources.

> * Do not make purchases or charity donations in response to spam email. 

> * Don’t click on ‘remove’ or reply to unwanted email.

> * Check junk mail folders regularly in case a legitimate email gets through by mistake.

> * When sending emails to multiple recipients, list their addresses in the 'BCC' (blind copy) box instead of in the 'To' box. In this way, no recipient will see the names of the others, and if their addresses fall into the wrong hands there will be less chance of you or anybody else receiving phishing or spam emails.

> * Similarly, delete all addresses of previous parties in the email string, before forwarding or replying.

> * Ensure spam filtering is switched on. 

> * When choosing a webmail account such as gmail, Hotmail and Yahoo! Mail, make sure you select one that includes spam filtering and that it remains switched on.

> * Most internet security packages include spam blocking. Ensure that yours is up to date and has this feature switched on. 


#### [Thunderbird Basics](https://support.mozilla.org/en-US/products/thunderbird)

<a href="https://support.mozilla.org/en-US/products/thunderbird"><img src="https://www.mozilla.org/media/img/styleguide/identity/thunderbird/logo.8e4d6e7ae7de.png" width="200" alt="thunderbird basics"></a>

<br>

* Allowing remote content
* Scam filters
* Spam detection
* Master Password
* Encrypted server default
* Digitally Signed and encrypted emails


<br>
<br>

[**Allowing remote content**](https://support.mozilla.org/en-US/kb/remote-content-in-messages)

<a href="https://support.mozilla.org/en-US/kb/remote-content-in-messages"><img src="https://support.cdn.mozilla.net/media/uploads/gallery/images/2016-06-25-09-51-48-ba4a40.png" width="600" alt="typical thunderbird remote content list"></a>

Executable malware can be embedded in images. Also spammers verify your email address by detecting if an image they sent you has been viewed. Therefore by default, images and other content embedded in messages from people you don't know is blocked. 

If you trust the source as a one-off you can click the "Show Remote Content". However if you always want to see content from this trusted source then click 'Allow remote content from'. Note that an email may contain a number of remote source. For example a trusted sender may also be using a marketing campaign tool such as [doubleclick](https://www.doubleclickbygoogle.com/solutions/digital-marketing/campaign-manager/) and this would appear in the preferences list as a separate 'Allow remote content'. 

You can choose just to allow what you want. Very handy if you want to avoid your data being used in certain marketing campaigns.

<br>
<br>


[**Thunderbird scam detector**](https://support.mozilla.org/en-US/kb/thunderbirds-scam-detection)

<a href="https://support.mozilla.org/en-US/kb/thunderbirds-scam-detection"><img src="https://support.cdn.mozilla.net/media/uploads/gallery/images/2012-06-10-14-11-05-9b80de.png" width="600" alt="Thunderbird email spam detection"></a>


> [Thunderbird uses its built-in scam filtering](https://support.mozilla.org/en-US/kb/) that is part of the junk filtering functions. It looks for characteristics in messages that are common in scam messages, for example:

> * Links with numerical server names (http://127.0.0.1/).

> * Links where the text doesn't match the server name (for example, the text of the message might say "https://secure.example.com" but the link actually goes to "http://phishing.example.com" instead). Phishers do this to fool you into going to their site. Unfortunately some legitimate mailing lists also do this with redirectors for tracking purposes.

> * A remote image link that has different image source than the link points to (spoofing a legitimate web site, similar to the link spoofing described above). 

<br>
<br>

[**Using the Spam filter**](https://www.lifewire.com/turn-on-spam-filter-thunderbird-1173123)

<a href="https://support.mozilla.org/en-US/kb/thunderbird-and-junk-spam-messages"><img src="https://support.cdn.mozilla.net/media/uploads/gallery/images/2012-03-26-18-06-55-ba572d.jpg" width="600" alt="spam filter options"></a>

> [Make sure the spam filter is enabled in Mozilla Thunderbird if you want it to help you keep your inbox clean.](https://www.lifewire.com/turn-on-spam-filter-thunderbird-1173123) Thunderbird includes a highly efficient spam filters using Bayesian statistical analysis. After a bit of training, its spam detection rate is stellar while false positives are practically nonexistent. If you do not like spam in your Mozilla Thunderbird, Netscape or Mozilla Inbox, you should really turn the junk mail filter on.

> [Tell Thunderbird what is junk:](https://support.mozilla.org/en-US/kb/thunderbird-and-junk-spam-messages) In order for this filter to be effective, you must train it to recognize the messages that you consider to be junk and the messages that you consider to be not junk. So you will want to mark messages as junk, not delete them. 

<br>
<br>

[**Thunderbird Master password**](https://support.mozilla.org/en-US/kb/protect-your-thunderbird-passwords-master-password)

Thunderbird can save passwords for each account, so you don't have to re-enter them when you check for new messages.

<img src="https://support.cdn.mozilla.net/media/uploads/gallery/images/2011-03-14-10-07-50-0c0fbe.png" width="600" alt="Thunderbird can save passwords for each account, so you don't have to re-enter them when you check for new messages">

<br>
<br>

[**Thunderbird checks if your server is encrypted**]()

<img src="https://support.cdn.mozilla.net/media/uploads/gallery/images/2011-09-14-00-53-07-65d5a5.png" width="600" alt="This warning is displayed if you set up a mail server which does not use encryption">

<br>
<br>

> This warning is displayed if you set up a mail server which does not use encryption (such as SSL or TLS) in order to protect your connection. The consequence is that (in theory) all your communication with this server (including login, password transmission and mail transfer) can be intercepted and read by a third party interloper. 

If you get this warning move to an mail provider which offers a secure connection eg Gmail.

<br>
<br>

[**Digitally Signed and encrypted emails**](https://support.mozilla.org/en-US/kb/digitally-signing-and-encrypting-messages)


> The email infrastructure that everyone uses is, by design, not secure. While most people connect to their email servers using a secure ("SSL") connection, some servers allow unsecured access. Furthermore, as the message moves through its transmission path from sender to recipient, the connections between each server are not necessarily secure. It is possible for third parties to intercept, read and alter email messages as they are transmitted. 

> To encrypt messages, you can use the public-key cryptographic system.

----

### Infected Installation files

**Use official software repositories** with the software manager as much as you can. 

<a href="https://youtu.be/8_v8sPr9zkA"><img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ9KErjR70aatVQJhgyYHjTCMzjdt4_qVoI5emjNowc4IC6M7sH" width="500" alt="how to Install Applications in Ubuntu Linux"></a>

Also Mozilla's recommended Firefox extensions may also be considered safe (eg LessPass) because Mozilla is a respected open source organisation and the LessPass extension code is publicly viewable.

Downloading from popular well known software project homepage eg kdenlive is safe. However never go to a site where you get a paid-for content or software application for free that you would normally pay for. These are highly Ilkley to be illegal and dangerous sites.

Because an app says its open source does not mean its open source or safe, criminals lie!

By learning about trusted organisations such as KDE, Mozilla, Gnome you will become more comfortable with who to trust. GitHub is the most popular way to have code publicly scrutinised and therefore is likely to be safe.

Bottom line, if your unsure don’t download and stick with what's in the software repository using the software management tool.


**Be careful adding PPA's**

Personal Package Archive
The second best way to get software is to use a PPA. These are unofficial repositories that anyone can set up. However if you make sure its from a reputable place it should be safe. PPA's are also a way to get the latest version of an app that might not be as up-to-date in the official repository.

The video ["Adding a PPA the GUI Way in Linux Mint"](https://youtu.be/cRzHp1b4Ji4?t=1m29s) is a reasonable guide for new users on how to add a PPA using a GUI. However typically people use the terminal to add a PPA and that's what Joe Collins demonstrates in his video ["Working with Ubuntu PPAs".](https://youtu.be/t8YgNfgdjAc)

(Remember: A shortcut to open the terminal in Linux Mint is pressing keys CTRL+ALT+T)

Here is how to add a [PPA for the latest version of LibreOffice](http://www.omgubuntu.co.uk/2017/07/how-to-install-libreoffice-5-4-on-ubuntu) using the terminal.

Note: OMGUbuntu is a respected Linux magazine, indeed they have conducted official polls on behalf of Canonical and others for desktop Linux user feedback.

### Local user deliberate attack

![catroon guessing password](https://s3.amazonaws.com/lowres.cartoonstock.com/computers-computer_security-password_protected-passwords-security_measures-guesses-aton4176_low.jpg)

This is really only relevant to those with machines in public spaces for example a laptop taken to a coffee shop or a business PC in an open desk enviroment. Basically people guess at your password. So the answer is simple; use a random secure password, NOT your pets name and ‘123’, surname, son and daughters names etc. It has to be better than that!


### WiFi router Hacking

[Lifewire have a good article on how to secure a WIFi router](https://www.lifewire.com/securing-your-new-wireless-router-2487673)

In summary
1. Set a Strong Router Admin Password
2. Upgrade Your Router's Firmware
3. Turn on WPA2 Wireless Encryption
4. Set a Strong SSID (Wireless Network Name) and Pre-Shared Key (Wireless Network Password)
5. Turn on Your Router's Firewall And Configure it
6. Enable Your Router's 'Stealth Mode' (if available)
7. Disable Your Router's 'Admin Via Wireless' Feature

[To change your WiFi routers password](https://www.lifewire.com/how-to-change-your-wifi-networks-password-2487651) (summarised)

1. Determine The Admin Interface For Your Router And Enter it in Your Web Browser
2. Log into The Administrative Console on Your Router
3. Under The Wireless Security Configuration Section, Ensure That You Are Using The Latest Encryption Available
4. Create a Strong Password For The Pre-Shared Key (Wireless Network Password)

Likewise [security engineer Quidsup has produced a video on basic methods to break Wi-Fi passwords and how to defend from these attacks.](https://youtu.be/F6qmhcR-4Jk)

<a href="https://youtu.be/F6qmhcR-4Jk"><img src="https://i.ytimg.com/vi/F6qmhcR-4Jk/hqdefault.jpg?sqp=-oaymwEXCPYBEIoBSFryq4qpAwkIARUAAIhCGAE=&rs=AOn4CLBfIMhdolf8y0TCu9eIo4zNQBAtNQ" width="300" alt="video on cracking wifi passwords and defending against these attacks"></a>


In brief

1) Don’t assume that your Wi-Fi can’t be picked up, antennas can be easily bought and [made to pick up WiFi radio signals from even a mile a way.](https://youtu.be/F6qmhcR-4Jk?t=3m26s)
2) Use WPA2
3) WPS uses a 7 digit pin number. In 2011 a flaw was found to allows the pin number to be cracked in a matter of hours. Turn WPS OFF.
4) Perfectly legitimate [security tools can be used to crack WiFi](https://youtu.be/F6qmhcR-4Jk?t=6m24s)
5) Rename your router


### Bluetooth attack

Bluetooth attacks such as [Bluejacking, bluesnarfing or Bluebugging](http://www.eetimes.com/document.asp?doc_id=1275730) used to be associated with mobile phones. However in September 2017 a new Bluetooth attack tool called [BlueBorn was discovered by a IT security company Armis.](https://www.armis.com/armis-identifies-new-airborne-cyber-threat-blueborne-exposes-almost-every-device-remote-attack/)

> "...affecting over 5 billion Android, Windows and Linux devices could allow attackers to take control of devices, access corporate data and networks, and easily spread malware to other devices..."

> "..The vulnerabilities were found in the Bluetooth implementations in Android, Microsoft, Linux and iOS versions pre-iOS 10. Armis reported the vulnerabilities to Google, Microsoft, and the Linux community. Google and Microsoft are releasing updates and patches on Tuesday, September 12. Others are preparing patches that are in various stages of being released.."

BlueBorne packages Bluetooth vulnerabilities in desktop Linux, Windows, MacOS, Android and iOS and allows the attack to spread silently across a network without anyone being aware or without anyone having to connect to anything. [In short BlueBorne is an extremely dangerous threat](https://youtu.be/LLNtZKpL0P8).

However the good news is if your a Linux desktop user; so long as you keep your system up-to -date including the kernel these security issues are rapidly fixed.

The real issue is old devices such as Android phones and IoT which can't be easily updated. The only mitigation is to turn Bluetooth off when your not using it.

This is also a good reason to considering switching to [LineageOS](https://lineageos.org/) perhaps if you have an old Android device, though this is outside the context of Linux on the desktop.

### Infected media

Don't just plug in ‘free’ USB sticks or ones that have bee conveniently accidentally ‘lost’ on a train or public place. You don’t know what people have put on them or if they have been deliberately left there to infect peoples machines. Your potentially dealing with highly organised and sophisticated criminals that will happily leave you a nice ‘present’ for access to your machine, and remember nothing will look broken, things will work perfectly and yet your machine may well be infected.

In 2005 [Sony was discovered to be deliberately selling audio CD’s with malware](https://en.wikipedia.org/wiki/Sony_BMG_copy_protection_rootkit_scandal) on to gain access to their customers machines and discover what they had installed. IT was only because of the diligence of security expert researcher Mark Russinovich (who’s now a CTO at Microsoft) that it was discovered. [Sony were prosecuted for this illegal activity.](http://news.bbc.co.uk/1/hi/technology/4456970.stm)

### [Viruses and Rootkit scanning tools](https://www.maketecheasier.com/scan-linux-for-viruses-and-rootkits/amp/)

[From the Linux Mint 'about us' site](https://linuxmint.com/about.php)

> It's safe and reliable. Thanks to a conservative approach to software updates, a unique Update Manager and the robustness of its Linux architecture, Linux Mint requires very little maintenance (no regressions, no antivirus, no anti-spyware...etc)


and from the [Ubuntu MATE FAQ site](https://ubuntu-mate.org/faq/)

> Can Ubuntu MATE get computer viruses and malware?

> Ubuntu MATE can get viruses and other infections… but it doesn’t. Rapid and timely updates ensure that there are very few, if any threats to Linux systems like Ubuntu MATE that persist in the wild. In reality, there have been very few “public” infections in the last 10 years that can affect Ubuntu MATE. They are no longer a threat to anyone installing or using a modern Linux distribution today. Ubuntu MATE is designed to make it difficult for viruses, root kits and other malware to be installed and run without conscious intervention by you, the user. Even if you do accidentally invite in an infection, chances are it’s designed to attack Windows and won’t do much, if any damage to Ubuntu MATE.

So basically desktop Linux is very secure by default. That said its always wise to know about viruses and rootkits tools on desktop Linux.

The Linux Foundation have produced some [advice on security tools to check for viruses and malware on Linux](https://www.linux.com/learn/intro-to-linux/2017/9/security-tools-check-viruses-and-malware-linux) though its aimed at professionals and server users not Linux desktop users.


**Viruses**

<a href="https://youtu.be/3HY62oA1R6E"><img src="https://i.ytimg.com/vi/3HY62oA1R6E/hqdefault.jpg?sqp=-oaymwEXCPYBEIoBSFryq4qpAwkIARUAAIhCGAE=&rs=AOn4CLCIvuPQHlhIasXKl-Q0FLiBtA1p1Q" width="300" alt="do I need antivirus on Linux"></a>

You may also wish to have a look at YouTuber and security engineer [Quidsup's overview on antivirus for Linux](https://youtu.be/3HY62oA1R6E). He points out that Linux users may indeed be easy targets for criminals as they don't use antivirus. But Quidsup also claims that any antivirus is typically less than 20% effective and suggests that whilst for business, using antivirus as its better than nothing, for home users its an 'optional extra', that if you keep all other areas secure is less of an issue.

However you still may wish to scan your machine (typically email directory) for Windows viruses. Whilst these won't effect a Linux system, that might be passed on to your Windows using friends and family via email for example.

The most popular free and open source Linux antivirus is ClamAV

Joe Collins has produced an [installation and guide to using ClamAV]()


<a href="https://youtu.be/4Ofj2hBlo3Q?t=3m18s"><img src="https://i.ytimg.com/vi/4Ofj2hBlo3Q/hqdefault.jpg?sqp=-oaymwEXCPYBEIoBSFryq4qpAwkIARUAAIhCGAE=&rs=AOn4CLCVnfFytuT-lmBWsyBaJGivVvyJUA" width="300" alt="antivirus for Linux"></a>

Note: 'the terminal' program is pre-installed, just search for 'terminal' like you would any other program or control and Alt and T keys at the same time ie CTRL+ALT+T and it should open up.

Joe uses the terminal to install and use ClamAV _which is actually much easier_ however since new users often feel a little lost with 'the terminal' to install the graphical version

* First install 'clamav-daemon' through the Linux Mint software manager.

* Next install [ClamTk](https://dave-theunsub.github.io/clamtk/) which is [CalmAV](https://www.clamav.net/) under the hood but with a nice [GUI.](https://en.wikipedia.org/wiki/Graphical_user_interface)

Hopefully if you start up ClamTk you will be able to set the settings and scan your folders for viruses for example the .thunderbird email folder.

<br>
<br>

**Rootkits**

--- PLEASE NOTE --- 
Linux for the desktop is usually very secure by default. And discussing rootkits is more advanced than 'new user' level, so you may wish to leave this until you are more comfortable with Linux as a whole. However I'm including it for the sake of completeness in discussing security and for a point of reference. 

[A rootkit is a](https://en.wikipedia.org/wiki/Rootkit)
> collection of computer software, typically malicious, designed to enable access to a computer or areas of its software that would not otherwise be allowed (for example, to an unauthorized user) and often masks its existence or the existence of other software.

Now the reality is that the average desktop Linux users is unlikely to come across too many of virus and rootkit issues. 

The two main rootkit scanning tools for Linux are:

* [chkrootkit](http://www.chkrootkit.org/faq/)

* [Rootkit Hunter](http://rootkit.nl/projects/rootkit_hunter.html)

There dosn't seem to me a simple GUI for them so the only way to use them is through the terminal.

**To install chkrootkit**

Open up the terminal program (CTRL+ALT+T)

Click inside the terminal and next to the $ sign type
   sudo apt-get install chkrootkit

answer yes to any questions

when its finished enter
    sudo chkrootkit

**RKHunter**

You may also wish to try RKHunter. This is a [video demonstrating how to install and use RKHunter](https://youtu.be/M6BVhgxyuSU)

--REMINDER--
As stated previously this is note on rootkits is just for reference; fix the other security issues first!

-----

### Drive-by-attack

<img src="http://www.leulier.fr/wp-content/uploads/2016/04/adblock-adblockplus-ublock-origin.png" width="300" alt="install blockers">

<br>

<img src="https://www.eff.org/sites/all/themes/badger/badger-stroke.png" width="150" alt="install blockers">

Basically web page is deliberately designed with an attacking technique, an image with malware built in, some 'social engineered' method or other which gets your machine to download some malicious code.

1) Install ad and spy blockers into your web browsers including for example

  * U-block Origin

  * Privacy badger

  * ad-blocker Ultimate

2) Don't install flash, its dated technology and creates a lot of security problems

3) Consider using the 'Brave' web browser which claims to block all ads (except its own)

----

## Privacy awareness

Regardless of security attacks, we may expose ourselves inadvertently and compromise our privacy. Whilst there is no simple fix, there are a couple of simple approaches that may help.

* Limit and control search engine exposure 
* Use a VPN

<br>
<br>


**DuckDuckGo**

<img src="https://images.duckduckgo.com/iu/?u=https%3A%2F%2Fupload.wikimedia.org%2Fwikipedia%2Fcommons%2Fthumb%2F1%2F11%2FDuckDuckGo_logo_and_wordmark_%25282014-present%2529.svg%2F1200px-DuckDuckGo_logo_and_wordmark_%25282014-present%2529.svg.png&f=1" width="200" alt="the DuckDuckGo search engine">


Google is dominant as a search engine. However it is not the only one and there are some whose unique selling point is their maintaining your privacy. [DuckDuckGo](https://duckduckgo.com/) is such as search engine.

They claim that **they don't**

* store your personal info.
* follow you around with ads.
* track you. Ever.

<br>
<br>

**Firefox**
This browser is a popular choice for Linux users. They have both a [privacy policy](https://www.mozilla.org/en-US/privacy/) and a [privacy notice](https://www.mozilla.org/en-US/privacy/firefox/)

Interaction data: Firefox sends data about your interactions with Firefox to us (such as number of open tabs and windows; number of webpages visited; number and type of installed Firefox Add-ons; and session length) and Firefox features offered by Mozilla or our partners (such as interaction with Firefox search features and search partner referrals).

Technical data: Firefox sends data about your Firefox version and language; device operating system and hardware configuration; memory, basic information about crashes and errors; outcome of automated processes like updates, safebrowsing, and activation to us. When Firefox sends data to us, your IP address is temporarily collected as part of our server logs.

but [you can opt-out of this data collection](https://support.mozilla.org/en-US/kb/share-telemetry-data-mozilla-help-improve-firefox?redirectlocale=en-US&redirectslug=send-performance-data-improve-firefox)


<br>
<br>

**[Falkon](https://qupzilla.com/home)**

(old name: Quipzilla)

<a href="https://qupzilla.com/"><img src="https://qupzilla.com/images/computer-laptop-qupzilla.png" width="200" alt="falkon browser"><a/>

This is a light-weight browser based on Googles browser engine which is open source. The ["project has been originally started only for educational purposes. But from its start, QupZilla has grown into a feature-rich browser."](https://qupzilla.com/about)

The project has recently officially been accepted as a KDE project, meaning it will get some project management support.

Its main feature is perhaps its integrated ad-block, which should improve your security.

> are you bored of websites full of advertisements? Are they eating your bandwidth and time? The only thing you need with QupZilla is to update EasyList or maybe add your own rules and start browsing ad free.

<br>
<br>

**Opera**

<a href="http://www.opera.com/"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/2000px-Opera_browser_logo_2013_vector.svg.png" width="160" alt="opera browser"><a/>

The [Opera browser](http://www.opera.com/) isn't open source which means its impossible to practically and legally assess its security and privacy independently. Also in 2016 it was [sold to Chinese software company Qihoo](https://www.cnet.com/news/opera-to-be-sold-to-chinese-consortium-for-1-2-billion/#ftag=CAD590a51e) and Qihoo itself is reported to have a [questionable reputation](https://www.computerworld.com/article/2917384/malware-vulnerabilities/antivirus-test-labs-call-out-chinese-security-company-as-cheat.html). However it has satisfied many users over the years. 

Opera's main selling points

> ...**a built-in ad blocker**, battery saver and **free VPN**

These are both excellent helps when looking for more privacy.

The VPN ([Virtual Private Network](https://simple.wikipedia.org/wiki/Virtual_private_network)) makes it look like your computer is in another location. An article from Lifewire discusses  ["10 Reasons to Use a VPN for Private Web Browsing"](https://www.lifewire.com/reasons-to-use-a-vpn-for-private-web-browsing-2483583) for example:

* Use public or hotel Wi-Fi in confidence
* Watch home-Specific broadcasts while you are travelling
* Avoid reprisals and traceback because of your market research

[tomsguide review of Opera's VPN](https://www.tomsguide.com/us/opera-vpn,review-4496.html) concluded that

> "We can't argue with the price of either the desktop or mobile Opera VPN services. But the desktop-browser VPN service shouldn't be used for truly sensitive matters, as its security is no stronger than that of an HTTPS web link. We like the Opera VPN mobile apps, but desktop users will want to consider a paid alternative, such as Private Internet Access."

> "However as with all VPN's remember the provider of the VPN service will know what sites your going to another personal data, so as always be careful."

<br>
<br>

**Tor browser**

For the REALLY privacy paranoid then use the [Tor browser](https://www.torproject.org/projects/torbrowser.html.en)

<a href="https://www.torproject.org/projects/torbrowser.html.en" ><img src="https://images.duckduckgo.com/iu/?u=http%3A%2F%2Flibertarianation.org%2Fwp-content%2Fuploads%2F2013%2F10%2Ftor_browser_logo__no_trans_background__by_j_bob-d5gjsad.png&f=1" width="200" alt="the Tor web browser"><a/>

<!--   https://www.torproject.org/images/tor-logo.jpg  -->

> The Tor software protects you by bouncing your communications around a distributed network of relays run by volunteers all around the world: it prevents somebody watching your Internet connection from learning what sites you visit, it prevents the sites you visit from learning your physical location, and it lets you access sites which are blocked.

------

## System Cleaning Tools

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/2c/Broom_icon.svg/200px-Broom_icon.svg.png" width="200" alt="system cleaning picture">

How to clean Your System and Free Disk Space
There are a number of tools but a popular 

1) Stacer

[“an all-in-one system utility. It lets you monitor system resource usage, clear app caches and leftover config files, uninstall apps you no longer need, stop and start system processes, and more.”](http://www.omgubuntu.co.uk/2017/03/stacer-ubuntu-system-cleaner-update) Joe Sneddon of OMGUbuntu

http://www.omgubuntu.co.uk/wp-content/uploads/2017/03/stacer-system-cleaning-app.jpg

http://www.omgubuntu.co.uk/wp-content/uploads/2017/03/stacer-106-system-cleaner.png


2) [BleachBit](https://www.bleachbit.org/) 
“...deletes unnecessary files to free valuable disk space, maintain privacy, and remove junk. it removes cache, internet history, temporary files, cookies, and broken shortcuts….wipes free disk space (to hide previously deleted files for privacy and to improve compression of images), vacuums Firefox databases (to improve performance without deleting data), and securely shreds arbitrary files.”

However if you are a new user to Linux, leave this tool alone until you are far more comfortable with Linux because its very powerful and some suggest a little dangerous for new Linux users to use.

YouTuber [Joe Collins uses BleachBit](https://youtu.be/OCAjv6DCJBQ?t=11m57s) ad has demonstrated the fundamentals.

[“...great tool, learn how to use it, be careful with it !”](https://youtu.be/OCAjv6DCJBQ?t=15m27s)

It’s available from your Linux Mint or Ubuntu MATE software repository, just download from your software manager as per normal.


3) Ubuntu Cleaner

Joe Sneddon has also written an excellent article on [Ubuntu cleaner](http://www.omgubuntu.co.uk/2016/12/free-space-ubuntu-cleaner-janitor-app)

Basically Ubuntu cleaner is considered to be a more ‘user friendly’ version of BleachBit.

Ubuntu Cleaner lets you remove:

 * App caches (including most major browsers)
 * Apt cache
 * Thumbnail cache
 * Old kernels

Joe reported in December 2016 that its been tested on Ubuntu 14.04 LTS and 16.04 (LTS) so it should work well with Linux Mint 18.2 Sonya and Ubuntu MATE 16.04.3 LTS (Xenial).

However [judging by the GitHub repository](https://github.com/gerardpuig/ubuntu-cleaner) there doesn't seem to be much development on the application at the moment so you might want to explore the other options first.

Finally remember no tool is perfect open source or otherwise, just ask Hilary ;)

------

## Physical Security

<img src="https://camo.githubusercontent.com/680940c2189aa0faf3db1a950ce40206027a7dd2/687474703a2f2f616b362e706963646e2e6e65742f7368757474657273746f636b2f766964656f732f343731373930342f7468756d622f322e6a7067" width="400" alt="man stealing a computer">

<br>
<br>

* How easy is it to steal your machine?
* Are any tools (eg screwdriver) kept near your machine that could be used to remove your machine?
* Would physical case locks such as the [Kensington locking kits](https://www.kensington.com/en/gb/v/7330/1892/desktop-peripherals-locking-kits-custom-master-access) or a lock-down plate system be helpful?
* Would an alarm system be helpful?
* Can you use a webcam to record the room and potential criminals?
* Would you consider installing tracking software?


## Social Engineering attacks
Making someone do something that seems normal and plausible, that is in fact a criminal sting to steal your passwords and private data.

![social engineering attack technique](https://tr1.cbsistatic.com/hub/i/2015/06/03/92c264e0-098d-11e5-940f-14feb5cc3d2a/r00220020530hin01_03.gif)

There are many cyber scams, just have a look at the videos on [getsafeonline](https://www.getsafeonline.org/video/)

Take [the Fraud Defence Test](https://frauddefencetest.com/ ). The test, developed by City of London Police and built with funding from the Home Office’s Police Innovation Fund, takes just a couple of minutes and is designed to help you understand how you could become a victim of fraud in relation to your circumstances and knowledge of fraud. 

Popular ones include [Vishing scams](https://player.vimeo.com/video/98717583?title=0&byline=0&portrait=0) where bogus fake calls from a bank or police or other authority will cause you to react.

Likewise [computer Support Scams](https://player.vimeo.com/video/98717584?title=0&byline=0&portrait=0) where criminals will pose as being from a telephone supplier or computer company like Microsoft and give you 'free' advice. Again you may feel emotional urged to react and follow instructions.

<a href="https://youtu.be/Lk32qxiHK0M"><img src="https://i.ytimg.com/vi/Lk32qxiHK0M/hqdefault.jpg" width="400" alt="scamming attack using phone"></a>

**Play video an listen to a typical Wi-Fi router social engineering attack**

A scam caller trying to break into my Wi-Fi using social engineering techniques. He claimed to be from the UK's BT on 0121 835 5932 . Be careful folks! These fraudsters 'spoof' the number they're calling from so if you dial 1471 you might see a fictitious number that masks the real destination. They may also offer you a call-back number to confirm the legitimacy of their call. [BT Scams](https://btplc.com/Inclusion/ProductsAndServices/Scams/index.htm) have several tips of which two are:-

Don’t make it easy for fraudsters, be wary who you give your personal information to and how be careful what you say about yourself on social media set your privacy settings keep your media profiles, such as Facebook and LinkedIn to a minimum (your name) and don’t post your address or date of birth be very cautious about giving out personal information on the phone to people you don’t know make sure nobody can look over your shoulder when banking, shopping or doing online transactions. 

Be suspicious of unsolicited phone calls or emails Fraudsters are increasingly targeting people over the telephone, posing as bank staff, police officers and other officials including BT employees to extract personal and financial information. 

Often the fraudster will claim there has been fraud on your account and that you need to take action. Your bank, the police or BT will never: ask for your 4-digit card PIN or your online banking password ask you to transfer money to a new account for fraud reasons ask for your payment card details over email or Live Chat send someone to your home to collect your cash, PIN, payment card or cheque book if you are a victim of fraud 


[An example of how bad it can be from Mobile PC Rescue](http://www.mobilepcrescue.co.uk/new-scam-from-people-pretending-to-be-from-b-t-etc/) "My customer was asked to fill in an ONLINE form that asked for name/address/phone number etc and then Payment details, yes, they wanted paying of course, and the SMALL fee as the scumbag put it was just £100 – so they steal all your bank details, passwords etc then they want you to pay for the privilege! The phone number used was 01763242594 and 01763242595 ..... BT, VIRGIN, Microsoft etc will NEVER phone you to tell you your computer has a virus or is running slow! Simply HANG UP! Do not be a statistic that funds terrorism and global hacking networks that use YOUR hard earned cash for criminal/war activity." 

Report any attempted scamming in the UK to [Action Fraud](https://www.actionfraud.police.uk/report_fraud) or phone 0300 123 2040


Another favourite is a [public Wi-Fi sting](https://www.getsafeonline.org/video/), where when you believe your logging into a social media site like Facebook your in fact logging into a fake copy of Facebook, so your private account details are then accessible and that gives the criminals a way in to other accounts too.

Other scams may be from fake charities again creating an emotional response to get you off balance and reacting the way they want you to react. 

Golden rules: 

1 A bank, respectable business or government authority will ever contact you via a telephone call or email

2 Ask yourself what would happen if you were to loose your mobile or laptop? The doomsday approach

-----

# The doomsday approach: If 'everything' were lost what then?

![panicking when loosing computer](https://cdn.pixabay.com/photo/2016/05/15/12/05/panic-1393619_960_720.png)

You may follow all the advice, but the best defences is to assume the 'enemy' get there hands on your computer, hard disks, passwords etc. What will you do next? Do you have this plan of action written down. Has this plan of action been tested? 

This is a bit like taking precautions against a fire, but then assuming that somehow a fire takes place and you need an exit strategy. This is your emergency plan B !

The advice is

1) backups
2) backups
3) backups
4) have very hard passwords
5) Ensure your master passwords are safe even if your machine is stolen
6) Try to stop your machine being physically stolen in the first place
7) Have a way of helping the police find your machine, tracker, webcam etc

------

# Reporting Cyber Crime

There are many national Police agencies around the world for reporting cyber crime to depending on your location:
(Please issue a push request if you wish to add to the list)

[Europol](https://www.europol.europa.eu/report-a-crime/report-cybercrime-online)


<a href="https://www.europol.europa.eu/report-a-crime/report-cybercrime-online"><img src="https://upload.wikimedia.org/wikipedia/en/thumb/a/a6/EUROPOL_logo.svg/1280px-EUROPOL_logo.svg.png" width="400" alt="Europol link to report cyber crime"></a>


> “If you have fallen victim to cybercrime, click on one of the links below to be redirected to the reporting website of your country. Reporting mechanisms vary from one country to another. In Member States which do not have a dedicated online option in place, you are advised to go to your local police station to lodge a complaint.”

Austria 
email against-cybercrime@bmi.gv.at 

[Germany](http://www.polizei.de/)

[Poland](http://www.policja.pl/pol/zwalczaj-cyberprzestep/83643,Zwalczaj-cyberprzestepczosc.html)

[Belgium](http://www.policelocale.be/zones)

[Greece](http://www.astynomia.gr/index.php?option=ozo_content&perform=view&id=8194&Itemid=378&lang=)

[Portugal](http://www.pj.pt/)

[Bulgaria](http://www.cybercrime.bg/bg)

[Hungary](http://www.police.hu/ugyintezes)

[Romania](https://www.efrauda.ro/formular.do?idPage=2209)

[Croatia](http://www.mup.hr/)

[Ireland](http://garda.ie/Controller.aspx?Page=3430&Lang=1)

[Spain](http://www.policia.es/denunweb/denuncias.html)

[Cyprus](https://cybercrime.police.gov.cy/police/CyberCrime.nsf/subscribe_gr/subscribe_gr?OpenForm)

[Italy](http://www.commissariatodips.it/)

[Slovakia](http://www.minv.sk/?kontakty-prezidia-policajneho-zboru)

[Czech Republic](http://www.policie.cz/)

Latvia
email kanc@vp.gov.lv

[Slovenia](http://www.policija.si/)

[Denmark](https://www.politi.dk/da/servicemenu/forside/)

[Lithuania](https://www.epolicija.lt/home)

[Sweden](https://polisen.se/)

Estonia
email cybercrime@politsei.ee

[Luxembourg](http://www.police.public.lu/fr/commissariat-virtuel/index.html)

[United Kingdom](https://www.actionfraud.police.uk/)

<a href="https://www.actionfraud.police.uk/"><img src="http://www.actionfraud.police.uk/sites/default/files/Action-Fraud-tablet.jpg" width="400" alt="Action Fraud is the UK’s national fraud and cyber crime reporting centre. We provide a central point of contact for information about fraud and cyber crime"></a>

[Finland](http://www.interieur.gouv.fr/Contact/Contacter-une-brigade-de-gendarmerie-ou-un-commissariat-de-police)

[Malta](http://www.pulizija.gov.mt/opres/)

[France](http://www.interieur.gouv.fr/Contact/Contacter-une-brigade-de-gendarmerie-ou-un-commissariat-de-police)

[The Netherlands](https://www.politie.nl/contact?)

#### Non-European

[USA](https://www.justice.gov/criminal-ccips/reporting-computer-internet-related-or-intellectual-property-crime)

<a href="https://www.justice.gov/criminal-ccips/reporting-computer-internet-related-or-intellectual-property-crime"><img src="https://www.justice.gov/images/seal.jpg" width="400" alt="USA department of justice advice on reporting cyber crime"></a>


> “Internet-related crime, like any other crime, should be reported to appropriate law enforcement investigative authorities at the local, state, federal, or international levels, depending on the scope of the crime. Citizens who are aware of federal crimes should report them to local offices of federal law enforcement.”


[Australia](https://www.acorn.gov.au/)

<a href="https://www.acorn.gov.au/"><img src="https://www.police.sa.gov.au/__data/assets/image/0004/58765/ACORN-logo.jpg" width="400" alt="The Australian Cybercrime Online Reporting Network"></a>



> "The Australian Cybercrime Online Reporting Network (ACORN) is a national policing initiative of the Commonwealth, State and Territory governments. It is a national online system that allows the public to securely report instances of cybercrime. It will also provide advice to help people recognise and avoid common types of cybercrime."


[Canada](https://www.publicsafety.gc.ca/cnt/ntnl-scrt/cbr-scrt/rprt-en.aspx)








