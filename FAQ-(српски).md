Преводи странице: [[FAQ]] [[FAQ (Spanish)]] [[FAQ (日本語)]]
### Речено ми је да потражим фајл у фасцикли мог профила. Где се налазе подаци мог профила?
Изаберите из контекстног менија _Помоћ -> Подешавања програма_ и погледајте одељак „Путање“.

### Обележио сам страницу, икона звезде сија, али не могу да видим тај обележивач ни у менију ни у траци обележивача.
Када додате обележивач помоћу звезде, аутоматски је смештена у фасциклу _неразврстани обележивачи_.   
_Неразврстани обележиваче_ ћете наћи само у библиотеци `(Ctrl+Shift+O)`.   
Можете померити обележивач у другу фасциклу преко иконе звезде или у библиотеци.
      
### Не могу да сачувам ниједан обележивач и мој историјат је празан. Шта да радим?
Најпре се уверите да имате инсталиран Кјут Скулајт прикључак (Qt SQLite). На Дебијану то је пакет `libqt4-sql-sqlite`.
Ако га имате инсталираног а и даље имате проблем, покрените Капзилу са терминала и погледајте излаз.   
Ако садржи нешто као   

    QSqlQuery::value: not positioned on a valid record   
    QSqlQuery::value: not positioned on a valid record

онда је изгледа ваша база података неисправна. Можете да је проверите користећи неки Скулајт прегледач база. Ако је база празна, можете да је повратите тако што ћете  направити нови профил.   
Ако то не помогне, пријавите грешку.
   
### Капзила много оптерећује мој процесор. Шта да радим да га растеретим?
Проблем се вероватно крије у неком флеш садржају (вероватно нека лоше кодрана реклама). Имате три могућности да ово решите:

 * У потпуности онемогућите подршку за флеш преко _Подешавања -> Прегледање -> Веб поставке -> Дозволи Нетскејпове прикључке (флеш)_

![Disable flash support](http://imageshack.us/a/img526/6608/faqserbian1.png)

 * Омогућите Кликни-за-флеш прикључак чекирањем _Подешавања -> Проширења -> Вебкитови прикључци -> Дозволи Кликни-за-флеш_. Тако ћете морати ручно да покренете било који флеш садржај на некој страници.

![Enable click2flash](http://imageshack.us/a/img849/1097/faqserbian2.png)

 * Користите Адблок за филтрирање реклама: _Мени Алатке -> Адблок -> Укључи Адблок_. Ако вам је списак филтера празан, кликните на _Опције_ да се претплатите на филтере или да направите сопствена правила.

![Enable AdBlock](http://imageshack.us/a/img443/7439/faqserbian3.png)

### I have heard that QupZilla supports importing bookmarks from other browsers, but I can't find this feature anywhere.
This feature has been added in version 1.0.0-rc1. If you are using older version, please upgrade it either by downloading installable packages from github or from your distributions repository.   
Then you will find the Import Bookmarks option in _Menu File -> Import Bookmarks..._ or in Bookmarks Manager.
The importing wizard will then guide you through the importing process.

**Note:** The bookmarks backend will undergo various improvements for handling bookmarks. For more details look [here](https://github.com/QupZilla/qupzilla/issues/458), please.

### Site xyz offers less features in QupZilla than in other browser, is it possbile to change User Agent?
It might help, if you change the user agent in QupZilla. Starting with QupZilla version 1.1.8 you will be able to do so in the preferences:

![Change user agent](http://img33.imageshack.us/img33/921/screenshotfafaed89.png)

It is even possible to define a User Agent per site:

![Change user agent](http://img89.imageshack.us/img89/664/screenshotd343ee79.png)

### I have started QupZilla, but it looks very very different from screenshots (very ugly!).
You have probably downloaded tarball for other Linux distributions and executed QupZilla from it.   
You need to move files from `/usr/share/qupzilla` directory in tarball to (probably) `/usr/share/qupzilla` directory in your system.   
The exact path can be found directly from QupZilla: _Menu Help -> Informations about application -> Paths -> Data_   
After restart, it should be ok now.   
If you are not using tarball for other Linux distributions, please verify, that you did not forget to run make install.

### How can I get command line output in Windows?
You have to, obviously, run **qupzilla.exe** from command line. You will do it by following these steps:   

 * Open Start -> Run -> type `cmd.exe` -> Enter
 * Then you have to cd into directory where qupzilla.exe is. For example: `cd C:\\Program Files\QupZilla`
 * To get output, you have to run `qupzilla.exe 1> output.txt 2>&1` and output will be then written into output.txt file

### How will I be able to debug QupZilla in case of a crash?
I assume you are using Linux and have _gdb_ installed:    
At first, you will have to build QupZilla with debugging symbols. For this, please add `CONFIG += debug` into the _src/defines.pri_ file.   
Then start a debugging session:

    gdb ./path/to/your/compiled/qupzilla

You will get into _gdb_ prompt. Type:

    start

QupZilla should be running now. Make the steps to reproduce the crash and _gdb_ will inform you about that. Now type:

    backtrace

and you have a backtrace of the crash that you can paste into your issue.

Starting with version 1.3.0 QupZilla is able to generate a backtrace and to save it into a file when QupZilla crashes. You will find this file in


    $HOME/username/.qupzilla/crashlog


However, this will only work, if QupZilla has been compiled with DEBUG support and with the GNU project debugger (gdb) installed. Please consult the documentation of your distribution.    
   
**Note:** Please remove `#` characters from your backtrace when you are pasting it into issue. Otherwise, you would reference issues with number following after `#` character.   
The best way to send backtraces would be to upload them at [gist](https://gist.github.com)
   
### I have successfully compiled QupZilla on FreeBSD, but when I tried to run it, only blank window appeared.
There is problem with raster graphics system on FreeBSD with (probably) NVIDIA drivers.   
You can workaround it by running QupZilla with native graphics system:

    qupzilla -graphicssystem native

but running with native graphics system is very slow.   

To fix this issue, you have to set 3 sysctls:
```
kern.ipc.shmmax=67108864
kern.ipc.shmall=32768
kern.ipc.shm_allow_removed=1
```

You can do it by

 * putting them in /etc/sysctl.conf and running `/etc/rc.d/sysctl restart`
 * set them manually with:
```
sysctl kern.ipc.shmmax=67108864
sysctl kern.ipc.shmall=32768
sysctl kern.ipc.shm_allow_removed=1
```

***

***
