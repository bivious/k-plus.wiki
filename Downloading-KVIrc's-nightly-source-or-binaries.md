## Source downloads (Master)
Via Git
```bash
$ git clone https://github.com/kvirc/KVIrc.git
```
Via tarball
```bash
$ wget https://github.com/kvirc/KVIrc/archive/master.tar.gz
```
## Pre-compiled nightly 32-bit or 64-bit binaries for: 

| OS                          | Details                                                          | Cycle                       |
| :-------------------------- | :--------------------------------------------------------------: | :-------------------------- |
| ![img-windows][img-windows] | [kvirc.d00p.de](http://kvirc.d00p.de)                            | ![img-nightly][img-nightly] |
| ![img-ubuntu][img-ubuntu]   | [KVIrc ppa](https://launchpad.net/~alex-p/+archive/ubuntu/kvirc) | ![img-nightly][img-nightly] |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/jessie/ jessie main```        | ![img-nightly][img-nightly] |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/stretch/ stretch main```      | ![img-nightly][img-nightly] |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/sid/ sid main```              | ![img-nightly][img-nightly] |

###### Ubuntu instructions
:mans_shoe: Add the ppa to your system update and install.
```
$ sudo add-apt-repository ppa:alex-p/kvirc
$ apt-get update
$ sudo apt-get install kvirc
```
>**Note:** Ubuntu ppas provide nightly builds for 14.04LTS, 15.05 and 15.10.  
  Other earlier or newer versions requires manual compilation for nightly source at this time.

###### Debian instructions:
:mans_shoe: Edit your ```/etc/apt/sources.list```
```bash
$ sudo nano /etc/apt/sources.list
```
:mans_shoe: Add the link above for your current release e.g.  
```bash
deb http://notesalexp.org/kvirc/codename/ codename main
```
:mans_shoe: Save and close sources.list and run the following commands:
```bash
$ wget -O - http://notesalexp.org/kvirc/alexp_key.asc | apt-key add -
$ apt-get update
$ sudo apt-get install kvirc
```
>**Notes and information**

If your preferred OS is not listed above please refer to the [Linux INSTALL](https://github.com/kvirc/KVIrc/blob/master/doc/INSTALL.txt) or [OS X INSTALL](https://github.com/kvirc/KVIrc/blob/master/doc/INSTALL-MacOS.txt) files for compilations instructions.

Alternatively if you are familiar with source code packaging and providing / maintaining repositories for your preferred distro(s), you could instead help us extend the availability list above.

Chat to us in IRC [#KVIrc](https://webchat.freenode.net?nick=kvirc-user&channels=%23kvirc&prompt=1&uio=OT10cnVlde) on freenode.net

##### Special thanks to:
d00p and Alex P. for providing the facilities to help spreading KVIrc to the masses.  
Also a ongoing thank you to all that contribute to make KVIrc better.


<!-- These are all invisible to the reader but essential to making all the markdown above work  -->
<!-- Below here are shortcuts to images -->
<!-- Usage: ![alt text][shortcut-name] -->

[img-apple]: https://github.com/kvirc/KVIrc/wiki/images/apple.png
[img-debian]: https://github.com/kvirc/KVIrc/wiki/images/debian.png
[img-nightly]: https://github.com/kvirc/KVIrc/wiki/images/nightly.png
[img-ubuntu]: https://github.com/kvirc/KVIrc/wiki/images/ubuntu.png
[img-windows]: https://github.com/kvirc/KVIrc/wiki/images/windows.png
