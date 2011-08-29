## Plugins
QupZilla plugins are small dynamic loaded libraries (.so on *nix / .dll on windows) which can do a lot of various jobs from adding small tweaks to implement whole new download manager.  
QupZilla plugins are classic [Qt Low Level-API extensios](http://doc.qt.nokia.com/latest/plugins-howto.html#the-lower-level-api-extending-qt-applications).

## How to start
In order to write your first QupZill plugin, you need corresponding headers. If you don't need all headers, you can download the ones needed from repository, or simply you can download archives for your version.  


* [QupZilla headers v1.0.0-beta3](http://www.qupzilla.ic.cz/source/headers100b3.tar.gz)   
* [QupZilla headers v1.0.0-beta2](http://www.qupzilla.ic.cz/source/headers100b2.tar.gz)   
* [QupZilla headers v1.0.0-beta1](http://www.qupzilla.ic.cz/source/headers100b1.tar.gz)   
* [QupZilla headers v0.9.9](http://www.qupzilla.ic.cz/source/headers099.tar.gz)   
* [QupZilla headers v0.9.8](http://www.qupzilla.ic.cz/source/headers098.tar.gz)   


After that, you have to unpack headers to some folder, and this folder add to INCLUDE directory of your plugin.  
Thats all and you are ready to write first plugin :-)

## Examples
In this examples we will show how to write your QupZilla plugins.  


* [[Tutorial: HelloWorld]] - your first plugin  

***  
Go back to [[Home]] page