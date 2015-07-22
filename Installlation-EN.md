# Steps to install the chroot environment
These install steps can be applied to WD MyBookLive and WD MyCloud devices.
## Enable SSH access
In order to install chroot you need an ssh access to your device. To enable this, open WEB-UI, login with owner's password. Then, go to `http://mybooklive/UI/ssh` page and check/enable the 'SSH access' item.
## Open SSH session to your device
You can use any SSH client to connect to your device, such as [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html).  
In the field `Host Name (or IP address)` input your device's hostname or ip (default for MyBook - `mybooklive`, for MyCloud - `mycloud`). Click Open button. On logon screen: username - `root`, password - `welc0me` (0 is a digit). _The password would be entered without echoing, don't be afraid._  
If everything was fine, you'll see something like:  
```
MyBookLive:~#
```
## Download and execute chroot install script.
Execute in ssh console window following commands:
```
wget --no-check-certificate https://github.com/MyBookLive/chroot/raw/master/install.sh
sh ./install.sh
```
_Hint: You can copy-paste in PuTTY window by pressing [Ctrl]-[Ins] and [Shift]-[Ins] accordingly._

Installation of Debian Wheezy base system will begin. This operation can take 20-40 minutes depending on NAS load and your internet bandwidth. After chroot install is complete, you can install [miniDLNA](http://sourceforge.net/projects/minidlna/) mediaserver or [Transmission](http://www.transmissionbt.com/) torrent client. Then, you can optionally run installed services without reboot.
## What's next?
Usually, standart users don't need a lot of features and new DLNA-server and torrent client will be enough for usual needs. If you don't want to investigate the details of chroot environment, you can simply stop at this step. Both of DLNA and torrent client will properly start on NAS booting and will properly finith their work on NAS shutdown/reboot. To exit ssh console, simply enter `exit`.
But if you want to add more functionality to your NAS, you should read more about Debian Wheezy [here](https://github.com/MyBookLive/chroot/wiki/Using)(ru)