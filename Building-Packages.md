# Building Packages
## 1. Build for Linux
### 1.1 Debian package: 
```bash
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DCPACK_GENERATOR="DEB" 
cpack 
sh ./fixup_deb.sh 
```
### 1.2 Rpm package: 
```bash
cmake .. -DCMAKE_BUILD_TYPE=RELEASE -DCPACK_GENERATOR="RPM" 
cpack
```
## 2. Build for Mac Os: 
### 2.1 DMG package:
```bash 
cmake .. -DCMAKE_BUILD_TYPE=RELEASE 
cpack
```
## 3. Build for Windows: 
### 3.1 NSIS package: 
```bash 
cmake .. -DCMAKE_BUILD_TYPE=RELEASE 
cpack
```
