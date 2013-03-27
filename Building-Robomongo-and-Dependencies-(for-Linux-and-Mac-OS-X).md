### Table of Contents

1. [Introduction](#intro)
1. [Prepare `libs` folder](#prepare_libs)
   1. [Structure of `libs` folder](#libs_folder)
   1. [Structure of specific `libs` folder](#specific_libs)
   1. [Example `libs` folder structure](#specific_libs_example)
1. [Building MongoDB](#building_mongodb)
   1. [Prerequisites](#mongodb_prereq)
   1. [Download MongoDB sources](#mongodb_download)
   1. [Build MongoDB](#build_mongodb)
   1. [Explore output](#mongodb_output)
1. [Building SpiderMonkey](#building_sm)
1. [Building Robomongo Deps libs](#building_robodeps)
   1. [Prerequisites](#robodeps_prereq)
   1. [Download Robomongo Deps](#robodeps_download)
   1. [Build all Robomongo Deps](#robodeps_build)
   1. [Build scripts reference](#robodeps_scripts)
   1. [Explore output](#robodeps_out)
1. [Picking dependencies](#picking_deps)
1. [Building Robomongo](#building_robo)
   1. [Prerequisites](#robo_prereq)
   1. [Build Robomongo](#robo_build)
   1. [Run Robomongo](#robo_run)

# <a name="intro"></a>Introduction

Right now there is no single build script or makefile to build Robomongo. Build process is hard and cumbersome. I'm going to document current manual process that is used to build Robomongo from scratch, in order to provide community with overview of currently required steps. I'm also hoping that this process will be improved in the same way as MongoDB did starting from 2.0 (before 2.0 several dependencies were required to be built separately, like boost and SpiderMonkey).

This steps can be used as a reference to implement automated build script. Because 4 from 6 dependencies that are used by Robomongo are taken from MongoDB, it seems natural to use SCons as a construction tool. I'm not familiar very much with SCons, help from community would be very nice.

# <a name="prepare_libs"></a>Prepare `libs` folder

By default libraries are searched in `libs` folder, right in the root of Robomongo sources. But you can customize this location with build scripts (discussed later).

## <a name="libs_folder"></a>Structure of `libs` folder

### <a name="libs_folder_linux"></a>Linux

<table>
  <tr>
    <th>Subfolder</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>unix-i386-debug</code></td>
    <td>Linux i386 (x86) compiled libs, with debug symbols</td>
  </tr>
  <tr>
    <td><code>unix-i386-release</code></td>
    <td>Linux i386 (x86) compiled libs, release version</td>
  </tr>
  <tr>
    <td><code>unix-amd64-debug</code></td>
    <td>Linux AMD64 (x86_64) compiled libs, with debug symbols</td>
  </tr>
  <tr>
    <td><code>unix-amd64-release</code></td>
    <td>Linux AMD64 (x86_64) compiled libs, release version</td>
  </tr>
</table>

### <a name="libs_folder_mac"></a>Mac OS X

<table>
  <tr>
    <th>Subfolder</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>mac-i386-debug</code></td>
    <td>Mac OS X i386 (x86) compiled libs, with debug symbols</td>
  </tr>
  <tr>
    <td><code>mac-i386-release</code></td>
    <td>Mac OS X i386 (x86) compiled libs, release version</td>
  </tr>
  <tr>
    <td><code>mac-amd64-debug</code></td>
    <td>Mac OS X AMD64 (x86_64) compiled libs, with debug symbols</td>
  </tr>
  <tr>
    <td><code>mac-amd64-release</code></td>
    <td>Mac OS X AMD64 (x86_64) compiled libs, release version</td>
  </tr>
</table>

I will refer further to specific libs folder (i.e. /path/to/libs/mac-amd64-debug) as `$ROBO_LIBS`.

## <a name="specific_libs"></a>Structure of specific `libs` folder (i.e. $ROBO_LIBS)

There are 6 libraries, that are required by Robomongo:

<table>
  <tr>
    <th>Subfolder</th>
    <th>Project</th>
    <th>Donor of compiled libs</th>
  </tr>
  <tr>
    <td><code>boost</code></td>
    <td>Boost libs</td>
    <td>MongoDB</td>
  </tr>
  <tr>
    <td><code>js</code></td>
    <td>SpiderMonkey 1.7</td>
    <td>MongoDB</td>
  </tr>
  <tr>
    <td><code>mongoclient</code></td>
    <td>mongoclient library</td>
    <td>MongoDB</td>
  </tr>
  <tr>
    <td><code>pcre</code></td>
    <td>PCRE 8.3</td>
    <td>MongoDB</td>
  </tr>
  <tr>
    <td><code>qjson</code></td>
    <td>QJson library</td>
    <td>robomongo-deps</td>
  </tr>
  <tr>
    <td><code>qscintilla</code></td>
    <td>QScintilla library</td>
    <td>robomongo-deps</td>
  </tr>
</table>

## <a name="specific_libs_example"></a>Example `libs` folder structure 

Here is an example of `libs` folder structure. You also can refer to existing `libs` folder in the sources.

<pre>
  libs/
  |- unix-amd64-debug/
     |- boost/
     |- js/
     |- mongoclient/
     |- pcre/
     |- qjson/
     |- qscintilla/
  |- unix-amd64-release/
     |- boost/
     |- js/
     |- mongoclient/
     |- pcre/
     |- qjson/
     |- qscintilla/
  |- unix-i386-debug/
     |- ...
  |- unix-i386-release/
     |- ...
</pre>

# <a name="building_mongodb"></a>Building MongoDB

MongoDB is a main donor of various compiled dependencies for Robomongo. Among them are `boost`, `SpiderMonkey`, `mongoclient` and `PCRE`. We are using MongoDB's Scons scripts in order to build mentioned libraries for all major platforms.

### <a name="mongodb_prereq"></a>Prerequisites

1. [SCons](http://www.scons.org) &mdash; software construction tool

### <a name="mongodb_download"></a>Download MongoDB sources

    $ git clone git://github.com/mongodb/mongo.git
    $ cd mongo
    $ git checkout r2.4.0-rc0

Note checkout to `r2.4.0-rc0` revision. This is important, because we depend on several MongoDB source files. What's worse is that we also required to do some modifications to this files (you do not need to do any modifications, as long as you stick to currently supported revision - `r2.4.0-rc0`). 

### <a name="build_mongodb"></a>Build MongoDB

Here is a simplest possible way to build all required by Robomongo dependencies:

    $ scons mongod mongoclient --usesm

This will build two MongoDB's targets: `mongod` and `mongoclient` in debug mode. Here are the most important switches:

<table>
  <tr>
    <td><code>--usesm</code></td>
    <td>Build with SpiderMonkey (instead of default V8). This option is required by Robomongo</td>
  </tr>
  <tr>
    <td><code>--d</code></td>
    <td>debug build; all this does is turn optimization off</td>
  </tr>
  <tr>
    <td><code>--dd</code></td>
    <td>debug build with _DEBUG defined (extra asserts, checks, etc.)</td>
  </tr>
  <tr>
    <td><code>--release</code></td>
    <td>release build</td>
  </tr>
  <tr>
    <td><code>--32</code></td>
    <td>force 32 bit</td>
  </tr>
  <tr>
    <td><code>--64</code></td>
    <td>force 64 bit</td>
  </tr>
  <tr>
    <td><code>--clean</code></td>
    <td>cleans the target specified</td>
  </tr> 
  <tr>
    <td><code>-j(NUM)</code></td>
    <td>number of jobs used to perform build. Make it equal to number of CPU cores you have</td>
  </tr> 
</table>

For documentation of supported scons targets and switches refer to [SCons and MongoDB](http://www.mongodb.org/about/contributors/scons/). For detailed documentation on how to build MongoDB, refer to [Build for Linux](http://www.mongodb.org/about/tutorial/build-mongodb-on-linux/)

### <a name="mongodb_output"></a>Explore output 

<table>
  <tr>
    <th>Build type</th>
    <th>Linux output folder</th>
    <th>Mac OS X output folder</th>
  </td>
  <tr>
    <td>32-bit debug build</td>
    <td>
       <code>./build/linux2/32/usesm</code> or <br/> 
       <code>./build/linux2/32/d/usesm</code> or <br/> 
       <code>./build/linux2/32/dd/usesm</code>
    </td>
    <td>
       <code>./build/darwin/32/usesm</code> or <br/>
       <code>./build/darwin/32/d/usesm</code> or <br/>
       <code>./build/darwin/32/dd/usesm</code>
    </td>
  </tr>
  <tr>
    <td>32-bit release build</td>
    <td><code>./build/linux2/32/release/usesm</code></td>
    <td><code>./build/darwin/32/release/usesm</code></td>
  </tr>
  <tr>
    <td>64-bit debug build</td>
    <td>
       <code>./build/linux2/64</code> or <br/> 
       <code>./build/linux2/64/d</code> or <br/> 
       <code>./build/linux2/64/dd</code>
    </td>
    <td>
       <code>./build/darwin/64</code> or <br/>
       <code>./build/darwin/64/d</code> or <br/>
       <code>./build/darwin/64/dd</code>
    </td>
  </tr>
  <tr>
    <td>64-bit release build</td>
    <td><code>./build/linux2/64/release/usesm</code></td>
    <td><code>./build/darwin/64/release/usesm</code></td>
  </tr>
</table>

I will refer further to MongoDB output folder as `$MONGO_OUT`.

# <a name="building_sm"></a>Building SpiderMonkey

Before I'll continue, I should prepare you for this terrible step. Originally Robomongo was built around SpiderMonkey. Starting from MongoDB 2.4.0, JavaScript engine was switched to Google V8, and... MongoDB 2.4.0 doesn't build SpiderMonkey any more. Although we completed transition to MongoDB r2.4.0-rc0, Robomongo still uses SpiderMonkey. Because of this partially completed transition, terrible truth is that we need to compile MongoDB 2.2.0 in order to get compiled libs for SpiderMonkey (this is at least how we done this &mdash; your advices are welcome!).  

Build steps are the same as for 2.4.0, just checkout to r2.2.0 revision (do not do this in the same source tree where 2.4.0 sources are, because you'll loose 2.4.0 builds).

    $ git clone git://github.com/mongodb/mongo.git mongo-2.2.0
    $ cd mongo-2.2.0
    $ git checkout r2.2.0

Instead of fresh clone, you can just copy existing source tree you used for building 2.4.0. Before checkout to 2.2.0 revision, don't forget to run `git clean -fd` in order to cleanup unversioned files.

Make sure that you execute 2.2.0 build with the same args, as for 2.4.0

You also can build SpiderMonkey by yourself or take somewhere prebuild binaries. But MongoDB SCons script will ensure, that all correct #defines and switches were used &mdash; a bit safer way to compile SpiderMonkey for Robomongo. (Maybe MongoDB's SConstruct has special target to build SpiderMonkey only? Also, MongoDB 2.4.0 still has SpiderMonkey in the source &mdash; that means that we should have a way to build SpiderMonkey using MongoDB 2.4.0's SConstruct-s. Please let me know if you know how this step can be improved, because this step is terrible.)

# <a name="building_robodeps"></a>Building Robomongo Deps libs

[Robomongo Deps](https://github.com/paralect/robomongo-deps) is an auxiliary project, that can assist you in building two last libraries: [QJson](http://qjson.sourceforge.net) and [QScintilla](http://www.riverbankcomputing.com/software/qscintilla/intro).

### <a name="robodeps_prereq"></a>Prerequisites

1. [CMake](http://www.cmake.org/) &mdash; cross-platform build system (only required for building QJson)
1. [Qt 4.8](http://qt-project.org) &mdash; cross-platform application and UI framework.

### <a name="robodeps_download"></a>Download Robomongo Deps

    $ git clone https://github.com/paralect/robomongo-deps.git
    $ cd robomongo-deps

### <a name="robodeps_build"></a>Build all Robomongo Deps

    $ cd build
    $ chmod u+x build.sh
    $ ./build.sh -d

Here you are building QJson and QScintilla in debug mode.

### <a name="robodeps_scripts"></a>Build scripts reference

QJson project uses CMake, QScintilla uses QMake. You are free to use them directly in order to build QJson or QScintilla. But there are three scripts, that can assist you in building QJson and QScintilla:

1. `build.sh`
2. `clean.sh`
3. `rebuild.sh`

They are all accept the following options:

<table>
  <tr>
    <th>Option</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>-d</code></td>
    <td>Build/Clean debug version</td>
  </tr>
  <tr>
    <td><code>-r</code></td>
    <td>Build/Clean release version</td>
  </tr>
  <tr>
    <td><code>-a</code></td>
    <td>Build/Clean both debug and release versions</td>
  </tr>
</table>

`rebuild.sh` is a simple shortcut for:

    $ ./clean.sh <ARGS>
    $ ./build.sh <ARGS>

### <a name="robodeps_out"></a>Explore output 

<table>
  <tr>
    <th>Folder</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>deps/qjson/target/debug</code></td>
    <td>QJson output for debug version</td>
  </tr>
  <tr>
    <td><code>deps/qjson/target/release</code></td>
    <td>QJson output for release version</td>
  </tr>
  <tr>
    <td><code>deps/qscintilla/target/debug</code></td>
    <td>QScintilla output for debug version</td>
  </tr>
  <tr>
    <td><code>deps/qscintilla/target/release</code></td>
    <td>QScintilla output for release version</td>
  </tr>
</table>

I will refer further to specific QJSon output folder as `$QJSON_OUT`
and to specific QScintilla output folder as `$QSCINTILLA_OUT`

# <a name="picking_deps"></a>Picking dependencies

Now, when you have all 6 libraries successfully compiled, it is time to package them to your `$ROBO_LIBS` folder:

<table>
  <tr>
    <th>Donor</th>
    <th>From</th>
    <th>To</th>
  </tr>
  <tr>
    <td>MongoDB (r2.4.0-rc0)</td>
    <td><code>$MONGO_OUT/third_party/boost/libboost_filesystem.a</code></td>
    <td><code>$ROBO_LIBS/boost/libboost_filesystem.a</code></td>
  </tr>
  <tr>
    <td>MongoDB (r2.4.0-rc0)</td>
    <td><code>$MONGO_OUT/third_party/boost/libboost_program_options.a</code></td>
    <td><code>$ROBO_LIBS/boost/libboost_program_options.a</code></td>
  </tr>
  <tr>
    <td>MongoDB (r2.4.0-rc0)</td>
    <td><code>$MONGO_OUT/third_party/boost/libboost_system.a</code></td>
    <td><code>$ROBO_LIBS/boost/libboost_system.a</code></td>
  </tr>
  <tr>
    <td>MongoDB (r2.4.0-rc0)</td>
    <td><code>$MONGO_OUT/third_party/boost/libboost_thread.a</code></td>
    <td><code>$ROBO_LIBS/boost/libboost_thread.a</code></td>
  </tr>
  <tr>
    <td>MongoDB (r2.4.0-rc0)</td>
    <td><code>$MONGO_OUT/client_build/libmongoclient.a</code></td>
    <td><code>$ROBO_LIBS/mongoclient/libmongoclient.a</code></td>
  </tr>
  <tr>
    <td>MongoDB (r2.4.0-rc0)</td>
    <td><code>$MONGO_OUT/third_party/pcre-8.30/libpcrecpp.a</code></td>
    <td><code>$ROBO_LIBS/pcre/libpcrecpp.a</code></td>
  </tr>
  <tr>
    <td>MongoDB (r2.2.0)</td>
    <td><code>$MONGO_OUT/third_party/js-1.7/libjs.a</code></td>
    <td><code>$ROBO_LIBS/js/libjs.a</code></td>
  </tr>
  <tr>
    <td>Robomongo Deps</td>
    <td><code>$QJSON_OUT/lib/libqjson.so.*</code></td>
    <td><code>$ROBO_LIBS/qjson/libqjson.so.*</code></td>
  </tr>
  <tr>
    <td>Robomongo Deps</td>
    <td><code>$QSCINTILLA_OUT/libqscintilla2.so.*</code></td>
    <td><code>$ROBO_LIBS/qscintilla/libqscintilla2.so.*</code></td>
  </tr>
</table>

# <a name="building_robo"></a>Building Robomongo

Continue with building Robomongo only if you successfully compiled all dependencies, required by Robomongo.

### <a name="robo_prereq"></a>Prerequisites

1. [Qt 4.8](http://qt-project.org) &mdash; cross-platform application and UI framework.

### <a name="robo_build"></a>Build Robomongo

Make sure that you have the latest commits from the `master` branch.

    $ cd build
    $ chmod u+x build.sh
    $ ./build.sh -d -l /path/to/your/libs

Supported options:

<table>
  <tr>
    <th>Option</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>-d</code></td>
    <td>Build debug version</td>
  </tr>
  <tr>
    <td><code>-r</code></td>
    <td>Build release version</td>
  </tr>
  <tr>
    <td><code>-a</code></td>
    <td>Build both debug and release versions</td>
  </tr>
  <tr>
    <td><code>-l</code></td>
    <td>
      Path to <code>libs</code> folder (that contains your <code>$ROBO_LIBS</code> folder)<br />
      If not specified, <code>./libs</code> folder will be used, that is in the root of the project.
    </td>
  </tr>
</table>

Specific `$ROBO_LIBS` will be selected automatically, depending on OS, build mode (debug vs. release) and architecture (x86 vs. x86_64).

There are two auxiliary scripts: `clean.sh` and `rebuild.sh`. They all accepts the same options, as `build.sh`.

`rebuild.sh` is a simple shortcut for:

    $ ./clean.sh <ARGS>
    $ ./build.sh <ARGS>

### <a name="robo_out"></a>Explore output 

<table>
  <tr>
    <th>Folder</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>target/debug</code></td>
    <td>Output for debug version</td>
  </tr>
  <tr>
    <td><code>target/release</code></td>
    <td>Output for release version</td>
  </tr>
</table>  

I will refer to Robomongo output folder as `$ROBO_OUT`.

### <a name="robo_run"></a>Run Robomongo

There is a `run.sh` file in `$ROBO_OUT/app/out` folder. It will add to `LD_LIBRARY_PATH` (or `DYLD_LIBRARY_PATH`) current directory. Execute this file in order to run Robomongo.