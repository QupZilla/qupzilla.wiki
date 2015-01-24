This is a collection of miscellaneous information about QupZilla and the Qt-framework.

### (1) Build the latest Qt-version from git

This chapter intends to collect instructions about building the latest Qt-version from git, and then building QupZilla against it.

**Why?**

Many website rendering issues seen with QupZilla can be attributed with old QtWebKit component version used by QupZilla (for example, coming from "stable" OS distribution). So, to get the best web support, one supposedly needs to run the latest Qt version which also includes the latest and greatest QtWebKit ("supposedly" because the latest version, especially git, may also have new bugs).

**Building Qt**

* http://qt-project.org/wiki/Building_Qt_5_from_Git

### (2) QupZilla versions and Qt dependencies

**Windows**

All [Windows builds](http://www.qupzilla.com/download#windows) are using Qt-4.8.5 & QtWebKit-2.3 (537.21). It will probably stay the same until QupZilla switches to the [QtWebEngine](https://github.com/QupZilla/qupzilla/wiki/FAQ#13-will-qupzilla-support-the-blink-web-rendering-engine-used-in-chromium). The reason is that the Qt 5 Windows builds have issues with flash and probably with all NPAPI plugins. If this ever gets fixed, the Windows builds will be updated to use Qt 5. But for now, the current Qt 4 & QtWebKit 2.3 works the best.

**Linux**

On Linux, QupZilla will use the system QtWebKit library. So if your system has an old QtWebKit from Qt 4.8 (534.34) installed, this old version will be used.

All packages provided on the [QupZilla ppa](https://launchpad.net/~nowrep/+archive/ubuntu/qupzilla) are currently build against Qt4. However, this will be probably changed starting with QupZilla version 1.8.6.

The following table displays the available Qt- and QtWebkit-versions

|QupZilla|Qt|QtWebkit|Distribution|Remarks|
|--------|-----------|--------|-----------|------|
|1.8.5|5.4.0|538.1|openSuSE Tumbleweed||
|1.8.5|4.8.5|537.21|Windows||
|1.8.5|4.8.6|537.21|QupZilla ppa||
|1.8.4|4.8.1|534.34/2.2.1|Bodhi Linux 2.4.0|Based on Ubuntu 12.04 (precise)|
|1.6.0|5.2.1|537.21/2.3.2|Bodhi Linux 3.0.0|Based on Ubuntu 14.04 (trusty)|

### (3) Qt-Documentation

About current release 5.4

* [Release Plan](http://qt-project.org/wiki/Qt-5.4-release)
* [New Features](http://qt-project.org/wiki/New-Features-in-Qt-5.4)
* [Known Issues](http://qt-project.org/wiki/Qt540-KnownIssues)

About upcoming release 5.5

* [Release Plan](http://qt-project.org/wiki/Qt-5.5-release)
* [New Features](http://qt-project.org/wiki/New-Features-in-Qt-5.5)
