This page describes one possible OpenSceneGraph (version 3.1.8 as of this writing) build config for the Playbook (Tablet OS 2.0.1)

***
* Get the source (from openscenegraph.com, github.com/openscenegraph, etc.) and extract/clone it to a directory

>     $ /home/user/osg-src

* I remove most plugins because they tend to require a lot of small fixes to compile with the Playbook. 
* My osg-src/src/osgPlugins/CMakeLists.txt looks like this:

         #---------------------------------------------------
         # OSG CMAKE SUPPORT
         # (C) by Michael Wagner, mtw@shared-reality.com 2005
         # (C) Eric Wing, Luigi Calori and Robert Osfield 2006-2007
         #---------------------------------------------------

         PROJECT(OSG_PLUGINS_MASTER)

         IF(NOT DYNAMIC_OPENSCENEGRAPH)
             ADD_DEFINITIONS(-DOSG_LIBRARY_STATIC)
         ENDIF()

         IF(NOT MSVC)
             SET(LIBRARY_OUTPUT_PATH "${LIBRARY_OUTPUT_PATH}/${OSG_PLUGINS}")
             SET(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_LIBRARY_OUTPUT_DIRECTORY}/${OSG_PLUGINS}")
         ENDIF()

         SET(CMAKE_SHARED_MODULE_PREFIX ${OSG_PLUGIN_PREFIX})

         IF(MSVC80 OR MSVC90)
             IF(NOT OSG_MSVC_GENERATE_PLUGINS_AND_WRAPPERS_MANIFESTS)
                 SET(CMAKE_MODULE_LINKER_FLAGS "${CMAKE_MODULE_LINKER_FLAGS} /MANIFEST:NO")
             ENDIF()
         ENDIF()

         SET(TARGET_DEFAULT_PREFIX "osgdb_")
         SET(TARGET_DEFAULT_LABEL_PREFIX "Plugins")
         SET(TARGET_COMMON_LIBRARIES
             OpenThreads
             osg
             osgDB
             osgUtil
         )

         ############################################################
         #
         #  NodeKit/Psudo loader plugins
         #
         ADD_SUBDIRECTORY(osga)
         ADD_SUBDIRECTORY(rot)
         ADD_SUBDIRECTORY(scale)
         ADD_SUBDIRECTORY(trans)
         ADD_SUBDIRECTORY(normals)
         ADD_SUBDIRECTORY(revisions)
         ADD_SUBDIRECTORY(view)
         ADD_SUBDIRECTORY(shadow)
         ADD_SUBDIRECTORY(terrain)

         ############################################################
         #
         #  Main native plugins
         #

         ADD_SUBDIRECTORY(osg)
         ADD_SUBDIRECTORY(ive)

         ############################################################
         #
         #  Shader plugins
         #

         ADD_SUBDIRECTORY(glsl)

         ############################################################
         #
         #  Image plugins
         #

         IF(JPEG_FOUND)
             ADD_SUBDIRECTORY(jpeg)
         ENDIF()

         IF(PNG_FOUND AND OSG_CPP_EXCEPTIONS_AVAILABLE)
             ADD_SUBDIRECTORY(png)
         ENDIF()


         ############################################################
         #
         #  3rd party 3d plugins
         #

         IF(ZLIB_FOUND)
             ADD_SUBDIRECTORY(gz)
         ENDIF()

         ADD_SUBDIRECTORY(tgz)

         IF(FREETYPE_FOUND)
             ADD_SUBDIRECTORY(freetype)
         ENDIF()

         IF(ZLIB_FOUND)
             ADD_SUBDIRECTORY(zip)
         ENDIF()



         ##########to get all the variables of Cmake
         #GET_CMAKE_PROPERTY(MYVARS VARIABLES)
         #FOREACH(myvar ${MYVARS})
         #    FILE(APPEND ${CMAKE_CURRENT_BINARY_DIR}/AllVariables.txt
         #        "${myvar} -->${${myvar}}<-\n"
         #    )
         #ENDFOREACH(myvar)

* The CheckAtomicOps.cmake module in osg-src/CMakeModules doesn't work as expected, so we edit it to force the usage of mutexes for atomic operation. This is what my CheckAtomicOps.cmake looks like:

         # Check for availability of atomic operations 
         # This module defines
         # OPENTHREADS_HAVE_ATOMIC_OPS

         OPTION(OPENTHREADS_ATOMIC_USE_MUTEX "Set to ON to force OpenThreads to use a mutex for Atmoic." ON)
         SET(_OPENTHREADS_ATOMIC_USE_GCC_BUILTINS 0)
         SET(_OPENTHREADS_ATOMIC_USE_MIPOSPRO_BUILTINS 0)
         SET(_OPENTHREADS_ATOMIC_USE_SUN 0)
         SET(_OPENTHREADS_ATOMIC_USE_WIN32_INTERLOCKED 0)
         SET(_OPENTHREADS_ATOMIC_USE_BSD_ATOMIC 0)
         SET(_OPENTHREADS_ATOMIC_USE_MUTEX 1)

* Open CMakeLists.txt in osg-src/OpenThreads and make modifications to force usage of pthreads if the platform is unix based (modifications around line 102):

         IF(ANDROID)
             SUBDIRS(pthreads)
         ELSEIF((QT4_FOUND OR Qt5Widgets_FOUND) AND BUILD_OPENTHREADS_WITH_QT)
             SUBDIRS(qt)
         ELSEIF(WIN32)
             # So I think Cygwin wants to use pthreads
             IF(CYGWIN)
                 SUBDIRS(pthreads)
             ELSE()
                 # Everybody else including Msys should probably go here
                 SUBDIRS(win32) 
                 # examples)
             ENDIF()
         ELSE()
             IF(UNIX)
                 SUBDIRS(pthreads)
             ENDIF()
         ENDIF()

***

* Now we need to make a bunch of changes to the source.
* Open osg-src/include/osg/Math. Replace the <cmath> and <cfloat> includes:

         #if defined(__QNXNTO__)   
            #include <math.h>
            #include <float.h>
         #else
            #include <cmath>
            #include <cfloat>
         #endif

* Scroll down to where the isNaN function is defined and add

         #elif defined(__QNXNTO__)
             inline bool isNaN(float v) { return isnan(v); }
             inline bool isNaN(double v) { return isnan(v); }


***

* Add the BlackBerry NDK environment to your shell

>     $ source /home/user/bbndk/bbndk-env.sh

* Create a build directory

>     $ mkdir /home/user/osg-build

* Run CMake from the build directory

>     $ cmake-gui ../osg-src

* Press Configure and choose "Specify options for cross compiling"
* cmake should fill in _Compilers- with paths to the bbndk's qcc and _Find Program/Library/Include_ with the root directory of the bbndk. Ensure that Program/Library/Include Modes are all "Search only in Target Root"
* Press Finish
* CMake will try configuring some stuff and fail (it fails while trying to check if the compiler supports C++). We need to set up specific paths and options here before configuration works.
* Check the Advanced checkbox (next to the Search text input)
* Set/adjust the following options

>     CMAKE_INSTALL_PREFIX : /your/install/path
>     CMAKE_BUILD_TYPE: Release
>     CMAKE_CXX_FLAGS: -Vgcc_ntoarmv7le -lang-c++ -fstack-protector -fstack-protector-all -Wno-psabi -Wall -W -D_REENTRANT
>     CMAKE_C_FLAGS: -Vgcc_ntoarmv7le -fstack-protector -fstack-protector-all -Wno-psabi -Wall -W -D_REENTRANT
>     CMAKE_EXE_LINKER_FLAGS: -Wl,-rpath-link,/home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/lib -Wl,-rpath-link,/home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/usr/lib -Wl,-O1
>     CMAKE_MAKE_PROGRAM: /home/preet/Dev/env/sys/bbndk-2.1.0/host/linux/x86/usr/bin/make
>     CMAKE_NM: /home/preet/Dev/env/sys/bbndk-2.1.0/host/linux/x86/usr/bin/ntoarmv7-nm
>     CMAKE_OBJCOPY: /home/preet/Dev/env/sys/bbndk-2.1.0/host/linux/x86/usr/bin/ntoarmv7-objcopy
>     CMAKE_OBJDUMP: /home/preet/Dev/env/sys/bbndk-2.1.0/host/linux/x86/usr/bin/ntoarmv7-objdump
>     CMAKE_SHARED_LINKER_FLAGS: -Wl,-rpath-link,/home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/lib -Wl,-rpath-link,/home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/usr/lib -Wl,-O1
>     CMAKE_STRIP: /home/preet/Dev/env/sys/bbndk-2.1.0/host/linux/x86/usr/bin/ntoarmv7-strip
>     CMAKE_UNAME: (left alone)

* Hit Configure again. CMake will report new errors. Set the following options:

>     BUILD_OSG_APPLICATIONS: NO
>     FREETYPE_INCLUDE_DIR_freetype2: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/usr/include/freetype2
>     FREETYPE_INCLUDE_DIR_ft2build: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/usr/include
>     FREETYPE_LIBRARY: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/usr/lib/libfreetype.so
>     JPEG_INCLUDE_DIR: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/usr/include
>     JPEG_LIBRARY: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/lib/libjpeg.so
>     LIBXML2_INCLUDE_DIR: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/usr/include
>     LIBXML2_LIBRARIES: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/usr/lib/libxml2.so
>     OPENGL_INCLUDE_DIR: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/usr/include/GLES2
>     OPENGL_egl_LIBRARY: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/usr/lib/libEGL.so
>     OPENGL_gl_LIBRARY: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/usr/lib/libGLESv2.so
>     OSG_GL1_AVAILABLE: NO
>     OSG_GL2_AVAILABLE: NO
>     OSG_GL3_AVAILABLE: NO
>     OSG_GLES1_AVAILABLE: NO
>     OSG_GLES2_AVAILABLE: YES
>     OSG_GL_DISPLAYLISTS_AVAILABLE: NO
>     OSG_GL_FIXED_FUNCTION_AVAILABLE: NO
>     OSG_GL_LIBRARY_STATIC: NO
>     OSG_GL_MATRICES_AVAILABLE: NO
>     OSG_GL_VERTEX_ARRAY_FUNCS_AVAILABLE: NO
>     OSG_GL_VERTEX_FUNCS_AVAILABLE: NO
>     OSG_USE_QT: NO
>     OSG_WINDOWING_SYSTEM: None
>     ZLIB_INCLUDE_DIR: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/usr/include
>     ZLIB_LIBRARY: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/usr/lib/libz.so

* Press Configure again. Fill out more options.

>     PNG_LIBRARY: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/armle-v7/usr/lib/libpng.so
>     PNG_PNG_INCLUDE_DIR: /home/preet/Dev/env/sys/bbndk-2.1.0/target/qnx6/usr/include

* Press Configure one last time, and then Generate
* Close the CMake-gui dialog
* In the build directory, run (make sure the blackberry ndk environment is set)
>     $ make