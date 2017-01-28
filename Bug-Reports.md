Page translations: [[Пријаве грешака]] [[Akats Jakinarazpena]]

First let me thank you for downloading and trying QupZilla!

### (1) **General**

Although QupZilla is considered to be stable, it might happen, that you experience a problem while using it under very individual conditions. If this is the case we kindly ask you to check the following points first, before you open an issue:

1. Make sure, that you have installed the latest QupZilla release.<br>
   For QtWebkit-Engine: Version 1.8.9, released November 11, 2015<br>
   For QtWebEngine:     Version 2.0.2, released October 24, 2016

2. Create a fresh profile (`Preferences->General->Profiles`), restart QupZilla and check if your issue still appears.

3. Ensure, that your issue is reproducible!

4. Have a look at the [[FAQ]] and check, if your issue is described here and provides you a proper solution.

5. Search within the already filed [issues](https://github.com/QupZilla/qupzilla/issues) for the same or a similar issue and a solution respectively.

If neither works, please open an issue [here](https://github.com/QupZilla/qupzilla/issues) and provide the following information:

### (2) **What steps will reproduce the problem?**
To identify your problem quickly, please briefly describe the procedure and steps that will lead to your problem.

_Example description:_

1. Start QupZilla

2. Open link http://yourlink.xyz

3. Click on symbol ABC

4. QupZilla does not work as expected


### (3) **What is the expected behaviour? What do you see instead?**
Please let us know, what should happen when you perform the action described above.

_Example:_
When clicking on symbol ABC, a window DEF should open. But nothing happens.

### (4) **What version of the application are you using? Which operating system?**

Please select Help -> Configuration Information and paste the contents of this page into your bug report.

_Example:_

![Configuration Information](http://i.imgur.com/F908PLU.png)

### (5) **Please provide any additional information below.**

It will help us also, if you run QupZilla in a terminal window and paste the output into the bug report.
For doing this please refer to the [[FAQ]] and have a look at the topics

- How can I get command line output in Windows?

- How can I debug QupZilla in case of crash?

To give us an idea, whether your issue is related to QupZilla, Qt or QtWebkit you might try to reproduce it with the QtTestBrowser. Please download the appropriate version:

**QtTestBrowser for:**

||||
|--------|-----------|------|
|[Windows](http://cloud.qupzilla.com/public.php?service=files&t=2a0214626c89a171d10e6a4ff8074b4e)|[Linux/ Qt4](http://cloud.qupzilla.com/public.php?service=files&t=e05650e3f9cf53343efcda2d3a01f1b1)|[Linux/ Qt5](http://cloud.qupzilla.com/public.php?service=files&t=15d78bb1cf2b813aa5a496c0a8b063a7)|

_Note: You might also try to reproduce your issue with another Qtwebkit-based browser, for example arora or rekonq. Please check, if your distribution provides this application in their repository._

Run the QtTestBrowser, follow the steps you have described above and let us know, if you are able to reproduce your issue with it - or not. In case, that your issue is reproducible with QtTestBrowser, it might be related to the Qt-framework. Continue with chapter (6), please.

_Please note: The Linux/ Qt4 archive includes a QtTestBrowser binary in the \bin directory. In case, that 
you get the following error, when you try to run it from a terminal window:_

`bash: ./QtTestBrowser: cannot execute binary file`

_you will have to rebuild the QtTestBrowser. The Linux/ Qt5 archive does not include a binary._

### (6) **Upstream Bugs**

After analyzing your issue we might come to the result, that you are affected by an upstream bug. In this case the root cause lies in the Qt framework.
We will not patch the Qt libraries to fix your specific issue, but we will file an upstream bug for it under the following circumstances:

* Your issue is 100% reproducible
* A detailed step-by-step procedure exists
* Your issue can be reproduced with [QtTestBrowser](http://cloud.qupzilla.com/public.php?service=files&t=15d78bb1cf2b813aa5a496c0a8b063a7)
* A recent Qt-version (currently 5.4) is affected

We want to make sure, that QupZilla users will not have to suffer from a poor browsing experience. Thus, we are interested in getting upstream bugs solved quickly. But we will have to enable the Qt-developers to find the reason for the specific issue. This makes a detailed and reproducible bug report mandatory.

The following table reveals the QupZilla issues and their corresponding upstream bug:

|QupZilla|Description|Upstream|Description|Status|Fixed|
|--------|-----------|--------|-----------|------|-----|
|[~~#1832~~](https://github.com/QupZilla/qupzilla/issues/1832)|~~Crash when laptop lid is closed.~~|[~~#42985~~](https://bugreports.qt.io/browse/QTBUG-42985)|~~Qt GUI application disappear or crash when no screens are available~~|Closed|5.5.0, 5.6.0 RC|
|[~~#1744~~](https://github.com/QupZilla/qupzilla/issues/1744)|~~Network access is disabled.~~|[~~#46323~~](https://bugreports.qt.io/browse/QTBUG-46323)|~~QNAM does not report correct NetworkAccessibility~~|Closed|5.5.2|
|[#1623](https://github.com/QupZilla/qupzilla/issues/1623)|Qupzilla unexpectedly terminated|[#45142](https://bugreports.qt.io/browse/QTBUG-45142)|Specific website makes QtTestBrowser crash|Reported||
|[~~#1605~~](https://github.com/QupZilla/qupzilla/issues/1605)|~~Qupzilla consumes insane amount of memory when searching on duckduckgo~~|[~~#44523~~](https://bugreports.qt.io/browse/QTBUG-44523)|~~qt5-webkit crashes when searching on duckduckgo~~|~~Solved~~|5.4.2|
|[#1596](https://github.com/QupZilla/qupzilla/issues/1596)|1.8.6 - CPU Usage High Percentages At Idle...|[#39475](https://bugreports.qt.io/browse/QTBUG-39475)|Flood of timer events with started QOrientationSensor|Reported||
|[#1561](https://github.com/QupZilla/qupzilla/issues/1561)|Java issue. Unable to type in fields|[#37732](https://bugreports.qt.io/browse/QTBUG-37732)|Java applet is not working|Reported||
|[~~#1557~~](https://github.com/QupZilla/qupzilla/issues/1557)|~~[Qt5] Application Layout still LTR even if it's language is RTL~~|[~~#43447~~](https://bugreports.qt.io/browse/QTBUG-43447)|~~loading qt_*.qm for RTL languages don't set layout direction to Qt::RightToLeft~~|~~Solved~~|5.5.0|
|[~~#1551~~](https://github.com/QupZilla/qupzilla/issues/1551)|~~Youtube html5 video flicker~~|[~~#43520~~](https://bugreports.qt.io/browse/QTBUG-43520)|~~Youtube HTML5 video flashes in inverted colors once per second~~|~~Solved~~|5.4.1|
|[#1506](https://github.com/QupZilla/qupzilla/issues/1506)|Flickering on Youtube like pages (top bar)|[#43339](https://bugreports.qt.io/browse/QTBUG-43339)|Fixed topbar of youtube web-page flickers while scrolling this page.|Reported||
|[~~#1505~~](https://github.com/QupZilla/qupzilla/issues/1505)|~~[Flash] Crash while jumping forward in a YouTube video~~|[~~#42190~~](https://bugreports.qt.io/browse/QTBUG-42190)|~~Crash while jumping forward in a YouTube video~~|~~Solved~~|5.4.0 RC|
|[#1498](https://github.com/QupZilla/qupzilla/issues/1498)|mouse cursror issues on websites & forms|[#39535](https://bugreports.qt.io/browse/QTBUG-39535)|Text cursor glitches|Reported||
|[~~#1484~~](https://github.com/QupZilla/qupzilla/issues/1484)|~~Keepassx Not Responding with 1.8.0~~|[~~#42209~~](https://bugreports.qt.io/browse/QTBUG-42209)|~~Qt does not set WM_NAME property~~|~~Solved~~|5.5.0 beta|
|[#1461](https://github.com/QupZilla/qupzilla/issues/1461)|Qt5 QupZilla HTML5 Video has no time length (Infinity:NaN:NaN:NaN)|[#39656](https://bugreports.qt.io/browse/QTBUG-39656)|Duration in the YoutubeView example is Infinity:NaN:NaN:NaN|Reported||
|[~~#1445~~](https://github.com/QupZilla/qupzilla/issues/1445)|~~Qupzilla is dead slow on scrolling some web pages~~|[~~#40559~~](https://bugreports.qt.io/browse/QTBUG-40559)|~~Scrolling lags/is unusable on uzbl github page~~|~~Solved~~|5.5.0|
|[~~#1444~~](https://github.com/QupZilla/qupzilla/issues/1444)|~~Bad arabic text rendering/formatting~~|[~~#35836~~](https://bugreports.qt.io/browse/QTBUG-35836)|~~Arabic text is badly broken~~|Closed|5.7.0 RC|
|[#1420](https://github.com/QupZilla/qupzilla/issues/1420)|Auto-scroll doesn't work when doing downward drag-select|[#40182](https://bugreports.qt.io/browse/QTBUG-40182)|Auto-scroll doesn't work when doing downward drag-select|Reported||
|[#1127](https://github.com/QupZilla/qupzilla/issues/1127)|Fullscreen not working - Youtube - html5|[#43625](https://bugreports.qt.io/browse/QTBUG-43625)|Fullscreen in HTML5 video players does not work|Reported||
|[~~#1038~~](https://github.com/QupZilla/qupzilla/issues/1038)|~~Copy and Paste into web forms broken~~|[~~#43149~~](https://bugreports.qt.io/browse/QTBUG-43149)|~~Cannot copy/ paste data from owncloud to Qt-applications~~|~~Solved~~|5.4.1|
|||||||

Thanks to all QupZilla users, who have reported or will report Qt-bugs upstream.

***

Our goal is to continuously improve QupZilla and of course give support to solve your issue quickly. The more and detailed information you provide the more quickly we are able to identify and solve your issue. Thank you for your cooperation.

***