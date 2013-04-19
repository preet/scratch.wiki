This is a set of notes for building and deploying Qt 5.1 for the Playbook on a Linux machine. As of this writing, Qt 5.1 is in alpha. It is assumed that the BlackBerry Playbook OS NDK (currently at v2.1) is installed, and that the NDK environment is used while building:

>     $ source /where/you/installed/the/ndk/bbndk-env.sh

For building and deploying applications, QtCreator 2.7 is used.

More generic instructions are available on the Qt website:

[Building Qt5 for the Playbook](http://qt-project.org/wiki/Building-Qt5-for-the-Playbook)

[Building and Deploying Qt Apps to the Playbook](http://qt-project.org/wiki/Building_and_Deploying_Qt_Applications_to_the_Playbook)

**Building**
* Grab the [Qt 5.1 Source](http://download.qt-project.org/development_releases/qt/5.1/)
* Extract it somewhere and cd into it from a terminal with the bbndk environment
* **Do not do a top level configure**, instead build and make qtbase first

>     $ cd qtbase
>     $ source /where/you/installed/the/ndk/bbndk-env.sh
>     $ ./configure -prefix /where/you/want/to/install/qt5 -device blackberry-playbook-armv7le -opengl es2 -nomake docs -nomake examples -nomake demos -nomake tests -opensource -confirm-license -release -no-neon -no-c++11
>     $ make && make install

* Now you need to build some additional qt5 modules:
* _qtjsbackend_
* _qtxmlpatterns_
* _qtdeclarative (this is QtQuick 2)_
* _qtgraphicaleffects_
* _qtsensors [optional]_
* _qtmultimedia [optional / doesn't build at the time of writing, probably wont be fixed for Playbook OS]_
* _qtscript [optional for QtQuick 1]_
* _qtquick1 [optional for legacy QtQuick 1]_



* Export the path to the new qtbase install you just made, then cd into any modules you want and build and install them

>     $ export PATH=/where/you/installed/qt5/bin:$PATH
>     $ qmake && make && make install


**Adding Kit to QtCreator 2.7**
* Open up QtCreator
* Tools > Options
* Build and Run Section
* Qt Versions Tab
* Click Add... 
*    Locate the qmake you just built
*    Version name: something like "Qt 5.1 Alpha - Playbook Device"
*    BlackBerry Native SDK: "/where/you/installed/BBNDK"
* Kits Tab
* Click Add... 
*    Name: something like "Playbook Device (Qt 5.1 Alpha)"
*    Device type: BlackBerry Device
*    Device: BlackBerry Device
*    Compiler: GCC
*    Debugger: "/where/you/installed/BBNDK/host/linux/x86/usr/bin/ntoarm-gdb"
*    Qt version: What you created earlier in Qt Versions (Qt 5.1 Alpha - Playbook Device)
*    Qt mkspec: (empty)
* Click Apply, exit with OK
