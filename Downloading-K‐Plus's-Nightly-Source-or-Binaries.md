<!-- Dont remove this entry, in case its needed in future, just comment it out -->
>## ![img-broom][img-broom] Contents of this page may need cleanup or updating.
# Preface

## Prebuilt binaries

| OS                          | Details                                                                  |
| :-------------------------: | :----------------------------------------------------------------------: |
| ![img-windows][img-windows] | [AppVeyor Artifacts](https://git.io/v5GYq)                               |
<!--| ![img-apple][img-apple]     | [kvirc.staticfox.net](https://kvirc.staticfox.net)                       |
| ![img-ubuntu][img-ubuntu]   | [KVIrc Official PPA](https://launchpad.net/~kvirc/+archive/ubuntu/kvirc) |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/jessie/ jessie main```                |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/stretch/ stretch main```              |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/buster/ buster main```                |
| ![img-debian][img-debian]   | ```deb http://notesalexp.org/kvirc/sid/ sid main```                      |
-->

#### Windows Appveyor artifacts instructions
1. Visit [Appveyor Artifacts](https://ci.appveyor.com/project/bivious/k-plus/branch/personal)  
2. Select the build you're interested in. You can choose between **debug** and **release** builds, both 32-bit (x86) or 64-bit (x86_64).  
3. Click on the **_Artifacts_** tab located on the right.  
4. Click on the installer to download it.  
 File link looks like e.g. `KVIrc-4.9.2-dev-git-7162-g5d1b8667f-x86_64.exe` (with diff build nr/hash)

<!--
#### Ubuntu instructions
* Add the ppa to your system update and install.
```bash
$ sudo add-apt-repository ppa:kvirc/kvirc
$ apt-get update
$ sudo apt-get install kvirc
```
>**Note:** ppa provides nightly builds for 14.04 LTS, 15.10 and 16.04 LTS for Ubuntu and variants.  
  Earlier or newer versions require manual compilation for nightly source at this time.

#### Debian instructions
* Edit your ```/etc/apt/sources.list```
```bash
$ sudo nano /etc/apt/sources.list
```
* Add the link above for your current release e.g.  
```bash
deb http://notesalexp.org/kvirc/codename/ codename main
```
* Save and close sources.list and run the following commands:
```bash
$ wget -O - http://notesalexp.org/kvirc/alexp_key.asc | apt-key add -
$ apt-get update
$ sudo apt-get install kvirc
```
-->
## Source downloads
Via Git
```bash
$ git clone https://github.com/bivious/k-plus.git
```
Via tarball
```bash
$ wget https://github.com/bivious/k-plus/archive/personal.tar.gz
```

##### **Compiling: notes and information**

If your preferred OS is not listed above, refer to the:  
[Linux INSTALL](https://github.com/bivious/k-plus/blob/personal/doc/INSTALL.txt) or  
[macOS INSTALL](https://github.com/bivious/k-plus/blob/personal/doc/INSTALL-MacOS.txt) files for compilations instructions.

Alternatively if you are familiar with source code packaging and providing / maintaining repositories for your preferred distro(s), you could instead help us extend the availability list above.

**[:arrow_up: GOTO TOP](#preface)**

<!-- These are all invisible to the reader but essential to making all the markdown above work  -->
<!-- Below here are shortcuts to images -->
<!-- Usage: ![alt text][shortcut-name] -->

[img-apple]: https://github.com/bivious/k-plus/wiki/images/apple.png
[img-broom]: https://github.com/bivious/k-plus/wiki/images/broom.png
[img-debian]: https://github.com/bivious/k-plus/wiki/images/debian.png
[img-nightly]: https://github.com/bivious/k-plus/wiki/images/nightly.png
[img-ubuntu]: https://github.com/bivious/k-plus/wiki/images/ubuntu.png
[img-windows]: https://github.com/bivious/k-plus/wiki/images/windows.png
[img-construction]: https://github.com/bivious/k-plus/wiki/images/construction.png
