## Tutorial: HelloWorld Plugin
In this tutorial we will show how to write and compile your first plugin.  
**HelloWorld.pro**
```
QT += network webkit
TEMPLATE      = lib
CONFIG       += plugin
TARGET        = HelloWorld
SOURCES += helloworld.cpp
HEADERS += helloworld.h
RESOURCES += data.qrc
```
... this page is still in development ...  

***
Go back to [[Plugins]]  
Go to [[Home]] page