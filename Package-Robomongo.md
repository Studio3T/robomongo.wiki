1. [Package for Linux](#pack-for-linux)
   1. [Debian package](#pack-for-linux-deb)
   1. [RPM package](#pack-for-linux-rpm)
1. [Package for Mac OS X](#pack-for-mac)
   1. [DMG package](#pack-for-mac-dmg)
1. [Package for Windows](#pack-for-windows)
   1. [NSIS package](#pack-for-windows-nsis)

<a name="pack-for-linux"></a>
## Package for Linux

<a name="pack-for-linux-deb"></a>
#### Debian package

```bash
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DCPACK_GENERATOR=DEB 
cpack 
sh ./fixup_deb.sh 
```

<a name="pack-for-linux-rpm"></a>
#### RPM package: 
```bash
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DCPACK_GENERATOR=RPM 
cpack
```

<a name="pack-for-mac"></a>
## Package for Mac OS X: 

<a name="pack-for-mac-dmg"></a>
#### DMG package:

```bash 
cmake .. -DCMAKE_BUILD_TYPE=RELEASE 
cpack
```

<a name="pack-for-windows"></a>
## Package for Windows

<a name="pack-for-windows-nsis"></a>
#### NSIS package: 

```bash 
cmake .. -DCMAKE_BUILD_TYPE=RELEASE 
cpack
```