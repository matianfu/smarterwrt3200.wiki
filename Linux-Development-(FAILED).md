I am using Ubuntu 15.10

I downloaded the offline installer of CCS.

The installation guide:

http://processors.wiki.ti.com/index.php/Linux_Host_Support_CCSv6#Installation_Instructions

First, CCS on linux is 32bit.

Second, there two dependent packages missing in Ubuntu 15.10. 

* libgcrypt11:i386
* libgtk-3-0:i386

I simply neglect the second one and it seems OK so far.

The first one, Ubuntu has updated to libgcrypt20. The workaround is to forcefully install old package.

ref: http://www.webupd8.org/2015/04/fix-missing-libgcrypt11-causing-spotify.html

download: https://launchpad.net/ubuntu/+archive/primary/+files/libgcrypt11_1.5.3-2ubuntu4.2_i386.deb

Download and install this package with:

```
sudo dpkg --force-all -i libgcrypt11_1.5.3-2ubuntu4.2_i386.deb
```

The installation won't succeed but the required file is going to be installed correctly. The package seems to install both i386 (32bit) and amd64 (64bit) version of library. The latter fails.

**TODO** After the installation, package manager complains. Just ignore it now. (may be we can just copy the right file without installing the package).


