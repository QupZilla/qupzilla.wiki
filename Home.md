# QupZilla
![QupZilla Logo](https://github.com/nowrep/QupZilla/blob/master/src/data/icons/other/about.png?raw=true)  
QupZilla is a new, fast and secure open-source WWW browser. QupZilla is licensed under GPL version 3 or
 (at your option) any later version.  
This project has been started mainly for educational reasons to learn Qt/C++ basics.  
From the basic idea of writing an simple web browser it grew up in a every day usable very fast web browser. Though it cannot be a full replacement for big browsers like Firefox, it can be, and surely is, a fast & small alternative to quickly browse the web.  


It is developed by the project owner `nowrep <nowrep@gmail.com>` with help from other contributors, mainly in graphics and translations to foreign languages.

##QupZilla Features
With every version, QupZilla tries to include some new feature. At now, QupZilla implements all standard web browser features. In addition to this standard, there are a lot of interesting features too.  


+ Very fast startup - QupZilla is ready to use at lightning speed  
+ Very fast browsing - with QWebKit core, QupZilla renders pages in a moment  
+ SSL Certificate Manager - never lets you visit page with bad certificate without notification  
+ Cookies Manager - well-arranged cookies manager  
+ Browser Styling - with background picture choose, you can easily make your browser looks unique!  
+ Windows Aero - on Windows with Aero enabled, you can have browser with transparent background  
+ Cross Platform -support for all major platforms allows use it everywhere  
+ QupZilla doesn't use one registry entry on Windows, keep your register clean  

You can also use command line interface to interact with browser.  

    Usage: qupzilla [options] URL
    -h or -help                      print this message 
    -a or -authors                 print QupZilla authors 
    -v or -version                 print QupZilla version 
    -p or -profile=PROFILE   start with specified profile 
    -np or -no-plugins           start without plugins 
    -nt or --new-tab              open new tab
    -nw or --new-window           open new window
    -dm or --download-manager     show download manager

     Example: qupzilla http://www.google.com
              will run QupZilla with google.com page
              (or add tab with google.com if already running)

## Changelog
Actual version is 1.0.0 beta3, which is a third of betas before releasing stable 1.0.0 version. It brings new library, which contains history, bookmarks and rss feeds in single window. LocationBar is also rewritten in this version. It also brings big performance improvements regarding web icons.
QupZilla for Windows has been compiled with MSVC 2010.  


Read full [[Changelog]] here.

## Getting Involved
If you want to contribute to QupZilla in any way, feel free to mail me at <nowrep@gmail.com> to get access to repository.  


At the moment, I will be happy to found someone who can:  


+ test QupZilla on MAC platform  
+ tune the design including icons  
+ implement Windows7API Taskbar features  
+ and more...  


### Writing Plugins
QupZilla has own API for Plugins.  
Get more informations about [[Plugins]]