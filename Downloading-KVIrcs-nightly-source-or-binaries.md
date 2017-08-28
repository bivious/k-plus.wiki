## Preface
The current stable release 4.2.0 is now too old and buggy, every other day we redirect users to this page manually.

Our current Git builds are reliable enough for general everyday consumption, so why not consider our nightlies for the time being instead of the very old, buggy stable?

#### :bulb: Always make a [backup of your current KVIrc configuration](https://github.com/kvirc/KVIrc/wiki/FAQ#how-can-i-backup-my-settings) before proceeding with any major upgrades.

None of the builds are ever going to be bug free, but while the next 5.x is still being worked on, you can also help us [find those bugs and report them](https://github.com/kvirc/KVIrc/issues) and so help us make a better quality release.

We realize some of you feel somewhat frustrated (as are we) and wonder why we dont *push* a stable release out now.  
Part of answer is simple. KVIrc is an **open source** project, so it **depends** on [**peoples varied skills**](https://github.com/kvirc/KVIrc/wiki/Getting-involved-and-contributing), **free time** **interest** and **goodwill** to help fix bugs add features and do general project related tasks **for what is a largely thankless & unpaid job**.  
Together this effort can get the next release on its way sooner rather than later.  

**Consider** [donating your skills / time and expertise](https://github.com/kvirc/KVIrc/wiki/Getting-involved-and-contributing) to help KVIrc project improve. 

Thank you for reading and enjoy the latest source code and binary builds we have available for you below.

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
| :-------------------------- | :----------------------------------------------------------------------: | :------ |
| ![img-windows][img-windows] | [AppVeyor Artifacts](https://git.io/v5GYq)                               | Nightly |
| ![img-apple][img-apple]     | [kvirc.staticfox.net](https://kvirc.staticfox.net)                       | Nightly |
| ![img-ubuntu][img-ubuntu]   | [KVIrc Official ppa](https://launchpad.net/~kvirc/+archive/ubuntu/kvirc) | Nightly |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/jessie/ jessie main```                | Nightly |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/stretch/ stretch main```              | Nightly |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/buster/ buster main```                | Nightly |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/sid/ sid main```                      | Nightly |

#### Windows Appveyor artifacts instructions
:mans_shoe: Visit [Appveyor Artifacts](https://ci.appveyor.com/project/DarthGandalf/kvirc/branch/master)  
:mans_shoe: Select the build you're interested in. You can choose between **debug** and **release** builds, both 32-bit (x86) or 64-bit (x86_64).  
:mans_shoe: Click on the **_Artifacts_** tab located on the right.  
:mans_shoe: Click on the installer to download it.  
File link looks like e.g. ```KVIrc-4.9.2-dev-git-7162-g5d1b8667f-x86_64.exe``` (with diff build nr/hash)


#### Ubuntu instructions
:mans_shoe: Add the ppa to your system update and install.
```bash
$ sudo add-apt-repository ppa:kvirc/kvirc
$ apt-get update
$ sudo apt-get install kvirc
```
>**Note:** ppa provides nightly builds for 14.04LTS, 15.10 and 16.04LTS for Ubuntu and variants.  
  Other earlier or newer versions requires manual compilation for nightly source at this time.

#### Debian instructions:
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
##### **Compiling: notes and information**

If your preferred OS is not listed above, refer to the [Linux INSTALL](https://github.com/kvirc/KVIrc/blob/master/doc/INSTALL.txt) or [OS X INSTALL](https://github.com/kvirc/KVIrc/blob/master/doc/INSTALL-MacOS.txt) files for compilations instructions.

Alternatively if you are familiar with source code packaging and providing / maintaining repositories for your preferred distro(s), you could instead help us extend the availability list above.

Chat with us in IRC [#KVIrc](https://webchat.freenode.net?nick=kvirc-user&channels=%23kvirc&prompt=1&uio=OT10cnVlde) on freenode.net

##### Special thanks to:
d00p, AlexanderP and staticfox for providing the facilities and skills to help spread KVIrc to the masses.  
Also an ongoing warm thank you to all that contribute to make KVIrc better.


<!-- These are all invisible to the reader but essential to making all the markdown above work  -->
<!-- Below here are shortcuts to images -->
<!-- Usage: ![alt text][shortcut-name] -->

[img-apple]: https://github.com/kvirc/KVIrc/wiki/images/apple.png
[img-debian]: https://github.com/kvirc/KVIrc/wiki/images/debian.png
[img-nightly]: https://github.com/kvirc/KVIrc/wiki/images/nightly.png
[img-ubuntu]: https://github.com/kvirc/KVIrc/wiki/images/ubuntu.png
[img-windows]: https://github.com/kvirc/KVIrc/wiki/images/windows.png