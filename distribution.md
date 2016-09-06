# Binary Distribution

This document tries to report, what steps were taken to build the shared library that is distributed on bintray.

## Build preparations on Linux

### X264 

```
./configure --disable-opencl --enable-pic --enable-static --disable-cli --prefix=...
```

### X265

```
cmake -DENABLE_SHARED=OFF -DENABLE_PIC=ON -DENABLE_CLI=OFF -DCMAKE_INSTALL_PREFIX=... ..
```

### FFMPEG

```
./configure --prefix=${HOME}/software/ffmpeg/3.0.2-x264-hevc-static --disable-programs --enable-pic --enable-static --enable-libx264 --enable-libx265 --enable-gpl --extra-ldflags="/home/steinbac/software/x264/master-static/lib/libx264.a /home/steinbac/software/x265/master-static/lib/libx265.a" --disable-sdl --disable-libxcb --disable-zlib --disable-bzlib --disable-xlib --disable-lzm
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
