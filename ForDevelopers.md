
# For Developers

Sqeazy is an app and a library. This Wiki is intended for those that would like to interface their application to libsqeazy either natively (C/C++) or through Java. After successfull compilation, sqeazy exposes a binary `sqy` that allows `tar` like compression or decompression of 3D images (currently only .tiff files are supported). Also, a dynamically linked library and the according header file is provided.

**Disclaimer: Until further notice, the sqeazy API is under development!**

## For C Developers

In order to use sqeazy, use `sqeazy.h` and `libsqeazy.{so,dll,dyld}`.


## For C++ Developers

So far, there is not public API for sqeazy available. 


## For Java Developers

There is a BridJ wrapper around sqeazy available. It's use is documented in `./src/java/src/sqeazy/bindings/test/SqeazyLibraryTests.java`.


## For Python Developers

If you'd like to see python bindings for sqeazy, please submit an issue.
