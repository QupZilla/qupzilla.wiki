Page translations: [[FAQ (Spanish)]] [[FAQ (日本語)]]
### I have been told to look for a file in my profile directory. So where are all my profile data stored?
Please select the menu entry _Help -> Configuration Information_ and then scroll to the Paths section.

### I have bookmarked a page, the star icon is shining, but I cannot see the bookmark in the Menu or in the bookmark panel. 
When you add a bookmark from the star icon, it is automatically added to _unsorted bookmarks_ folder.   
You will find _unsorted bookmarks_ only in the library `(Ctrl+Shift+O)`.   
You can move the bookmark to other folder with the star icon or in the library.
      
### I cannot save any bookmark and my history is empty. What should I do?
At first, please check that you have installed the Qt SQLite plugin. On Debian, this package is called `libqt4-sql-sqlite`.
If you have it installed and you are still experiencing this issue, please run QupZilla from a terminal window and have a look at the output.   
If it contains something like   

    QSqlQuery::value: not positioned on a valid record   
    QSqlQuery::value: not positioned on a valid record

it seems that your profile database is broken. You can check it by some SQLite database viewer. If the database is empty, then you can recover it by creating new profile.   
If it doesn't help, please open an issue.
   
### QupZilla is using a lot % of my CPU. What can I do to cool it down?
Well, the problem with using excessive amount of processor time is very likely caused by some flash content running in the browser (most likely bad coded advertisement). You have 3 options to solve this:

 * Completely disable flash support by unchecking _Preferences -> Browsing -> Web Configuration -> Allow Netscape Plugins (Flash plugin)_

![Disable flash support](http://img687.imageshack.us/img687/7286/screenshot9c03f6bf.png)

 * Use the Click2Flash plugin by checking _Preferences -> Extensions -> folder "WebKit Plugins" -> Allow Click to Flash_. You will now have to manually start every flash content on a specific site.

![Enable click2flash](http://img805.imageshack.us/img805/1298/screenshot06d03be3.png)

 * Use AdBlock to filter adverts _Menu Tools -> AdBlock -> Enable AdBlock_. If your filters list is empty, update it by clicking the Update EasyList button.

![Enable AdBlock](http://img99.imageshack.us/img99/6968/screenshot86ee1ffa.png)

### I have heard that QupZilla supports importing bookmarks from other browsers, but I can't find this feature anywhere.
This feature has been added in version 1.0.0-rc1. If you are using older version, please upgrade it either by downloading installable packages from github or from your distributions repository.   
Then you will find the Import Bookmarks option in _Menu File -> Import Bookmarks..._ or in Bookmarks Manager.
The importing wizard will then guide you through the importing process.

**Note:** The bookmarks backend will undergo various improvements for handling bookmarks. For more details look [here](https://github.com/QupZilla/qupzilla/issues/458), please.

### Site xyz offers less features in QupZilla than in other browser, is it possbile to change User Agent?
You can change User Agent in QupZilla, but it is not possible from Preferences.   
You need to manually edit settings.ini file in your profile directory. Open `settings.ini` in your favourite text editor and find line with:

    [Web-Browser-Settings]

and append to next line this: _UserAgent=YourUserAgent version 0.1.2.3 /Linux_ . So it will look something like that:

    [Web-Browser-Settings]
    UserAgent=YourUserAgent version 0.1.2.3 /Linux
    allowFlash=true
    ...

Of course, change _YourUserAgent version 0.1.2.3 /Linux_ to your desired User Agent.

Starting with QupZilla version 1.1.8 you will be able to change the user agent in the preferences:

![Change user agent](http://img708.imageshack.us/img708/1700/screenshotbf6a46c4.png)

All users are encouraged to update QupZilla to the latest version available.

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

### How can I debug QupZilla in case of crash?
I assume you are using Linux and have _gdb_ installed:    
At first, you need to build QupZilla with debugging symbols. You will do it by adding `CONFIG += debug` into _src/defines.pri_ file.   
Then start debugging session:

    gdb ./path/to/your/compiled/qupzilla

You will get into _gdb_ prompt. Type:

    start

QupZilla now should be running. Make steps to reproduce crash and _gdb_ will inform you about that. Now type:

    backtrace

and you have backtrace of the crash that you can paste into issue.

Starting with version 1.3.0 QupZilla is able to generate a backtrace and to save it into a file when QupZilla crashes. However, this will only work, if QupZilla has been compiled with DEBUG support and with the GNU project debugger (gdb) installed. Please consult the documentation of your distribution.    
   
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
