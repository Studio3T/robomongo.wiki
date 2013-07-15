### Building for Linux

#### Prerequisites
1. [Qt 5.x](http://qt-project.org) &mdash; cross-platform application and UI framework
1. [CMake](http://www.cmake.org/) &mdash; cross-platform build system
1. [SCons](http://www.scons.org) &mdash; software construction tool

#### Simple build

To build 64-bit Robomongo with debug symbols, run the following commands:
```sh
mkdir target
cd target
cmake .. -DCMAKE_BUILD_TYPE=Debug -DOS_TYPE=64
make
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

    cmake /home/mike/projects/robomongo -DCMAKE_BUILD_TYPE=Debug -DOS_TYPE=64

#### CMake arguments:

<table>
  <tr>
    <th>Argument</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>-DCMAKE_BUILD_TYPE</code></td>
    <td>Build type: <code>Release</code> or <code>Debug</code></td>
  </tr>
  <tr>
    <td><code>-DOS_TYPE</code></td>
    <td>Architecture: <code>32</code> for i386, and <code>64</code> for x86_64 (amd64). </td>
  </tr>
</table>