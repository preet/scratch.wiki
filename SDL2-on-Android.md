This page describes one possible OpenSceneGraph (version 3.1.8 as of this writing) build config for Linux that builds OSG only against OpenGL 3 (no deprecated functionality).

This page describes how to build SDL2 as a standalone shared library for Android. These instructions work for SDL 2.0.4.x (unstable)

***
* Clone the source somewhere (https://www.libsdl.org/hg.php)

>     $ hg clone http://hg.libsdl.org/SDL

* Copy the ```android-project``` directory somewhere outside of the cloned SDL directory

>     $ cd SDL
>     $ cp -r android-project ../SDLAndroidBuild

* Copy the SDL directory within the jni folder in this new directory (its a bit weird)

>     $ cd ..
>     $ cp -r SDL SDLAndroidBuild/jni

* Run ndk-build in SDLAndroidBuild
* Shared libraries for all architectures should be output in SDLAndroidBuild/libs
* Headers can be copied directly from the original SDL source directory
* Example setup

>     $ mkdir -p build_env/sdl2/include/SDL2
>     $ cp -r SDLAndroidBuild/libs build_env/sdl2
>     $ cp -r SDL/include build_env/sdl2/include/SDL2