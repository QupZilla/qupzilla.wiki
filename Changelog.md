#QupZilla 0.9.x versions
##v0.9.8

##v0.9.7

##v0.9.6

##v0.9.5

##v0.9.4

##v0.9.3
- another stability improves  
- added autosaver in case of browser crash  
- improved saving and restoring sessions with multiple windows  

##v0.9.2
- lot of bugs fixed, including crash fixes  
- improved stability and speed of browser
- added source viewer (without highlighting for now)  
- added simple download manager  

##v0.9.1
- added bookmarks and history manager  
- added RSS Reader + indicator to location bar whether the page offers feeds  
- new design for Windows Vista/7

##v0.9.0
- first version written in C++, built with mingw32  
- almost all features from Python version implemented  
- finally fixed all problems relating to tabs  
- HTML5 supported from this version, including offline storage  
- cookies manager  

#QupZilla 0.x.x versions
Older versions of QupZilla has been written in Python with PyQt bindings.  
It was very uncomfortable to release Python source packed with Py2Exe to windows executable. Final package was very big (because it included Python interpret) and performance suffered for a browser usage. From the last Python version, the whole QupZilla has been rewritten to Qt C++, starting with 0.9.0 version.