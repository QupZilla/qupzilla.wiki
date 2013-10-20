Orrialde Itzulpenak: [[FAQ (Spanish)]] [[FAQ (日本語)]] [[НПП]]
### Nire profil zuzenbidean agiri bat bilatzeko esan didate. Non biltegiratzen dira nire profilaren datu guztiak?
Mesedez hautatu menuko sarreratan _Laguntza -> Itxurapen Argibideak_ eta orduan irristatu Helburuen atalera.

### Orrialde bat lastermarkatu dut, izar ikurra dizdiratsu dago, baina ez dut lastermarka ikusten Menuan edo lastermarka panelean. 
Lastermarka bat izar ikurretik gehitzen duzunean, berezgaitasunez gehitzen da _antolatugabeko lastermarkak_ agiritegira.   
_Antolatugabeko lastermarkak_ liburutegian bakarrik aurkituko dituzu `(Ktrl+Aldatu+O)`.   
Lastermarka beste agiritegi batera mugitu dezakezu izar ikurrarekin edo liburutegian.
      
### Ezin dut lastermarkarik gorde eta nire historia hutsik dago. Zer egin behar dut?
Lehenik, mesedez egiaztatu Qt SQLite plugina ezarrita duzula. Debian-en, pakete hau `libqt4-sql-sqlite` deitzen da.
Ezarrita baduzu eta oraindik arazo hau baduzu, mesedez ekin QupZilla terminal leiho batetik eta bota begirada bat irteerari.   
Honelako zerbait badu   

    QSqlQuery::value: not positioned on a valid record   
    QSqlQuery::value: not positioned on a valid record

esanahi du zure profil datubasea hautsita dagoela. SQLite datubase ikuskatzaileren batekin aztertu dezakzu. Datubasea hutsik badago, orduan profil berri bat sortuz berreskuratu dezakezu.   
Honek ez badu laguntzen, mesedez ireki arazo bat.
   
### QupZilla nire CPU-aren % handi bat erabiltzen ari da. Zer egin dezaket hozteko?
Ongi, prozesagailu kopuru gehiegi erabiltzearen arazoa zihurrenik nabigatzailean ekinean dagoen flash edukiren batek eragina izango da (zihurreniik gaizki kodeaturiko iragarikia). 3 aukera dituzu hau konpontzeko:

 * Erabat ezgaitu flash sostengua deshautatuz _Hobespenak -> Nabigazioa -> Web Itxurapena -> Ahalbidetu Netscape Pluginak (Flash plugina)_

![Disable flash support](http://imageshack.us/a/img443/556/5qr7.jpg)

 * Erabili Click2Flash plugina hautatuz _Hobespenak -> Luzapenak -> "WebKit Pluginak" agiritegia -> Ahalbidetu Flash Klikatzea_. Orain eskuz abiarazi behar duzu flash eduki bakoitza toki bakoitzean.

![Enable click2flash](http://imageshack.us/a/img545/3156/5pwu.jpg)

 * Erabili AdBlock iragarkiak iragazteko _Tresnak Menua-> AdBlock -> Gaitu AdBlock_. Zure iragazki zerrenda hutsik badago, sakatu _Aukerak_ iragazki harpidetzak gehitzeko edo zeure arauak sortzeko.

![Enable AdBlock](http://imageshack.us/a/img36/1952/rd4d.jpg)

### Entzun dut QupZilla-k beste nabigatzaileetatik lastermarkak inportatzea sostengatzen duela, baina ezin dut ezaugarri hau inon aurkitu.
Ezaugarri hau 1.0.0-rc1 bertsioan gehitu zen. Bertsio zahar bat erabiltzen ari bazara, mesedez eguneratu pakete ezargarriak jeitsiz github-etik edo zure banaketa biltegitik.   
Orduan Inportatu Lastermarkak aukera hemen aurkituko duzu _Agiria Menua -> Inportatu Lastermarkak..._ edo Lastermarka Kudeatzailean.
Inportazio laguntzaileak inportazio aurrerabidean zehar gidatuko zaitu.

**Oharra:** Lastermarka atzealdeak hobekuntza ugari izango ditu lastermarken kudeaketarako. Xehetasun gehiagorako ikusi [hemen](https://github.com/QupZilla/qupzilla/issues/458), mesedez.

### xyz guneak ezaugarri gutxiago eskaintzen ditu QupZilla-rekin beste nabigatzaileekin baino, aldatu daiteke Erabiltzaile Ordezkaria?
Horrek lagundu dezake, QupZilla-ren erabiltzaile ordezkaria aldatzen baduzu. QupZilla 1.1.8 bertsiotik hasita hobespenetan egin ahal izango duzu hori:

![Change user agent](http://imageshack.us/a/img197/7512/a2g9.jpg)

Gune bakoitzerako Erabiltzaile Ordezkari bat ere zehaztu daiteke:

![Change user agent](http://imageshack.us/a/img201/860/idgl.jpg)

### I have started QupZilla, but it looks very very different from screenshots (very ugly!).
You have probably downloaded tarball for other Linux distributions and executed QupZilla from it.   
You need to move files from `/usr/share/qupzilla` directory in tarball to (probably) `/usr/share/qupzilla` directory in your system.   
The exact path can be found directly from QupZilla: _Menu Help -> Informations about application -> Paths -> Data_   
After restart, it should be ok now.   
If you are not using tarball for other Linux distributions, please verify, that you did not forget to run make install.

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


    $HOME/username/.config/qupzilla/crashlog


However, this will only work, if QupZilla has been compiled with DEBUG support and with the GNU project debugger (gdb) installed. Please consult the documentation of your distribution.    
   
**Note:** Please remove `#` characters from your backtrace when you are pasting it into issue. Otherwise, you would reference issues with number following after `#` character.   
The best way to send backtraces would be to upload them at [gist](https://gist.github.com)
   
### I have successfully compiled QupZilla on FreeBSD, but when I tried to run it, only blank window appeared.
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