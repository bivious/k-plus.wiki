The KVIrc project is open to contributions in many ways. You can get involved in different tasks that require various degrees of development skill (from "almost none" to "guru").

#### Contributing code

The main task is obviously code writing. The development of the KVIrc core and external modules requires a reasonable knowledge of **C++**.

The KVIrc GUI uses the Qt library (and eventually KDE) thus some knowledge of these libraries might be needed too. There are many areas of interest in the source tree: networking, cryptography, data compression, language parsers...
Every level of contribution is precious: from two-line patches to core feature implementation and maintenance.

For more information read [Contributing code to KVIrc's-repository](https://github.com/kvirc/KVIrc/wiki/Contributing-code-to-KVIrc's-repository)

#### Contributing themes / artwork

The "V" in KVIrc stands for "Visual". graphics help the users in navigating the program interface and recognizing quickly the many functions the program provides. We need variations of icon themes, dialog images, splash-screens, logos or even a mascot character...

Themes are also a way to make contributions in this area, you can do so by submitting your themes or by taking your favorite theme and making it compatible with KVIrc 4.3 via [pull request](https://github.com/kvirc/KVIrc/wiki/Contributing-code-to-KVIrc's-repository#general-guidelines-for-creating-pull-requests)

#### Contributing documentation

Documentation is as important as the program itself.
Many KVIrc features are invisible to the average user just because they're not mentioned in any publicly available document.
Contributing documentation means: collecting FAQs and putting them in a readable and searchable form, writing documents about specific features, writing tutorials.

A good way to get started is extending this Wiki or updating the documentation included with the source code.

#### Translating KVIrc messages

KVIrc is a text-based application: the interface strings need to be translated to as many languages as possible. You only need the knowledge of a non-English language: the translation scheme is gettext based and requires very little knowledge about coding.

The project uses [Transifex/KVIrc](https://www.transifex.com/kvirc/KVIrc/) for this purpose. 

Existing languages require some are in dire need of active translators to help maintain current Git snapshots translations in preparation for next—possibly 5.X—release.

#### Translating documentation

The most basic parts of the documentation should be translated to non-English languages so that everyone can understand fully the "core" features of KVIrc.
This requires yet less coding knowledge than translating messages.

#### Website management / development

The website needs to be extended and regularly maintained.

The project website source has moved to [kvirc-www](https://github.com/kvirc/kvirc-www) any updates there are propagated to http://www.kvirc.net/ within an hour or so of merging.

Current website is looking dated so perhaps a fresh look and a avoiding content duplication and alleviate maintenance burden is in order, HTML5 was mentioned but no one has stepped forward, maybe you are interested in helping out here?

Current website requires knowledge of **PHP**, **XHTML**, **CSS** and some ideas :)

#### Mirroring

FTP and WWW mirrors are always welcome: we're actually missing mirrors outside Europe.
The WWW site is written in PHP and updated via Git thus the mirroring machine must have a php-capable web server and a Git client installed.
The FTP archive is around 1.2GB; partial mirroring schemes can be also arranged.
The detailed instructions for setting up a WWW or FTP mirror are available here.

#### Public relations

We need people that talk about KVIrc, write articles, descriptions, reviews, look for contributors...

#### Who to contact

Once you decide that you want to contribute in some way you can mail your proposal to Pragma.
Another place where you can announce your availability/proposal is the #KVIrc IRC channel on freenode or #KVIrc.net on Azzurra network..