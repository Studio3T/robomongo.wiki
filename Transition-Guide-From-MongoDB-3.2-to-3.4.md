

### STEP-1: Install Requirements:

**a) Mongo Requirements:**

From [Build-Mongodb-From-Source](https://github.com/mongodb/mongo/wiki/Build-Mongodb-From-Source)


> To build the master branch, you will need:

>     A modern and complete C++11 compiler. One of the following is required:
>         VS2015 Update 2 or newer
>         GCC 5.3.0
>         Clang 3.4 (or Apple XCode 5.1.1 Clang) or newer
>     Python 2.7
>     SCons 2.3.5 or newer (for MSVC 2015 support)

**b) Robo 3T Requirements**

Windows Only:  
Due to compiler change use Qt installer `msvc2015` version instead of `msvc2013`.  
Go to http://download.qt.io/archive/qt/5.7/5.7.0/  
Download and install qt-opensource-windows-x86-msvc2015_64-5.7.0.exe   



### STEP-2: Update & Build OpenSSL:

**a)** Check and update project OpenSSL version if it is changed by MongoDB.  

https://www.openssl.org/source/old/1.0.1/

OpenSSL version used by Mongo can be seen in MongoDB 3.4 server logs at start:

```
C:\Program Files\MongoDB\Server\3.4>bin\mongod.exe --port 27018  
...
2017-06-08T18:05:32.660+0300 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.0.1u-fips  22 Sep 2016  
...
```

**b)** Build OpenSSL

See build pages on https://github.com/Studio3T/robomongo/wiki


### STEP-3: Update & Build robomongo-shell Repo:

a) Update `robomongo-shell` Version
Create a new branch from `v3.4.3` tag.  
The version we updated to in this process was `v3.4.3` tag on https://github.com/mongodb/mongo.  

b) Build robomongo-shell  
See build pages on https://github.com/Studio3T/robomongo/wiki

c) Apply Robomongo project changes into new robomongo-shell.

d) Build robomongo-shell again after code changes


### STEP-4: Update & Build robomongo Repo:

a) Update `\robomongo\bin\configure.bat` with updated compiler if needed.  
Example: From "Visual Studio 12 2013 Win64" to "Visual Studio 14 2015 Win64" 

b) Update `\robomongo\cmake\FindMongoDB.cmake` with updated versions of 3rd party libs.  
Example: boost, mozjs etc..

c) Update `\robomongo\cmake\mongodb\windows-release.objects` and `windows-.debug`.  
And `*-release.objects` and `*debug.objects` for Mac OS and Linux as well.

Do the steps for each platform:  
- Delete file `build/opt/mongo/mongo.exe` for Windows (or `build/opt/mongo/mongo` for other OSes)  
- `robomongo-shell\bin\build > release-link-objects.txt`   
- `scons mongo.exe --ssl CPPPATH=%OPENSSL_PATH%\inc32 LIBPATH=%OPENSSL_PATH%\out32dll -j8 --dbg --dynamic-windows %* > debug-link-objects.txt`  
- Copy object file names into `robomongo\cmake\mongodb\<platform>-debug.objects` files accordingly.  

More:  
https://github.com/Studio3T/robomongo/blob/master/cmake/mongodb/README.md

d) Build robomongo   
See https://github.com/Studio3T/robomongo/wiki


