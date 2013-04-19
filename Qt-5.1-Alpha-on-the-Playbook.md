This is a set of notes for building and deploying Qt 5.1 for the Playbook on a Linux machine. As of this writing, Qt 5.1 is in alpha. It is assumed that the BlackBerry Playbook OS NDK (currently at v2.1) is installed, and that the NDK environment is used while building:

`$ source /where/you/installed/the/ndk/bbndk-env.sh`

For building and deploying applications, QtCreator 2.7 is used.

More generic instructions are available on the Qt website:

[Building Qt5 for the Playbook](http://qt-project.org/wiki/Building-Qt5-for-the-Playbook)

[Building and Deploying Qt Apps to the Playbook](http://qt-project.org/wiki/Building_and_Deploying_Qt_Applications_to_the_Playbook)


**Building**
* Grab the [Qt 5.1 Source](http://download.qt-project.org/development_releases/qt/5.1/)
* Extract it somewhere and cd into it from a terminal with the bbndk environment
* **Do not do a top level configure**, instead build and make qtbase first:

`$ cd qtbase`

`$ ./configure -prefix /where/you/want/to/install/qt5 -device blackberry-playbook-armv7le -opengl es2 -nomake docs -nomake examples -nomake demos -nomake tests -opensource -confirm-license -release -no-neon -no-c++11`

`$ make && make install`