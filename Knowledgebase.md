This is a collection of miscellaneous information about QupZilla and the Qt-framework.

# (1) Build the latest Qt-version from git

This chapter intends to collect instructions about building the latest Qt-version from git, and then building QupZilla against it.

Why?
----

Many website rendering issues seen with QupZilla can be attributed with old QtWebKit component version used by QupZilla (for example, coming from "stable" OS distribution). So, to get the best web support, one supposedly needs to run the latest Qt version which also includes the latest and greatest QtWebKit ("supposedly" because the latest version, especially git, may also have new bugs).

Building Qt
-----------

* http://qt-project.org/wiki/Building_Qt_5_from_Git

# (2) QupZilla versions and Qt dependencies

Windows
-------

All [Windows builds](http://www.qupzilla.com/download#windows) are using Qt-4.8.5 & QtWebKit-2.3 (537.21). It will probably stay the same until QupZilla switches to the [QtWebEngine](https://github.com/QupZilla/qupzilla/wiki/FAQ#13-will-qupzilla-support-the-blink-web-rendering-engine-used-in-chromium). The reason is that the Qt 5 Windows builds have issues with flash and probably with all NPAPI plugins. If this ever gets fixed, the Windows builds will be updated to use Qt 5. But for now, the current Qt 4 & QtWebKit 2.3 works the best.

Linux
-----

On Linux, QupZilla will use the system QtWebKit library. So if your system has an old QtWebKit from Qt 4.8 (534.34) installed, this old version will be used.

All packages provided on the [QupZilla ppa](https://launchpad.net/~nowrep/+archive/ubuntu/qupzilla) are currently build against Qt4. However, this will be probably changed starting with QupZilla version 1.8.6.