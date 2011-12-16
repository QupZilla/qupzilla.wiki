# Translating QupZilla

Translating QupZilla to other languages is very easy. You need only one app, Qt Linguist.   
   
If you are starting new translation, please let me know about it to prevent duplicated work.   
You can also improve current translation, if you think that it should be better. Contact to translators can be found in [authors](https://github.com/nowrep/QupZilla/blob/master/AUTHORS) file.

## Download Qt Linguist
_Linux_: search your distribution repository for `qt4-dev-tools` or similiar package and install it.   
   
_Windows_: download standalone installer [here](http://qt-apps.org/content/show.php/Qt+Linguist+Download?content=89360)

## Download translation file
After installing, download [empty](https://github.com/nowrep/QupZilla/raw/master/translations/empty.ts) translation file and open it in Qt Linguist.   
   
You will be asked for Source language and Target language.

![Qt Linguist: Setting language](https://github.com/nowrep/QupZilla/blob/master/other/linguist-set-language.png?raw=true)   

You can leave source language as is and choose your language for target language.    
(Qt Linguist will automatically offer language corresponding to your desktop, so you won't probably need to change it)   

## Translating
You can now start translating.   
One very useful shortcut is **Ctrl+Enter**, which finish current translation entry and move to next unfinished.   
   
![Qt Linguist: Translating](https://github.com/nowrep/QupZilla/blob/master/other/linguist-translating.png?raw=true)   
   
Finished translations are shown with _green_ question mark, unfinished with _grey_.   

After you made some changes, save your file with your country filename (cs_CZ.ts for Czech Republic, es_ES.ts for Spain, ...)

## Testing in QupZilla
From File Menu select option Release as... and save your translation into .qm file. This file can be then loaded by QupZilla.   
You have to move it into Translations path (in QupZilla: Menu Help -> Informations about application -> Paths -> Translations)


