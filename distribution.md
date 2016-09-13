# Binary Distribution

This document tries to report, what steps were taken to build and bundle the sqeazy shared library that is distributed on bintray.

## Build preparations

### X264 

```
./configure --disable-opencl --enable-pic --enable-static --disable-cli --prefix=...
```

* Windows :
    - clone static library in <prefix>/lib to libx265.lib if it does not exist already (required for ffmpeg pickup)

### X265

```
cmake -DENABLE_SHARED=OFF -DENABLE_PIC=ON -DENABLE_CLI=OFF -DCMAKE_INSTALL_PREFIX=... ..
```

* Windows :
    - clone static library in <prefix>/lib to libx265.lib and x2654.lib if either does not exist already (required for ffmpeg pickup)

### FFMPEG

```
./configure --prefix=${HOME}/software/ffmpeg/3.0.2-x264-hevc-static --disable-programs --enable-pic --enable-static --enable-libx264 --enable-libx265 --enable-gpl --extra-ldflags="/home/steinbac/software/x264/master-static/lib/libx264.a /home/steinbac/software/x265/master-static/lib/libx265.a" --disable-sdl --disable-libxcb --disable-zlib --disable-bzlib --disable-xlib --disable-lzm
```

* Windows (64bit, Visual Studio 14 2015):
	- open visual studio x64 command prompt
	- load environment variables
	```
	vcvarsall amd64
	```
	- export path to libx254.lib and libx265.lib to LIB
	```
	set LIB=C:\Users\me\software\x265\2.0\lib;%LIB%
	set LIB=C:\Users\me\software\x264\master\lib;%LIB%
	```
	- export path to x254.h and x264.h to INCLUDE
	```
	set INCLUDE=C:\Users\me\software\x265\2.0\include;%INCLUDE%
	set INCLUDE=C:\Users\me\software\x264\master\include;%INCLUDE%
	```
	- start msys2 prompt
	```
	C:\msys64\msys2_shell.bat
	```
	- go to ffmpeg source directory
	- call configure
	```
	 ./configure --toolchain=msvc --disable-shared --enable-libx264 --enable-libx265 --enable-pic --enable-gpl --prefix=/c/Users/me/software/ffmpeg/3.0.2-static
	 make
	 make install
	```
	
### HDF5

```
cmake -DBUILD_SHARED_LIBS=OFF -DPOSITION_INDEPDENT_CODE=ON ..
```

### LZ4

```
cmake -DBUILD_SHARED_LIBS=OFF -DPOSITION_INDEPDENT_CODE=ON ..
```

### Tested on

* Fedora 23
* CentOS 7.1

## Build preparations on OSX

## Build preparations on Windows
