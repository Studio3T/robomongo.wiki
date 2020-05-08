The following instructions are only valid for Robomongo 0.8.x versions. Starting from 0.9.0 build scripts were rewritten from scratch. Please refer to the following documents:

1. [Building Robomongo 0.9.x for Mac OS X and Linux](https://github.com/paralect/robomongo/blob/master/docs/BuildingRobomongo.md) 
2. [Building Robomongo 0.9.x for Windows](https://github.com/paralect/robomongo/blob/master/docs/BuildingRobomongoOnWindows.md)

----

1. [Prerequisites For All Platforms](#prerequisites)
1. [Build for Linux](#build-for-linux)
   1. [Simple build](#linux-simple-build)
   1. [CMake arguments](#linux-cmake-arguments)
   1. [Explore output](#linux-explore)
1. [Build for Mac OS X](#build-for-mac)
   1. [Simple build](#mac-simple-build)
   1. [CMake arguments](#mac-cmake-arguments)
   1. [Explore output](#mac-explore)
1. [Build for Windows](#build-for-windows)
   1. [Simple build](#win-simple-build)
   1. [Explore output](#win-explore)

<a name="prerequisites"></a>
## Prerequisites for all platforms (Windows, Linux, Mac OS X)

1. [Qt 5](http://qt-project.org) &mdash; cross-platform application and UI framework. We recommend Qt 5.3 and above.
1. [CMake](http://www.cmake.org/) &mdash; cross-platform build system
1. [SCons](http://www.scons.org) &mdash; cross-platform software construction tool
1. [OpenSSL](http://www.openssl.org/) &mdash; OpenSSL is an open-source implementation of the SSL and TLS protocols.
1. Download and build [Robomongo Shell](https://github.com/paralect/robomongo-shell) (our fork of MongoDB). Refer to [Building Robomongo Shell document](https://github.com/paralect/robomongo/blob/master/docs/BuildingMongoDB.md).

Check that `qmake`, `cmake` and `scons` are in your `PATH` variable. The versions below were used to build the Robomongo 0.8.5 releases.

```bash
$ qmake --version
QMake version 3.0
Using Qt version 5.3.2
        
$ cmake --version
cmake version 3.0.2

$ scons --version
SCons by Steven Knight et al.:
	script: v2.3.4, 2014/09/27 12:51:43, by garyo on lubuntu
	engine: v2.3.4, 2014/09/27 12:51:43, by garyo on lubuntu
```

<a name="build-for-linux"></a>
## Build for Linux

Before building Robomongo, install `libssl-dev` (`openssl-devel` for RHEL Linux) package on your system.

<a name="linux-simple-build"></a>
#### Simple build

To build Robomongo, run the following commands:
```sh
$ mkdir target
$ cd target
$ cmake ..
$ make
$ make install
```

We are assuming, that `target` folder is inside Robomongo project's root:

```
/robomongo
  /build
  /docs
  ...
  /target     <--  This folder is ignored in .gitignore
  ...
```

But you can specify absolute path to your /robomongo folder:

    $ cmake /home/mike/projects/robomongo

<a name="linux-cmake-arguments"></a>
#### CMake arguments:

<table>
  <tr>
    <th>Argument</th>
    <th>Description</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td><code>-DCMAKE_BUILD_TYPE</code></td>
    <td>Build type: <code>Release</code> or <code>Debug</code></td>
    <td><code>Debug</code></td>
  </tr>
  <tr>
    <td><code>-DOS_ARC</code></td>
    <td>Architecture: <code>32</code> for i386, and <code>64</code> for x86_64 (AMD64). </td>
    <td>Current CPU architecture will be used.</td>
  </tr>
  <tr>
    <td><code>-DCMAKE_INSTALL_PREFIX</code></td>
    <td>Install location</td>
    <td><code>CMAKE_OUT/install</code></td>
  </tr>
</table>

The following command will build 64-bit Robomongo in release mode:

```
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DOS_ARC=64
```

<a name="linux-explore"></a>
#### Explore output

In `target/install` you can find `robomongo` executable.

### Build on debian

    apt-get install qt5-qmake libqt5core5a qtbase5-dev mongodb-dev libmongo-client-dev libboost-dev libpcre3-dev  libmozjs-24-dev qtbase5-dev-tools qt5-qmake qt5-default

<a name="build-for-mac"></a>
## Build for Mac OS X

<a name="mac-simple-build"></a>
#### Simple build

To build Robomongo, run the following commands:
```sh
$ mkdir target
$ cd target
$ cmake ..
$ make
$ make install
```

**Note.** 

If using a brew installed QT (or not standard  library install) do this before the ``` cmake .. ```

```export CMAKE_PREFIX_PATH=/usr/local/Cellar/qt5/VERSION(5.3.1)/lib/cmake```


We are assuming, that `target` folder is inside Robomongo project's root:

```
/robomongo
  /build
  /docs
  ...
  /target     <--  This folder is ignored in .gitignore
  ...
```

But you can specify absolute path to your /robomongo folder:

    $ cmake /home/mike/projects/robomongo

<a name="mac-cmake-arguments"></a>
#### CMake arguments:

<table>
  <tr>
    <th>Argument</th>
    <th>Description</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td><code>-DCMAKE_BUILD_TYPE</code></td>
    <td>Build type: <code>Release</code> or <code>Debug</code></td>
    <td><code>Debug</code></td>
  </tr>
  <tr>
    <td><code>-DOS_ARC</code></td>
    <td>Architecture: <code>32</code> for i386, and <code>64</code> for x86_64 (AMD64). </td>
    <td>Current CPU architecture will be used.</td>
  </tr>
  <tr>
    <td><code>-DCMAKE_INSTALL_PREFIX</code></td>
    <td>Install location</td>
    <td><code>CMAKE_OUT/install</code></td>
  </tr>
</table>

The following command will build 64-bit Robomongo in release mode:

```
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DOS_ARC=64
```

<a name="mac-explore"></a>
#### Explore output

In `target/install` you can find `Robomongo` executable.

<a name="build-for-windows"></a>
## Build for Windows

<a name="win-simple-build"></a>
#### Prerequisites

1. Microsoft Visual Studio 2010 or 2012
1. Install Visual C++ 2008 Redistributables (required by OpenSSL):
    http://www.microsoft.com/en-us/download/details.aspx?id=29
1. Install OpenSSL: https://slproweb.com/products/Win32OpenSSL.html
1. Python (required by SCons)
1. [Prerequisites For All Platforms](#prerequisites)

#### Simple build

To build Robomongo, run the following commands:
```sh
$ mkdir target
$ cd target
$ cmake ..
$ cmake --build . --target install --config Release
```

We are assuming, that `target` folder is inside Robomongo project's root:

```
/robomongo
  /build
  /docs
  ...
  /target     <--  This folder is ignored in .gitignore
  ...
```

But you can specify absolute path to your /robomongo folder:

    $ cmake "d:\Projects\Robomongo"

<a name="win-explore"></a>
#### Explore output

In `target/install` you can find `Robomongo` executable.

**Note.**

For Windows, SCons only comes with `scons.bat`, so you must use a shell that supports .bat files.