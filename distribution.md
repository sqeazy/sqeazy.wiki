# Binary Distribution

This document tries to report, what steps were taken to build and bundle the sqeazy shared library that is distributed on bintray.

## Build preparations

### X264 

```
./configure --disable-opencl --enable-pic --enable-static --disable-cli --prefix=...
```

* Windows :
    - clone static library in <prefix>/lib to libx265.lib if it does not exist already (required for ffmpeg pickup)
	- my cmake port can also be used for building psteinb/x264

### X265

```
cmake -DENABLE_SHARED=OFF -DENABLE_PIC=ON -DENABLE_CLI=OFF -DCMAKE_INSTALL_PREFIX=... ..
```

* Windows :
    - clone static library in <prefix>/lib to libx265.lib and x2654.lib if either does not exist already (required for ffmpeg pickup)

### FFMPEG

```
./configure --prefix=${HOME}/software/ffmpeg/3.0.2-x264-hevc-static --disable-shared --enable-pic --enable-static --enable-libx264 --enable-libx265 --enable-gpl --extra-ldflags="/home/steinbac/software/x264/master-static/lib/libx264.a /home/steinbac/software/x265/master-static/lib/libx265.a" --disable-sdl --disable-libxcb --disable-zlib --disable-bzlib --disable-xlib --disable-lzma --disable-indevs --disable-outdevs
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
	 ./configure --toolchain=msvc --disable-shared --enable-libx264 --enable-libx265 --enable-pic --enable-gpl --prefix=/c/Users/me/software/ffmpeg/3.0.2-static --disable-sdl --disable-libxcb --disable-zlib --disable-bzlib --disable-xlib --disable-lzma --disable-indevs --disable-outdevs
	 make
	 make install
	```
	
### HDF5

- if using the cmake driven build
    - command
```
cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DPOSITION_INDEPDENT_CODE=ON -DHDF5_BUILD_CPP_LIB=ON -DHDF5_BUILD_HL_LIB=ON -DCMAKE_INSTALL_PREFIX=<prefix> ..
```
    - version 1.10.0 ships a FindHDF5.cmake that has a bug, this needs to be fixed by hand 
	```
	FIND_PATH (HDF5_ROOT_DIR "hdf5-config.cmake"
    HINTS ${_HDF5_HINTS}
    PATHS ${_HDF5_PATHS}
    PATH_SUFFIXES
        cmake/hdf5
        lib/cmake/hdf5
        share/cmake/hdf5
		)
	```
	to something like
	```
	FIND_PATH (HDF5_ROOT_DIR "hdf5-config.cmake"
    HINTS ${_HDF5_HINTS}
    PATHS ${_HDF5_PATHS}
    PATH_SUFFIXES
        cmake/hdf5
        lib/cmake/hdf5
        share/cmake/hdf5
		share/cmake
	)
	```



### LZ4

```
cmake -DBUILD_SHARED_LIBS=OFF -DPOSITION_INDEPDENT_CODE=ON ..
```

## Build 

The following assumes that you installed all dependencies as described above

### using gradle

-  does the setup, build and upload of bundled sqeazy to bintray

```
gradle upload_bundle -Pboost_path=<boost_static_path>  -Ptiff_path=<tiff_static_path> -Pffmpeg_path=<ffmpeg_static_path> -Plz4_path=<lz4_static_path> -Phdf5_path=<hdf5_static_path> -Pcmake_app_path=<path_to_cmake_if_nonstandard>
```

-  collects/downloads the binaries of all supported platforms of libsqeazy and builds a jar from them

```
gradle finish_pie -Pboost_path=<boost_static_path>  -Ptiff_path=<tiff_static_path> -Pffmpeg_path=<ffmpeg_static_path> -Plz4_path=<lz4_static_path> -Phdf5_path=<hdf5_static_path> -Pcmake_app_path=<path_to_cmake_if_nonstandard>
```
- uploads fat jar to bintray

```
gradle bintrayUpload
```

## Tested on

* Fedora 23
* CentOS 7.1
* Windows 7 Pro 64bit with Visual Studio 14 2015 and msys2
