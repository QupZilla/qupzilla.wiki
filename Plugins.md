## Plugins
QupZilla plugins are small dynamic loaded libraries (.so on *nix / .dll on windows) which can do a lot of various jobs.  
QupZilla plugins are classic [Qt Lower Level-API extensions](http://doc.qt.nokia.com/latest/plugins-howto.html#the-lower-level-api-extending-qt-applications).

## How to start
In order to write your first QupZilla plugin, you need to download source of the QupZilla version you are targeting. You can find it in [Downloads](https://github.com/nowrep/QupZilla/downloads) section.  
After that, you have tu build QupZilla in order to get *libqupzilla* to link your plugin against it. Generally, `qmake && make` should work for you.   
Of course, you need to have at least basic Qt/C++ skills to write a plugin.

##Plugins API
Every plugin needs to contain subclass of `PluginInterface` class. This class offers some pure virtual functions that are called directly from QupZilla. Global object `PluginProxy` offers some functions too, but mainly emits signals for plugins.   
   
For detailed information about available functions and signals, please see [[Plugins API]] page.

## Examples
As an example can serve [TestPlugin](https://github.com/nowrep/QupZilla/tree/master/src/plugins/TestPlugin). Everything is commented here, so please take a look at it first.

## Loading plugins
Plugins are loaded from predefined directories:   

 * DATADIR + /plugins (/usr/share/qupzilla/plugins on Linux, exe-location/plugins on Windows)
 * PROFILEDIR + /plugins (~/.qupzilla/plugins on Linux, somewhere-in-documents/.qupzilla/plugins on Windows)
 * Linux only: /usr/lib/qupzilla   

***  
Go back to [[Home]] page