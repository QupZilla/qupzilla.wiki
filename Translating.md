# Translating

Translating QupZilla to other languages is very easy. You need only one application: Qt Linguist.   
   
If you are starting a new translation, please let me know about it to prevent duplicated work.   
You can also improve current translations, if you think that it should be better. Contact to the translators can be found in the [authors](https://github.com/QupZilla/qupzilla/blob/master/AUTHORS) file.   
   
**Use Transifex**: Translations are now managed at [transifex.com](https://www.transifex.com/projects/p/qupzilla), so please register there and request invite to your language's team.

## Download Qt Linguist
_Linux_: Search your distribution repository for a `qt4-dev-tools` package or similar and install it. The binary is called linguist.
   
_Windows_: Download the standalone installer [here](http://qt-apps.org/content/show.php/Qt+Linguist+Download?content=89360)

## Download translation file
After installing, download the [empty](https://github.com/QupZilla/qupzilla/raw/master/translations/empty.ts) translation file and open it in Qt Linguist.   
   
You will be asked for the Source language and the Target language.

![Qt Linguist: Setting language](https://github.com/QupZilla/qupzilla/blob/master/other/linguist-set-language.png?raw=true)   

You can leave the source language as it is and choose your language for the target language.    
(Qt Linguist will automatically offer the language corresponding to your desktop settings, so you won't probably need to change it)   

## Translating
You can now start translating.   
One very useful shortcut is **Ctrl+Enter**, which finishes the current translation entry and moves to next unfinished one.   
   
![Qt Linguist: Translating](https://github.com/QupZilla/qupzilla/blob/master/other/linguist-translating.png?raw=true)   
   
Finished translations are shown with a _green_ check mark, unfinished with a _grey_ question mark.
If you would like to go much more in detail, then [this page](http://developer.qt.nokia.com/doc/qt-4.8/linguist-translators.html) will be your friend.   

After you made some changes, save your file with your country abbreviation (cs_CZ.ts for Czech Republic, es_ES.ts for Spain, ...).

## Special characters
You will find some special characters in the translation entries.   
   
**& followed by one char** - This is an "accelerator". It will be used in menus to quickly access actions with Alt + (char after &). If the translation entry is "AdBlock &Settings", the shortcut will be Alt + S (as it is &Settings). You can change position of this character.   
These accelerators should be unique per menu.
   
**%1, %2, ...** - This means, that there will be some text dynamically included. You should adjust its position to fit with your translation (but in most cases, you won't have to change it).   
   
**< br/> or any html tags** - There is no place for creativity, just copy it :-)

## Testing in QupZilla
From the File Menu select the option Release as... and save your translation into a *.qm file. This file can be loaded by QupZilla.   
You have to move it into the Translations path (in QupZilla: Menu Help -> Informations about application -> Paths -> Translations).
   
## Other translations
You can also translate Plugins, Linux Desktop Launcher, Windows Installer and QupZilla Homepage (www.qupzilla.com).

 - Plugins [here](https://github.com/QupZilla/qupzilla/tree/master/src/plugins) - translation files *.ts can be found under translations folder in every plugin
 - Linux Desktop Launcher [here](https://github.com/QupZilla/qupzilla/blob/master/linux/applications/org.qupzilla.QupZilla.desktop)
 - Windows Installer Translations [here](https://github.com/QupZilla/qupzilla/blob/master/windows/languages.nsh)
 - QupZilla Homepage Translations [here](https://github.com/QupZilla/qupzilla.com/blob/master/app/translations/en_US.php)

When translating plugins, there won't be any _empty.ts_ file, so you have to copy one of already created .ts files, rename it to match your language and translate it.

While Windows Installer and Homepage translations are not that important, I encourage you to translate Linux Desktop Launcher. After all, it is only 5 strings.

***