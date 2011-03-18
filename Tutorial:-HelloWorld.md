## Tutorial: HelloWorld Plugin
In this tutorial we will show how to write and compile your first plugin.  
```QT += network webkit
TEMPLATE      = lib
CONFIG       += plugin
TARGET        = HelloWorld
SOURCES      += helloworld.cpp
HEADERS      += helloworld.h
RESOURCES    += data.qrc
```
**HelloWorld.pro**
```cpp
#ifndef HELLOWORLD_H
#define HELLOWORLD_H
#include "plugininterface.h"

#include <QLabel>
#include <QMessageBox>
#include <QWebElement>

class HelloWorld : public QObject, public PluginInterface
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

#endif // HELLOWORLD_H
```
**helloworld.h**  
```cpp
#include "helloworld.h"

void HelloWorld::init(QString sPath)
{
    settingsPath = sPath;
}

bool HelloWorld::testPlugin()
{
    return true;
}

QTranslator* HelloWorld::getTranslator(QString locale)
{
    QTranslator* translator = new QTranslator();
    translator->load(":/"+locale);
    return translator;
}

void HelloWorld::showSettings()
{
    QWidget* widget = new QWidget();
    new QLabel("HelloWorld Plugin v0.0.1", widget);
    widget->resize(200,200);
    widget->setAttribute(Qt::WA_DeleteOnClose);
    widget->setWindowModality(Qt::WindowModal); //As the preferences window is modal too
    widget->setWindowTitle("HelloWorld Plugin Settings");
    widget->setWindowIcon(pluginIcon());
    widget->show();
}

void HelloWorld::populateWebViewMenu(QMenu *menu, QWebView *view, QWebHitTestResult r)
{
    Q_UNUSED(view)
    QString title;
    if (!r.imageUrl().isEmpty())
        title += " on image";
    if (!r.linkUrl().isEmpty())
        title += " on link";
    QWebElement element = r.element();
       if (!element.isNull() && (element.tagName().toLower() == "input" || element.tagName().toLower() == "textarea"))
           title += " on input";
    menu->addAction(tr("My first plugin action") + title, this, SLOT(actionSlot()));
}

void HelloWorld::populateHelpMenu(QMenu *menu)
{
    menu->addAction(tr("My first plugin action"), this, SLOT(actionSlot()));
}

void HelloWorld::populateToolsMenu(QMenu *menu)
{
    menu->addAction(tr("My first plugin action"), this, SLOT(actionSlot()));
}

void HelloWorld::actionSlot()
{
    QMessageBox::information(0, tr("Hello World"), tr("First plugin action works :-)"));
}

//Export plugin macro
Q_EXPORT_PLUGIN2(ExamplePlugin, TestPlugin)

```
**helloworld.cpp**  

I am going to describe the whole code now.  

... this page is still in development ...  

***
Go back to [[Plugins]]  
Go to [[Home]] page