## Tutorial: HelloWorld Plugin
In this tutorial we will show how to write and compile your first plugin.  
**HelloWorld.pro**
```QT += network webkit
TEMPLATE      = lib
CONFIG       += plugin
TARGET        = HelloWorld
SOURCES += helloworld.cpp
HEADERS += helloworld.h
RESOURCES += data.qrc
```
**helloworld.h**
```
#ifndef TESTPLUGIN_H
#define TESTPLUGIN_H
#include "plugininterface.h"

#include <QLabel>
#include <QMessageBox>
#include <QWebElement>

class TestPlugin : public QObject, public PluginInterface
{
    Q_OBJECT
    Q_INTERFACES(PluginInterface)

public:
    QString pluginName() { return tr("Example Plugin"); }
    QString pluginInfo() { return tr("Example minimal plugin"); }
    QString pluginDescription() { return tr("Very simple minimal plugin example"); }
    QString pluginVersion() { return "0.0.1"; }
    QString pluginAuthor() { return "nowrep <nowrep@gmail.com>"; }
    void init(QString sPath);
    bool testPlugin();

    QTranslator* getTranslator(QString locale);
    QIcon pluginIcon() { return QIcon(":/qupzilla.png"); }
    bool hasSettings() { return true; }
    void showSettings();

    void populateWebViewMenu(QMenu *menu, QWebView *view, QWebHitTestResult r);
    void populateHelpMenu(QMenu *menu);
    void populateToolsMenu(QMenu *menu);

private slots:
    void actionSlot();
private:
    QString settingsPath;
};

#endif // TESTPLUGIN_H

```
... this page is still in development ...  

***
Go back to [[Plugins]]  
Go to [[Home]] page