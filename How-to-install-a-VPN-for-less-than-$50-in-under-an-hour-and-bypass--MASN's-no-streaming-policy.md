# Greedy Petey

Every MLB team allows for you to stream their games from mobile devices except two.  Guess which ones?  Hint:  The network is owned and controlled by that Castro loving asshole named Angelos.  The rest of MLB teams allows you to stream games if you can prove you subscribe to cable in their respective broadcast system.  This is done by logging into their streaming program with your cable account.  You might be already saying, _Hey, I can view MASN from my cable company's app, why am I reading this?_  Even if your cable provider has a mobile streaming application, they block access to certain channels unless your device is on the same network as your cable box.  Unless you never leave your house, God-fearing Nationals fans are shit-out-of-luck.  

_Except_ if you have a VPN, which allows you to connect to your home network -- as if you have never left home.  Note this does not work for Oriole's games because they suck and we hate them. 

Fortunately, there is a work around.  Setup a VPN.  This requires moderate computer skills and should take about an hour to setup, not counting the time waiting to generate security certificates.  You need a desktop computer (I'm writing this assuming you use windows, but any OS works, you just need to find the utilities for that OS) a bit of patience and a cheap single-board-computer.  Your bandwidth speed on your ISP needs to be at least 5MB for upload speeds.  Most broadband ISPs have this.  Note, some of you may have a Rasberry Pi lying around and might be tempted to use this.  **STOP**.  Raspberry Pi units have their Ethernet go through the on board USB, so I don't recommend them as they will be too slow to stream well.  Instead, I suggest using an odroid.  You can purchase one from [here](http://www.hardkernel.com/main/shop/good_list.php?lang=en) (you may need to scroll down to see the C1 option).  You will need:

* Odroid C1+ (or greater, but this works perfectly, so why spend more?)
* Power supply (USB or AC)
* 8GB microSD or higher.  You can also get an EEMC card, which is much faster to load the OS.  If you get one, don't forget to purchase the microSD adapter as well.  If you go the EEMC route, you will also need a USB-microSD reader that works with an EEMC card.  [Transcend](https://www.amazon.com/dp/B009D79VH4/ref=cm_sw_r_cp_tai_FbeDzbW59Y8A4) makes one.
* Case (optional, but for $5, why not?)

When you get your odroid unit, the first thing you should do is take a backup image of your SD card.  I suggest [USB Image Tool](http://www.alexpage.de/usb-image-tool/) which will both create and restore an `img` file to your microSD/EEMC.

You will also need a program to "remote" into your odroid unit.  [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) works well.  I **strongly recommend** using your router's **RESERVED IP** feature (it may be called something else) which uses the odroid's MAC address to identify it and always assign the same IP address to your odroid.  Please read this [lifehacker](http://lifehacker.com/5822605/how-to-set-up-dhcp-reservations-so-you-never-have-to-check-an-ip-address-again) article for more information.  For the purpose of this guide, I'm going to assume you use MAC address filtering and the IP address of your router is `172.16.0.1` and the assigned IP address to your odroid is `172.16.0.75`, so please change these values to match the IP addresses of your router and odroid where necessary.


**N.B.** Before you to ahead and buy anything, make sure your cable company has an app that lets you watch live programming.  I tested this VPN setup with Comcast's *Xfinity Stream* app.

In case you are wondering -- yes, this is perfectly legal.  You paid for your cable subscription, you have a right to view the content *anywhere* you wish.  What is illegal is to watch [MLB Streams](https://www.reddit.com/r/MLBStreams/), so don't watch them (cough cough).


#### Prepare your Odroid device

Use PuTTY or some other SSH terminal program to login to your odroid.  The username/password is odroid/odroid.  After logging in, get yourself root access by typing:

    su

The password is once again `odroid`.  You will need to take root access each time after you log in.

You should change your password now.

	sudo -i
	passwd

Note: When using the `nano` text editor, use the <CTRL> keys to save and edit.  For example, you can press `<ctrl>-x` to quit the program, whereupon you will be given the option of saving any changes you may have made. 

First install curl.  This program is needed to help install other programs.

	apt-get install curl

#### Install a DDNS client (optional)

Since your ISP probably gives you a dynamic IP address, you need to get a Dynamic DNS (DDNS) address.  Most modern routers have such a feature built into them so you can use an address, such as `greedypetey.hopto.org` to find the public WAN IP address of your router.  There are several free DDNS services out there.  A good one is [dynu.com](https://dynu.com/).  Sign up for a free account and create a DDNS entry by going [here](https://www.dynu.com/en-US/ControlPanel/DDNS). Either enter the credentials into your router or install a DDNS client updater by typing:

	apt-get install ddclient

When the GUI comes up, scroll down to `other` and keep pressing <ENTER> until you get back to the command prompt.  Then open the ddclient config file by typing:

	nano /etc/ddclient.conf

And enter the following information (replacing the values with your credentials)

	# ddclient configuration for Dynu
	# /etc/ddclient.conf
	daemon=60                                                # Check every 60 seconds.
	syslog=yes                                               # Log update msgs to syslog.
	mail=root                                                # Mail all msgs to root.
	mail-failure=root                                        # Mail failed update msgs to root.
	pid=/var/run/ddclient.pid                                # Record PID in file.                                      
	use=web, web=checkip.dynu.com/, web-skip='IP Address'    # Get ip from server.
	server=api.dynu.com                                      # IP update server.
	protocol=dyndns2                        
	login=<username>                                         # Your username.
	password=<password>                                      # Password or MD5 of password.
	<yourddnsname.myddns.rocks>                              # List one or more hostnames one on each line.

Now edit the client configuration file so it updates every 300 seconds (you can change this to whatever you want, but don't make it smaller than 5 minutes or your account might get suspended).

    nano /etc/default/ddclient

and replace entire file with

	run_ipup="false"
	run_daemon="true"
	daemon_interval="300"

At this point, it is a good idea to power cycle your device.  You can also issue `shutdown -r -t 00` to reboot the odroid.  After 300 seconds, you should see that [your DDNS entry](https://www.dynu.com/en-US/ControlPanel/DDNS) now points to your WAN IP address.  ddclient looks at your cache to determine if it needs to update the DDNS address.  So it won't update your external address unless it sees a change to your WAN address in the cache.  If you want to manually update, use `ddclient -force`.

#### DDNS Using Google Domains

I personally use Google Domains (which requires paying for a domain) and use `cron` to update my domains using a script.  You can manually set an ip by pasting the following in a browser, using your values.  Note, the username and password is NOT your google login, but the values for your Google DNS API.

    https://username:password@domains.google.com/nic/update?hostname=example.com&myip=1.2.3.4

First create a script to update your DNS entries.

    nano /usr/local/bin/ggdns.sh

and add your DNS entries. Note, your username/password combo is different for each entry.

    curl -d '' https://user:pass@domains.google.com/nic/update?hostname=example.com
    curl -d '' https://user:pass@domains.google.com/nic/update?hostname=foobar.example.com

Save the file, then change the permissions of the script so it can execute:

    chmod +x /usr/local/bin/ggdns/sh

Next add an entry so this file will be scheduled to run:

    crontab -e

and enter the following, which will schedule the script to run every 5 minutes.

    */5 * * * * /usr/local/bin/gddns.sh

  
#### Install Pihole (optional)

Pihole is only needed if you wish to use it for DNS resolution.  This allows you to give names to devices in your network and access them via this name over the VPN.  Pihole will also act as an ad-blocker.  In a later step you will point your router to use this VPN box as a DNS service.  Pihole will intercept any requests made to advertising sites, blocking the ads they want to show you.  You can disable this feature using the Pihole Web-UI if you want however it works nicely, so why don't you give it a shot?  You might be blocking MASN advertising and stopping Angelos from putting another nickel in his filthy pocket.

If all you care about is getting a VPN running to trick your cable provider thinking you are "in home", you can skip this step.

	curl -sSL https://install.pi-hole.net | bash

Follow the default prompts until you get to the part about setting the `Upstream DNS Provider`.  Select `Custom` and enter the following:

    172.16.0.75, 8.8.4.4
    
Follow the default prompts until you get to `Select Protocols` and disable Ipv6 (use the up/down arrows and press space to toggle).

Select the rest of the default prompts and let the install continue EXCEPT for the static IP option.  If you don't want to assign the odroid a static IP (if you prefer to let your router assign IP addresses), then press <TAB> until you get to no.  Regardless of whether or not you use a static IP, just press <ENTER> at the rest of the prompts to continue the install.  When the Pihole UI finishes, and you are returned to the command prompt, enter the following to set a password for Pihole's web-ui.

    pihole -a -p <password>

You can access the Web UI for Pihole by browsing to http://172.16.0.75/admin

Edit your `hosts` file and add any static IP address you wish for Pihole to resolve.

    nano /etc/hosts
    
And enter them in like:

    172.16.0.6 MyComputer
    172.16.0.9 Lights
    172.16.0.6 lights.example.com
    172.16.0.75 VPNBox

Reboot your system and log back in.

Flush your dns cachce.  Do so by issuing:
    
    pihole -g
    
Now visit the WebUI by browsing to http://172.16.0.75/admin and press `Login` on the menu.  Press `Settings` And scroll down To the bottom of the screen and click `+` next to `Advanced DNS Settings`.  Make sure `never forward non-FQDNs`, `never forward reverse lookups for private IP ranges`, and `Use DNSSEC` are all unchecked.  Also make sure the radio-box item `Listen on all interfaces, but allow only queries from devices that are at most one hop away (local devices)` is selected.  Press `Save` and back go back to the terminal and flush your cache and reboot:

    sudo pihole -g && sudo shutdown -r -t 00

Afterwards, browse to http://pi.hole/admin login, navigate to settings, DNS settings, advanced DNS settngs and uncheck FQDN checkboxes

# Install PiVPN

PiVPN is a front end interface to setup and manages OpenVPN.

	curl -L https://install.pivpn.io | bash

Follow the default prompts.  The system will take a while to generate some security certificates.  This can take anywhere from 5-30 minutes.  Be patient.  Once it finishes, you will be prompted to use a Public IP or DNS entry.  Select DNS (use the up/down arrows and space to toggle) and enter the name for your DDNS entry, e.g. `greedypetey.hopto.org`.

Follow the defaults until you get to the DNS provider.  If you installed `Pihole` earlier, select Custom and enter `172.16.0.75,8.8.4.4`, otherwise just select `Google` and follow the prompts.  Either use the prompt to reboot, or cycle the power to manually reboot.

You will need some way of getting your OpenVPN certificates off of your system.  The easiest way to do this is to mail them from the command prompt.  If you don't already have a Gmail account, set one up.  You may wish to setup a new one just for mailing certificates.

# Mail a copy of your certificate to yourself

You need a way to get your client certificates off your VPN device.  You could setup a FTP or other type of server, but why go through the hassle?  Just email them to yourself.

Install ssmtp

	apt-get install ssmtp

Install mpack

	apt-get install mpack

Create mail configuration file

	nano /etc/ssmtp/ssmtp.conf

Add these lines (changing `username` and `password` to their appropriate values)

	root=username@gmail.com
	mailhub=smtp.gmail.com:587
	rewriteDomain=gmail.com
	AuthUser=username@gmail.com
	AuthPass=<password>
	FromLineOverride=YES
	UseSTARTTLS=YES

Configure your Gmail account to [allow less secure apps](https://support.google.com/accounts/answer/6010255?hl=en) to access your account.

Creating a VPN Client certificate.

Now create a security certificate.  Create as many as you like, though your performance will suffer as the number of connections increase.  You can always revoke them later. See [PiVPN](http://www.pivpn.io/) for detailed instructions.

Create a client certificate.

    pivpn add nopass

When it asks for a name for your client certificate, give it one, e.g. `AngelosSucks`.

Now issue the following command (replace the value with your email address and the name of your cert)

    mpack -s subject /home/odroid/ovpns/AngelosSucks.ovpn mail@example.com

# Configure your router
Configure port forwarding on your router to forward port 1194 (UDP) to the IP address of your odroid.  If you setup `Pihole` change your router's DNS settings to point to the IP address of your odroid.  It may look something like this.  Note the second line, which points to Google's DNS server

    172.168.0.75
    8.8.4.4

# Setup your Client to use OpenVPN

The process for installing an OpenVPN certificate varies upon the device.  You can use it on many different systems:  Windows, Android, iOS, Mac, etc.  If there is an OpenVPN client program available for your device, you can use your certificate to connect to the VPN.  Below are instructions for setting up OpenVPN on an iPhone which runs iOS.

On your iPhone, install OpenVPN from the app store.  Go to your email and find the certificate you emailed from the odroid box.  Click on `AngelosSucks.ovpn`.  Use the "send to" feature (the rectangle with the arrow pointing up) and scroll over to "Copy to OpenVPN".  If you don't see "Copy to OpenVPN", scroll over to "more" and make sure OpenVPN is listed as an activity.  If it isn't, click the slider to add it to your activities.  Once you press "Copy To OpenVPN" you press the green `+` key to add this certificate to your iPad.

You are almost ready to use go.  First, check to see what is the address of your WAN IP.  From a computer that is connected to your home network, check to see what is your [WAN IP](https://www.google.com/#q=my+ip) address and jot this value down.  You should also verify that your DDNS address is updated and matches this WAN IP.  If you are using dynu.com browse to [their control panel](https://www.dynu.com/en-US/ControlPanel/DDNS) to see what your DDNS address is pointing too.    

Note: OpenVPN won't make a connection with a device on the same network as the VPN box.  You can't join a network you are already on!


Make sure your iPhone is connected to your home LAN, then open the TV app for your cable provider on the iPhone.  For Comcast, it's called `Xfinity Stream`.  Log in and browse channels and find MASN.  Unless there is a baseball game you will probably see ESPN News or a rodeo.  Yay.

Now disconnect from your home network.  The easiest way to do this is to turn off Wifi on the phone.  Now check your [WAN IP address](https://www.google.com/#q=my+ip) on the phone.  It should be different than your home WAN IP.  Go back to the Xfinity Stream app and you will see that you can't watch MASN because you aren't on your home network.  Well let's fix that. Open `settings` and you should now see a new entry called `VPN`.  Click on the slider to connect.  Wait a few seconds, and you should see a message reading `VPN Connecting...` and it should go back to read `VPN` indicating it is connected.  

Now check your [WAN IP address](https://www.google.com/#q=my+ip).  It should be the same value as you got when you examined the value from inside your LAN.  Congratulations, you are now connected to your home network via the VPN.

Now go back to Xfinity Stream and browse to MASN.  It works!  Because the VPN connects you to your home network, you have just bypassed your cable providers out-of-home viewing restrictions. Enjoy streaming the Nationals anywhere you go. 

Don't forget to give Greedy Petey the finger every time you use it.

## Finally, update your OS (optional, but a good idea)

        sudo apt-get update && time sudo apt-get dist-upgrade

And press "Y" to any confirmation prompts.  You also may be presented with an install UI.  Press <TAB> until OK is highlighted and press <ENTER>. This upgrade may take a while.

## Support

If you have a problem, you can open an issue [here](https://github.com/FutureTense/greedeypetey/issues).  I might even read it.