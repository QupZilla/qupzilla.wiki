Page translations: [[Пријаве грешака]] [[Akats Jakinarazpena]]

First let me thank you for downloading and trying QupZilla!

### **General**

Although QupZilla is considered to be stable, it might happen, that you experience a problem while using it under very individual conditions. If this is the case we kindly ask you to check the following points first, before you open an issue:

1. Make sure, that you have installed the latest QupZilla release (Version 1.8.5, released 12 December 2014).

2. Create a fresh profile (`Preferences->General->Profiles`), restart QupZilla and check if your issue still appears.

3. Ensure, that your issue is reproducible!

4. Have a look at the [[FAQ]] and check, if your issue is described here and provides you a proper solution.

5. Search within the already filed [issues](https://github.com/QupZilla/qupzilla/issues) for the same or a similar issue and a solution respectively.

If neither works, please open an issue [here](https://github.com/QupZilla/qupzilla/issues) and provide the following information:

### **What steps will reproduce the problem?**
To identify your problem quickly, please briefly describe the procedure and steps that will lead to your problem.

_Example description:_

1. Start QupZilla

2. Open link http://yourlink.xyz

3. Click on symbol ABC

4. QupZilla does not work as expected


### **What is the expected behaviour? What do you see instead?**
Please let us know, what should happen when you perform the action described above.

_Example:_
When clicking on symbol ABC, a window DEF should open. But nothing happens.

### **What version of the application are you using? Which operating system?**

Please select Help -> Configuration Information and paste the contents of this page into your bug report.

_Example:_

![Configuration Information](http://i.imgur.com/fSsYdIk.png)

### **Please provide any additional information below.**

It will help us also, if you run QupZilla in a terminal window and paste the output into the bug report.
For doing this please refer to the [[FAQ]] and have a look at the topics

- How can I get command line output in Windows?

- How can I debug QupZilla in case of crash?

To give us an idea, whether your issue is related to QupZilla, Qt or QtWebkit you might try to reproduce it with the QtTestBrowser. Please download the appropriate version:

[Windows](http://cloud.qupzilla.com/public.php?service=files&t=2a0214626c89a171d10e6a4ff8074b4e)

[Linux/ Qt4](http://cloud.qupzilla.com/public.php?service=files&t=e05650e3f9cf53343efcda2d3a01f1b1)

[Linux/ Qt5](http://cloud.qupzilla.com/public.php?service=files&t=15d78bb1cf2b813aa5a496c0a8b063a7)

Run the QtTestBrowser, follow the steps you have described above and let us know, if you are able to reproduce your issue with it - or not.

_Please note: The Linux/ Qt4 archive includes a QtTestBrowser binary in the \bin directory. In case, that this binary can not be executed, you will have to rebuild QtTestBrowser. You will get the following error, when you try to run it from a terminal window:_

`bash: ./QtTestBrowser: cannot execute binary file`

_The Linux/ Qt5 archive does not include a binary._

***

Our goal is to continuously improve QupZilla and of course give support to solve your issue quickly. The more and detailed information you provide the more quickly we are able to identify and solve your issue. Thank you for your cooperation.

***