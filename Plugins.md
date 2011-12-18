## Plugins
QupZilla plugins are small dynamic loaded libraries (.so on *nix / .dll on windows) which can do a lot of various jobs starting from adding small tweaks up to implementing a completely new download manager.  
QupZilla plugins are classic [Qt Low Level-API extensions](http://doc.qt.nokia.com/latest/plugins-howto.html#the-lower-level-api-extending-qt-applications).

## How to start
In order to write your first QupZilla plugin, you need the corresponding header files. If you don't need all headers, you can download the ones needed from the repository, or you can simply download the archive for your version.  

* [QupZilla headers v1.1.0](http://www.qupzilla.co.cc/source/headers110.tar.gz)   
* [QupZilla headers v1.0.0-rc1](http://www.qupzilla.co.cc/source/headers100rc1.tar.gz)   
* [QupZilla headers v1.0.0-beta4](http://www.qupzilla.co.cc/source/headers100b4.tar.gz)   
* [QupZilla headers v1.0.0-beta3](http://www.qupzilla.co.cc/source/headers100b3.tar.gz)   


After that, you have to unpack the headers to some folder and add this folder to the INCLUDE directory of your plugin.  
Thats all and you are ready to write your first plugin :-)

## Examples
In this example we will show how to write your QupZilla plugin.  


* [[Tutorial: HelloWorld]] - your first plugin  

***  
Go back to [[Home]] page