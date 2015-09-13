## Source downloads (Master)

    $ git clone https://github.com/kvirc/KVIrc.git

    $ wget https://github.com/kvirc/KVIrc/archive/master.tar.gz

## Compiled binaries for various OS for x86 and x64 bit

|Operative system      |Link      |Cycle      | By: |
| -------------------- | -------- | ---------------- | -------- |
| **Windows**|[http://d00p.de](http//kvirc.d00p.de/)|Nightly|:**d00p**:|
| **Ubuntu**| ```sudo add-apt-repository ppa:alex-p/kvirc```|Nightly |:**Alex P.**|
|  **Debian**|```deb http://notesalexp.org/kvirc/jessie/ jessie main```|Nightly |:**Alex P.**:|
|  **Debian**|```deb http://notesalexp.org/kvirc/stretch/ stretch main```|Nightly |:**Alex P.**:|
|  **Debian**|```deb http://notesalexp.org/kvirc/ssid/ sid main```|Nightly|:**Alex P.**:|

###### Debian instructions:
```bash
$ sudo nano /etc/apt/sources.list```
```
* Add the link above for your current release e.g. ```deb http://notesalexp.org/kvirc/codename/ codename main```
* Save and close sources.list and run the following commands:
```bash
$ wget -O - http://notesalexp.org/kvirc/alexp_key.asc | apt-key add -
$ apt-get update
$ sudo apt-get install kvirc
```

#### Special thanks to: d00p and Alex P. for providing the facilities to facilitate spreading the KVIrc to the masses and to the All that contribute to make KVIrc better.