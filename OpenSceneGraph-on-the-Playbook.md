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


* Add the BlackBerry NDK environment to your shell

>     $ source /home/user/bbndk/bbndk-env.sh

* Create a build directory

>     $ mkdir /home/user/osg-build



* Run CMake from the build directory

>     $ cmake-gui ../osg-src

* Press Configure and use Unix Native 
* Check the Advanced checkbox (next to the Search text input)
* Set/adjust the following options

>     CMAKE_INSTALL_PREFIX : /your/install/path
>     CMAKE_BUILD_TYPE: RelWithDebInfo (or Debug, Release)
>     OPENGL_INCLUDE_DIR: add path to /GL3/gl3.h if its not in /usr/include
>     OSG_GL1_AVAILABLE: NO
>     OSG_GL2_AVAILABLE: NO
>     OSG_GL3_AVAILABLE: YES
>     OSG_GLES1_AVAILABLE: NO
>     OSG_GLES2_AVAILABLE: NO
>     OSG_GL_DISPLAYLISTS_AVAILABLE: NO
>     OSG_GL_FIXED_FUNCTION_AVAILABLE: NO
>     OSG_GL_LIBRARY_STATIC: NO
>     OSG_GL_MATRICES_AVAILABLE: NO
>     OSG_GL_VERTEX_ARRAY_FUNCS_AVAILABLE: NO
>     OSG_GL_VERTEX_FUNCS_AVAILABLE: NO

* Press Configure again
* Press Generate
* Close the CMake-gui dialog
* In the build, run
>     $ make && make install