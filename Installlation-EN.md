# Steps to install the chroot environment
These install steps can be applied to WD MyBookLive and WD MyCloud devices.
## Enable SSH access
In order to install chroot you need an ssh access to your device. To enable this, open WEB-UI, login with owner's password. Then, go to `http://mybooklive/UI/ssh` page (or `http://wdmycloud.local/` -> Settings -> Network) and enable *SSH access*.
## Connect to your device with SSH
Windows: You can use any SSH client to connect to your device, such as [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html). In the field `Host Name (or IP address)` input your device's hostname or ip (default for MyBook - `mybooklive`, for MyCloud - `wdmycloud`). Click Open. 

_If you wish to save the profile for easy use, type_ NAS _in the_ Saved Sessions _field, and hit_ Save _. If you prefix the hostname with `root@` (ie `root@mybooklive`), you won't have to type it in every time_

Linux/OS X: You can simply open a terminal and use the ssh command. Type `ssh mybootlive` or `ssh wdmycloud`.

At the login screen: The username is `root` and the password is `welc0me` (0 is a number). _Rather than asterisks, the password input will simply not be displayed._

If it worked, you'll see something like `MyBookLive:~#` or `WDMyCloud:~#`.
## Download and execute chroot install script.
Run the following commands in the SSH window:
```
wget --no-check-certificate https://github.com/MyBookLive/chroot/raw/master/install.sh
sh ./install.sh
```
_Hint: You can copy-paste in PuTTY window by pressing [Ctrl]-[Ins] and [Shift]-[Ins] accordingly. Assuming default settings, you can also select text to copy it and right click in the window to paste it._

Installation of Debian Jessie base system will begin. This operation can take 20-40 minutes depending on NAS load and your internet bandwidth. After the chroot install is done, you will be presented with the options to install [miniDLNA](http://sourceforge.net/projects/minidlna/) media server and [Transmission](http://www.transmissionbt.com/) torrent client. Then, you can optionally run installed services without reboot.

## What's next?
Most users don't need much more than a new DLNA server and a torrent client. If you don't want to investigate the details of chroot environment, you can simply stop at this step. Both DLNA and torrent client will start when the NAS boots and will close gracefully when the NAS runs its shutdown and reboot processes. To exit the ssh console, simply enter `exit` or `logout`, or hit [Ctrl]-[D].
But if you want to add more functionality to your NAS, you should read more about Debian Wheezy [here](https://github.com/MyBookLive/chroot/wiki/Using)(ru)