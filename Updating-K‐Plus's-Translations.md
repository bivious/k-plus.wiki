<!-- Dont remove this entry, in case its needed in future, just comment it out -->
>## ![img-broom][img-broom] Contents of this page may need cleanup or updating.
## Preface

K+ is a text-based application: the interface strings need to be translated to as many languages as possible. You only need the knowledge of a non-English language: the translation scheme is gettext based and requires very little knowledge about coding.

>## Note: typo and other string fixes should take place only in the source `*.cpp` or `*.h` files, and they will obviously break old translations.  
Since K+'s translations are handled in an external site (Transifex),
any modifications made to `.po` files will be overwritten the next time translations are synced from Transifex.

<!-- link not active so commenting out
The K+ project is translated via [Transifex / K+](https://www.transifex.com/bivious/k-plus).
-->
Existing languages require active translators to help maintain current Git snapshots translations in preparation for next—possibly 5.x—release.

We also welcome new translators for new languages, making K+ available your language is also important to attract new interest to the program.

### Source <—> Transifex Workflow

Developers should be able to add and change tr("xxx") in ```*.cpp``` or ```*.h``` files without caring about translations.

Sometimes (e.g. every X weeks, a month before a release, or anytime) a developer taking care of translations should follow this workflow:

 1. Create a new temporary branch named e.g. "translations"
 2. Run `make messages-extract` to extract the .pot files from the source code
 3. Run `make messages-tidy` to clean out the absolute file paths contained in the .pot files
 4. Push the pot files containing English strings to transifex using `tx push -s` (more info http://docs.transifex.com/client/, config: https://github.com/bivious/k-plus/blob/master/.tx/config)
 5. Ideally, let translators do their work;
 6. Pull the updated translations from transifex using ```tx pull -a -f```
 7. Commit the updated `*.pot` and `*.po` files and open a pull request.

**[:arrow_up: GOTO TOP](#-Preface)**

 <!-- WIKI IMAGES -->
 [img-broom]: https://github.com/bivious/k-plus/wiki/images/broom.png
