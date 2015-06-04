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
|1.8.6|5.4.1|538.1|[openSuSE Tumbleweed](https://build.opensuse.org/package/show?project=openSUSE%3AFactory&package=qupzilla)||
|1.8.6|4.8.5|537.21|Windows||
|1.8.6|4.8.6|537.21|[QupZilla ppa](https://launchpad.net/~nowrep/+archive/ubuntu/qupzilla)|vivid, utopic, trusty, precise|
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

### (4) HTML5-video support

To allow QupZilla to play HTML5-videos you will have to install the gstreamer-framework.

**openSUSE Tumbleweed** (it is highly recommended to take the packages from the Packman-repo)

`libgstreamer-0_10-0-0.10.36-101.6.i586`<br>
`python-gstreamer-0_10-0.10.22-12.6.i586`<br>
`gstreamer-0_10-plugins-qt-0.10.3-24.6.i586`<br>
`gstreamer-0_10-plugins-ugly-orig-addon-0.10.19-14.9.i586`<br>
`gstreamer-0_10-plugin-esd-0.10.31-85.35.i586`<br>
`gstreamer-0_10-plugins-ugly-lang-0.10.19-47.8.noarch`<br>
`gstreamer-0_10-plugins-base-lang-0.10.36-76.10.noarch`<br>
`gstreamer-0_10-utils-unversioned-0.10.36-101.6.i586`<br>
`gstreamer-0_10-plugins-good-0.10.31-85.35.i586`<br>
`gstreamer-0_10-plugins-ffmpeg-0.10.13-2000.25.i586`<br>
`gstreamer-0_10-plugins-vaapi-0.5.4-20.6.i586`<br>
`gstreamer-0_10-plugins-bad-0.10.23-172.4.i586`<br>
`gstreamer-0_10-utils-0.10.36-101.6.i586`<br>
`gstreamer-0_10-plugins-fluendo_mpegmux-0.10.4-46.23.i586`<br>
`gstreamer-0_10-plugins-bad-orig-addon-0.10.23-172.1.i586`<br>
`gstreamer-0_10-plugins-good-lang-0.10.31-85.35.noarch`<br>
`gstreamer-0_10-devel-0.10.36-101.6.i586`<br>
`gstreamer-0_10-plugins-base-0.10.36-76.10.i586`<br>
`gstreamer-0_10-plugins-fluendo_mpegdemux-0.10.71-2.26.i586`<br>
`gstreamer-0_10-0.10.36-101.6.i586`<br>
`gstreamer-0_10-lang-0.10.36-101.6.noarch`<br>
`gstreamer-0_10-plugins-fluendo_mp3-0.10.18-3.25.i586`<br>
`gstreamer-0_10-plugin-gnomevfs-0.10.36-76.10.i586`<br>
`gstreamer-0_10-plugins-bad-lang-0.10.23-172.4.noarch`<br>
`gstreamer-0_10-plugins-ugly-0.10.19-47.8.i586`<br>

**Debian**

`gstreamer0.10-alsa`<br>
`gstreamer0.10-chromaprint`<br>
`gstreamer0.10-dvswitch`<br>
`gstreamer0.10-fluendo-mp3`<br>
`gstreamer0.10-gconf`<br>
`gstreamer0.10-gnomevfs`<br>
`gstreamer0.10-gnonlin`<br>
`gstreamer0.10-hplugins`<br>
`gstreamer0.10-nice`<br>
`gstreamer0.10-plugins-bad`<br>
`gstreamer0.10-plugins-base`<br>
`gstreamer0.10-plugins-base-apps`<br>
`gstreamer0.10-plugins-good`<br>
`gstreamer0.10-plugins-ugly`<br>
`gstreamer0.10-pocketsphinx`<br>
`gstreamer0.10-pulseaudio`<br>
`gstreamer0.10-qapt`<br>
`gstreamer0.10-tools`<br>
`gstreamer0.10-x`<br>
`gstreamer1.0-alsa`<br>
`gstreamer1.0-clutter`<br>
`gstreamer1.0-crystalhd`<br>
`gstreamer1.0-fluendo-mp3`<br>
`gstreamer1.0-gnonlin`<br>
`gstreamer1.0-libav`<br>
`gstreamer1.0-nice`<br>
`gstreamer1.0-packagekit`<br>
`gstreamer1.0-plugins-bad`<br>
`gstreamer1.0-plugins-base`<br>
`gstreamer1.0-plugins-base-apps`<br>
`gstreamer1.0-plugins-good`<br>
`gstreamer1.0-plugins-ugly`<br>
`gstreamer1.0-pulseaudio`<br>
`gstreamer1.0-tools`<br>
`gstreamer1.0-vaapi`<br>
`gstreamer1.0-x`<br>
`gstreamer-tools`<br>

From Multimedia Main repository:

`gstreamer0.10-ffmpeg`<br>
`gstreamer0.10-plugins-really-bad`<br>
`gstreamer1.0-libav`<br>