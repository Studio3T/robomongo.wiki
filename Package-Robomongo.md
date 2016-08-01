
------------------------------------------------------
1. [General Info/Rules](#general)
   1. [Relative Path Rule](#general-i)
1. [Package for Linux](#pack-for-linux)
   1. [Debian package](#pack-for-linux-deb)
   1. [RPM package](#pack-for-linux-rpm)
1. [Package for Mac OS X](#pack-for-mac)
   1. [DMG package](#pack-for-mac-dmg)
1. [Package for Windows](#pack-for-windows)
   1. [NSIS package](#pack-for-windows-nsis)

<a name="general"></a>
## 1. General Info/Rules

<a name="general-i"></a>
### i. Relative Path Rule  

Use relative paths instead of absoute paths for install "DESTINATION" in cmake.  

**Example:**
In the example below, using absolute path like " DESTINATION ${CMAKE_INSTALL_PREFIX} " will result with error in packing stage on windows and worse on MAC files will not be copied/installed (without warning and error !!)

Good: Use bin_dir is ".", it is relative directory
```bash
set(bin_dir .)
# Install OpenSSL dynamic lib files
if(SYSTEM_WINDOWS)
    install(
        FILES 
        "${OpenSSL_DIR}/out32dll/ssleay32.dll"
        "${OpenSSL_DIR}/out32dll/libeay32.dll"
        DESTINATION ${bin_dir})
        ...
```

<a name="pack-for-linux"></a>
## 2. Package for Linux

<a name="pack-for-linux-deb"></a>
#### Debian package

```bash
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DCPACK_GENERATOR=DEB 
cpack 
sh ./fixup_deb.sh 
```

<a name="pack-for-linux-rpm"></a>
#### RPM package
```bash
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DCPACK_GENERATOR=RPM 
cpack
```

<a name="pack-for-mac"></a>
## Package for Mac OS X

<a name="pack-for-mac-dmg"></a>
#### DMG package

```bash 
cmake .. -DCMAKE_BUILD_TYPE=RELEASE 
cpack
```

<a name="pack-for-windows"></a>
## 3. Package for Windows

<a name="pack-for-windows-nsis"></a>
#### NSIS package

```bash 
cmake .. -DCMAKE_BUILD_TYPE=RELEASE 
cpack
```