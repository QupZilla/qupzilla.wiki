Преводи странице: [[FAQ]] [[FAQ (Spanish)]] [[FAQ (日本語)]]
### Речено ми је да потражим фајл у фасцикли мог профила. Где се налазе подаци мог профила?
Изаберите из контекстног менија _Помоћ -> Поставке програма_ и погледајте одељак „Путање“.

### Обележио сам страницу, икона звезде сија, али не могу да видим тај обележивач ни у менију ни у траци обележивача.
Када додате обележивач помоћу звезде, аутоматски је смештена у фасциклу _неразврстани обележивачи_.   
_Неразврстани обележиваче_ ћете наћи само у библиотеци `(Ctrl+Shift+O)`.   
Можете померити обележивач у другу фасциклу преко иконе звезде или у библиотеци.
      
### Не могу да сачувам ниједан обележивач и мој историјат је празан. Шта да радим?
Најпре се уверите да имате инсталиран Кјут Скулајт прикључак (Qt SQLite). На Дебијану то је пакет `libqt4-sql-sqlite`.
Ако га имате инсталираног а и даље имате проблем, покрените Капзилу са терминала и погледајте испис.   
Ако садржи нешто као   

    QSqlQuery::value: not positioned on a valid record   
    QSqlQuery::value: not positioned on a valid record

онда је изгледа ваша база података неисправна. Можете да је проверите користећи неки Скулајт прегледач база. Ако је база празна, можете да је повратите тако што ћете  направити нови профил.   
Ако то не помогне, пријавите грешку.
   
### Капзила много оптерећује мој процесор. Шта да радим да га растеретим?
Проблем се вероватно крије у неком флеш садржају (вероватно нека лоше кодрана реклама). Имате три могућности да ово решите:

 * У потпуности онемогућите подршку за флеш преко _Подешавања -> Прегледање -> Веб поставке -> Дозволи Нетскејпове прикључке (флеш)_

![Искључи подршку за флеш](http://imageshack.us/a/img526/6608/faqserbian1.png)

 * Омогућите Кликни-за-флеш прикључак чекирањем _Подешавања -> Проширења -> Вебкитови прикључци -> Дозволи Кликни-за-флеш_. Тако ћете морати ручно да покренете било који флеш садржај на некој страници.

![Укључи кликни-за-флеш](http://imageshack.us/a/img849/1097/faqserbian2.png)

 * Користите Адблок за филтрирање реклама: _Мени Алатке -> Адблок -> Укључи Адблок_. Ако вам је списак филтера празан, кликните на _Опције_ да се претплатите на филтере или да направите сопствена правила.

![Укључи Адблок](http://imageshack.us/a/img443/7439/faqserbian3.png)

### Чуо сам да Капзила подржава увоз обележивача из других прегледача, али не могу нигде да нађем ову могућност.
Ова могућност је додата у издању 1.0.0-rc1. Ако користите старије издање, ажурирајте Капзилу преузимањем инсталационих пакета са Гитхаба или са ризнице ваше дистрибуције.   
Увоз обележивача ћете наћи у _менију Фајл -> Увези обележиваче..._ или у Менаџеру обележивача.
Чаробњак увоза ће вас затим водити кроз процес увожења обележивача.

**Опаска:** Погон обележивача ће претрпети разна побољшања. За детаље погледајте [овде](https://github.com/QupZilla/qupzilla/issues/458).

### Страница xyz има мање могућности у Капзили него у другим прегледачима, да ли је могуће променити корисничког агента?
Можда ће помоћи ако промените корисничког агента. Од издања 1.1.8 Капзила подржава промену корисничког агента у подешавањима:

![Промени корисничког агента](http://imageshack.us/a/img811/6906/faqserbian4.png)

Чак је могуће дефинисати корисничког агента по страници:

![Промени корисничког агента](http://imageshack.us/a/img560/6476/faqserbian5.png)

### I have started QupZilla, but it looks very very different from screenshots (very ugly!).
You have probably downloaded tarball for other Linux distributions and executed QupZilla from it.   
You need to move files from `/usr/share/qupzilla` directory in tarball to (probably) `/usr/share/qupzilla` directory in your system.   
The exact path can be found directly from QupZilla: _Menu Help -> Informations about application -> Paths -> Data_   
After restart, it should be ok now.   
If you are not using tarball for other Linux distributions, please verify, that you did not forget to run make install.

### Како могу видети испис са командне линије у Виндоузу?
Очигледно, морате да покренете **qupzilla.exe** са командне линије, пратећи следеће кораке:   

 * Отворите Start -> Run -> укуцајте `cmd.exe` -> притисните ENTER
 * Онда морате да уђете у директоријум у ком се налази qupzilla.exe. На пример: `cd C:\\Program Files\QupZilla`
 * Да бисте добили испис, покрените `qupzilla.exe 1> ispis.txt 2>&1` и испис ће бити у фајлу ispis.txt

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
   
### Успешно сам компајлирао Капзилу на FreeBSD-у, али кад је покренем појави с само празан прозор.
Проблем је у растер графичком систему на FreeBSD системима са (вероватно) NVIDIA драјверима.   
Можете заобићи проблем тако што ћете покренути Капзилу са изворним графичким системом:

    qupzilla -graphicssystem native

али имајте на уму да ће Капзила бити веома спора са овим графичким системом.   

Да бисте то поправили морате поставити три _sysctl_ варијабле:
```
kern.ipc.shmmax=67108864
kern.ipc.shmall=32768
kern.ipc.shm_allow_removed=1
```

Можете то да урадите тако што ћете

 * унети их у /etc/sysctl.conf и покренути `/etc/rc.d/sysctl restart`
 * поставити их ручно:
```
sysctl kern.ipc.shmmax=67108864
sysctl kern.ipc.shmall=32768
sysctl kern.ipc.shm_allow_removed=1
```

***

***
