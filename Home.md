# QupZilla
![QupZilla Logo](https://github.com/nowrep/QupZilla/blob/master/src/data/icons/other/about.png?raw=true)  
QupZilla is a new, fast and secure open-source WWW browser. QupZilla is licensed under GPL version 3 or
 (at your option) any later version.  
This project has been started mainly for educational reasons to learn Qt/C++ basics.  
From the basic idea of writing a simple web browser it grew up to an every day usable very fast web browser. Though it cannot be a full replacement for big browsers like Firefox. However it can be, and surely is, a fast & small alternative to quickly browse the web.  


QupZilla is developed and maintained by the project owner `David Rosca <nowrep@gmail.com>` with help from other contributors, mainly in graphics and translations to foreign languages.

##QupZilla Features
With every version, QupZilla is trying to include new features. Currently QupZilla implements all standard web browser features. In addition to this, QupZilla provides a lot of interesting features like  


+ Very fast startup - QupZilla is ready to use at lightning speed  
+ Very fast browsing - with QWebKit core, QupZilla renders pages in a moment  
+ SSL Certificate Manager - never lets you visit pages with bad certificates without notification  
+ Search Engines Manager - with OpenSearch support and suggestions  
+ Browser Themes - with themes support, you can easily make your browser look unique!  
+ Speed Dial - access your favourite pages easily
+ Windows 7 API - QupZilla is using Windows 7 TaskBar JumpLists and background blur  
+ Cross Platform - supports for all major platforms and allows to use it everywhere  
+ QupZilla does not use even one registry entry on Windows, thus is keeping your registry clean!  

You can also use a command line interface to interact with QupZilla.  

    Usage: qupzilla [options] URL

    QupZilla options:
      -h or --help                    print this message 
      -a or --authors                 print QupZilla authors 
      -v or --version                 print QupZilla version 

      -p or --profile=PROFILE         start with specified profile 
      -np or --no-plugins             start without plugins 

    Options to control running QupZilla:
      -nt or --new-tab               open new tab
      -nw or --new-window            open new window
      -pb or --private-browsing      start private browsing
      -dm or --download-manager      show download manager

     Example: qupzilla http://www.google.com
              will run QupZilla with google.com page
              (or add tab with google.com if already running)

## Changelog
Current version is 1.1.0, which is a first stable version. This version adds, among other things, Speed Dial.
QupZilla for Windows has been compiled with MSVC 2008.  


Read full [[Changelog]] here.

## Getting Involved
If you want to contribute to QupZilla in any way, feel free to contact me at <nowrep@gmail.com> for information or just fork me :-)  


At the moment, I will be happy to find someone who can:  


+ test QupZilla on MAC platform  
+ add new translations ([see](https://github.com/nowrep/QupZilla/wiki/Translating) for more information)  
+ add new themes ([see](https://github.com/nowrep/QupZilla/wiki/Themes) for more information)  
+ implement Windows7API Taskbar features  
+ and more...  


### Writing Plugins
QupZilla has its own API for Plugins.  
Get more information about [[Plugins]]