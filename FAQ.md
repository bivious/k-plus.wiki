<!-- Dont remove this entry, in case its needed in future, just comment it out -->
>## ![img-broom][img-broom] Contents of this page may need cleanup or updating.

# Preface

Here you can find a collection of FAQ that we hope you will find helpful. If there is some information
you think would make for an interesting addition, feel free to edit this page and improve upon its entries.

Thank you and have fun ;)

The K+ Team

---
## Table of Contents

* [How can I change the format of my timestamps or add AM/PM?](#how-can-i-change-the-format-of-my-timestamps-or-add-ampm)
* [How do I suppress join / part / quit messages?](#how-do-i-suppress-join-part-and-quit-messages)
* [How do I turn on split view?](#how-do-i-turn-on-split-view)
* [Why when I'm trying to execute a `/me` `/msg` `/say` command but message gets truncated and I get a KVS error?](#im-trying-to-execute-a-command-me-msg-say--but-the-text-message-gets-truncatedi-get-a-kvs-error-why)
* [How can I send messages starting with slash, without it being interpreted as a command?](#how-can-i-send-a-message-starting-with-a--slash-without-it-being-interpreted-as-a-command)
* [How can I connect to psyBNC without K+ hanging at password request?](#how-can-i-connect-to-psybnc-the-connection-hangs-at-the-password-request)
* [How can I configure K+ so I get sound notifications someone calls me in the channel Im on?](#how-do-i-configure-the-client-so-it-makes-a-sound-if-someone-calls-me-in-a-channel-im-on)
* [How do I completely disable avatars?](#how-do-i-completely-disable-avatars)
* [Clicking URL's doesn't work anymore after upgrading, What's up?](#clicking-urls-doesnt-work-anymore-after-upgrading-whats-up)
* [Why is it when I open my logs with a text editor, they have funny characters in and look weird?](#i-opened-my-logs-with-a-text-editor-and-they-look-like-i-dont-even-know-what-they-look-like-whats-up)
* [Why doesn't K+'s portable mode work under Windows?](#kvircs-portable-mode-doesnt-work-under-windows-vista78-why)
* [How can I backup my K+ settings?](#how-can-i-backup-my-settings)
* [How can I move the location of my K+ settings folder?](#how-can-i-move-the-location-of-my-settings-folder)
* [Why does the numbpad Enter key behave like spacebar under Linux?](#why-does-numpad-enter-behave-like-spacebar-in-linux)
* [Why is it after compiling from source I get an error loading the shared libkvilib when I run KVIrc?](#after-compiling-from-source-i-get-an-error-loading-the-libkvilib-shared-library-when-i-try-to-run-kvirc)
* [Upgrading to latest nightly has broken my settings, what's going on?](#upgrading-to-latest-nightly-has-broken-my-settings-whats-going-on)

---

### How can I change the format of my timestamps or add AM/PM?

The format used for the timestamps inside K+ is described in the [​Qt documentation](https://doc.qt.io/qt-5/qdatetime.html#fromString-1). Have a look there, especially if you're looking for the AM/PM format.

### How do I suppress join, part and quit messages?

>Note: Since KVIrc 4.9.2 commit [361b5a9](https://github.com/kvirc/KVIrc/commit/361b5a9e381f8095306a98ca762b4701e4fa22be) You have an **Option Controllers** menu to control CTCP and Supress Joins/Parts/Quits.

Here are a couple of ways to trigger this Option Controller menu.

:mans_shoe: 1) Via toolbar above nicklist (1st icon in)

![option-controller-a](https://cloud.githubusercontent.com/assets/3521959/17550073/213882e2-5eeb-11e6-8230-d4b8277b7a85.png)

:mans_shoe: 2) Via right clicking over a channel, query or console context menu (e.g. over channel context menu)

![option-controller-b](https://cloud.githubusercontent.com/assets/3521959/17550074/216067ee-5eeb-11e6-823f-59ff30ca5248.png)

**The manual method is outlined below for reference.**

Create the 3 files with the following contents and with respective names with extension `.kvs`
Or press `Ctrl+Shift+S` to bring up script tester and type:

:mans_shoe: To suppress join:
```
event(OnJoin,supressJoinMsgs)
{
	halt;
}
```
:mans_shoe: To suppress parts:
```
event(OnPart,supressPartMsgs)
{
	halt;
}
```
:mans_shoe: To suppress quits:
```
event(OnQuit,supressQuitMsgs)
{
	halt;
}
```

:mans_shoe: To suppress moderator change messages

```
event(OnOp,suppressOnOpMsg)
{
    halt
}

event(OnDeOp,suppressOnDeOpMsg)
{
    halt
}
```
### How do I turn on split view?  
>Hides the join/part/quit messages

:mans_shoe: 1. Above the nicklist you can find an arrow facing right click it (see illustrations below.)

![openmenu](https://cloud.githubusercontent.com/assets/3521959/17549065/8350ce08-5ee6-11e6-8e41-9ed6b4d6a0f3.png)

:mans_shoe: 2) When toolbar has expanded select the icon circled in red from the toolbar.

![Split View](https://cloud.githubusercontent.com/assets/3521959/12170740/a2f9095a-b53b-11e5-91eb-ed3597e4da92.png)

### I'm trying to execute a command (/me, /msg, /say, ...) but the text message gets truncated/I get a KVS error, why?

The K+ command line can accept text in two formats: the scripting format (KVS language), and user-friendly format. When the command line is in KVS mode (default), some characters have a special meaning (e.g.: `/me test ;D` will get truncated at the semicolon, since it means "end of command line" in KVS). To avoid such problems, you can:

* Switch the command line to user-friendly mode: at the right of the command line you can find a little green arrow, click on it and a menu will appear there. The third icon from the left is the "command line mode" — click on it to switch between kvs and userfriendly mode.
* Learn how to escape the special characters: In KVS the escape character is "\" (backslash). Prefix any KVS special character with a backslash and they will be parsed as simple text (for example: `/me test \;D`).

### How can I send a message starting with a "/" (slash) without it being interpreted as a command?

You have two options:

* When sending the message, hold the Ctrl key while pressing Return (Ctrl+Enter).
* Prefix the message with `\`. For example: `\/hello`

### How can I connect to psyBNC? The connection hangs at the password request.

Stop using psyBNC, and start using [ZNC](http://znc.in/).

### How do I configure the client so it makes a sound if someone calls me in a channel I'm on?

First of all, type `/snd.autodetect` to make K+ detect your sound system.

Then, go to *Settings -> Configure K+ -> General options -> Sound -> Highlighted message* in inactive window, click Browse..., and then find the sound file you want K+ to use. Depending on your platform (Windows, GNU/Linux...) several formats are supported, if you're unsure, use a .wav file.

Remember that, for obvious reasons, no sound will be emitted if K+ is the active window when someone mentions you.

### How do I completely disable avatars?

Hey, why? Are you sure? They are rather funny! :(

Alright, if you are certain about it, copy and then paste each one of these lines in any channel:

```
/option boolRequestMissingAvatars 0
/option boolShowAvatarsInUserlist 0
/option boolAutoAcceptIncomingAvatars 0
/option boolIgnoreCtcpAvatar 1
```

Avatars are disabled now. If you want to delete the avatars you already downloaded, type /echo $file.localdir(avatars) and then delete the contents of that folder.

### Clicking URLs doesn't work anymore after upgrading, what's up?

Type this in any channel: `/event(OnURLLinkClick,default) { openurl $0; }`

### I opened my logs with a text editor and they look like... I don't even know what they look like. What's up?

Well, K+ saves some information apart from the text in your logs, like colour codes. That's why we encourage you to use the log viewer: you'll be able to see the logs exactly as the messages were being produced in real time.

If you want to save logs with no control codes (this is, that can be opened with a regular text editor), type this in any channel:
```
/option boolStripMsgTypeInLogs 1
/option boolStripControlCodesInLogs 1
```
You're done! Logs saved from now on won't have any control codes.

### K+'s portable mode doesn't work under Windows Vista/7/8. Why?

If you have UAC enabled (default setting) and K+ is installed in the "Program Files" or another UAC-protected folder and you have opted to use the portable setting, then K+'s data files will be found in the "VirtualStore" folder, typically: `C:\Users\[UserName]\AppData\Local\VirtualStore\Program Files\KVIrc\`. If you plan on using the portable setting, it is recommended that you install K+ in a non UAC protected folder.

### How can I backup my settings?

All your settings are stored in one folder. To find out what it is, type this in any window: `/echo $file.localdir`

### How can I move the location of my settings folder?

To change the location K+ looks for your settings folder, you just have to edit one file. The location of it depends on your OS:

* Windows 7 and later: `C:\Users\(your name)\kvirc4.ini` (take into account the Users part can change depending on the language of your system).
* Linux: `.kvirc4.rc` inside your home folder.

### Why does Numpad Enter behave like spacebar in Linux?

The issue was reported in [#1655](https://github.com/kvirc/KVIrc/issues/1655), this however, is a OS issue and not a K+ issue. To fix read below.

Type `xev` command on a terminal and press **normal enter** followed by **numbpad enter** key.  
You should get some output similar to:

**Numbpad Enter**
```
KeyRelease event, serial 37, synthetic NO, window 0x3800001,
    root 0x17b, subw 0x3800002, time 12012706, (38,47), root:(640,487),
    state 0x10, keycode 104 (keysym 0xff8d, KP_Enter), same_screen YES,
"   XLookupString gives 1 bytes: (0d) "
    XFilterEvent returns: False
```

**Normal Enter**
```
KeyRelease event, serial 37, synthetic NO, window 0x3800001,
    root 0x17b, subw 0x3800002, time 12008930, (38,47), root:(640,487),
    state 0x10, keycode 36 (keysym 0xff0d, Return), same_screen YES,
"   XLookupString gives 1 bytes: (0d) "
    XFilterEvent returns: False
```

**To fix this type in a terminal**
```bash
$ xmodmap -e "keycode 104 = Return"
```

The fix will last for the session only, you can use your preferred method to make this workaround survive reboots. Enjoy :+1:

### After compiling from source, I get an error loading the libkvilib shared library when I try to run KVIrc.

That's because when you compile from source, the K+ shared libraries are installed to `/usr/local/lib`, which by default is not checked by the system when a library is requested by a program. You have two options:

1. Configure CMake so K+ is not installed to `/usr/local` but to `/usr`. This is not recommended because you'll mix software installed from the repositories of your distro with software you've compiled and installed by hand (K+ in this case). But if you still want to do it, you just have to edit the `CMAKE_INSTALL_PREFIX` variable, for example:

```bash
$ cmake -DCMAKE_INSTALL_PREFIX=/usr ..
```
2. Configure your system so libraries are loaded from `/usr/local/lib` as well. To do so, add the path to the `/etc/ld.so.conf` file and then regenerate the cache:

```bash
$ sudo -i
$ echo "/usr/local/lib" >> /etc/ld.so.conf
$ ldconfig
```
### Upgrading to latest nightly has broken my settings, what's going on?

Its always a good thing to make and use backups, especially between major versions of any software.
Upgrading to a development version always carries some risk.

K+'s source is constantly evolving and some of these changes made some things incompatible with KVIrc 4.2.0 and much earlier development nightlies, that may interfere with your current settings.

While some are less obvious and intrusive, other changes may affect your settings and are probably most noticeable. In local tests in Windows/Ubuntu derivatives, have shown that rechecking the setting and or fixing the theme colors is enough to correct the glitches. New users shouldn't be affected by these issues.

>**Known issues** with settings prior to this is https://github.com/kvirc/KVIrc/issues/1744 and others reported on issue tracker.

**Things that you may notice:**

* Theme colors in some areas being suddenly reset after an upgrade.
* Some settings (general, themes) being flipped on/off

>**Note:** settings not doing what they are meant or not being saved (most of these) have been reported prior to the changes that have caused these issues..

**Quick things to try are:**

* If re-applying theme doesn't cure it, reconfigure the theme colors and re-save/re-apply theme.

* recheck or uncheck any settings you may notice are now off or on.

(In conjunction with the above, restart K+ as it only writes settings to file at shutdown)

* Make external themes **compatible** with current development versions.

>**Existing themes** in general have been incompatible for some months now (mostly icons changes and settings being renamed), the internal themes however have been kept up-to-date and compatible with current changes and should work out-of-the-box.
The best thing to do where custom themes are concerned in make them compatible with current development versions when nothing else should change till next release.

**Scripts Internal or user made**

**User made scripts/aliases/popups** should not be affected by these glitches, with exclusion of any pre-existing bugs or something new and unreported..

**Internal popups and aliases** have received updates, these don't cause glitches, however due to way K+ works currently, unless you **reset/restore** your current scripts you will not enjoy the new additions and changes made here.

**[:arrow_up: GOTO TOP](#preface)**

<!-- WIKI IMAGES -->
[img-broom]: https://github.com/bivious/k-plus/wiki/images/broom.png
