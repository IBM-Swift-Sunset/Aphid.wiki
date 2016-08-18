## Prerequisites 

1. An Ubuntu distribution for the Pi 3. We are using [Ubuntu Mate for Raspberry Pi 3](https://ubuntu-mate.org/blog/ubuntu-mate-for-raspberry-pi-3/)

2. Install the following system libraries:

  `$ sudo apt-get install autoconf libtool libcurl4-openssl-dev libbsd-dev libblocksruntime-dev libssl-dev`

## Download the Swift compiler

2. Download and unpack the Nightly Image of ARM.

  `wget http://swift-arm.ddns.net/job/Swift-3.0-Pi3-ARM-Incremental/32/artifact/swift-3.0-2016-08-07-RPi23-ubuntu16.04.tar.gz`

  We have only tested this with the 08-07 nightly. Others way work with some small tweaks. If you would like to grab a different ARM image check out the Jenkins jobs: [Swift 3 ARM incremental](http://swift-arm.ddns.net/job/Swift-3.0-Pi3-ARM-Incremental/)

  After installing it (i.e. extracting the .tar.gz file), make sure you update your PATH environment variable so that it includes the extracted tools: 

 `$ export PATH=/<path to uncompressed tar contents>/usr/bin:$PATH`

## Compile Dispatch that works on ARM

1. Clone, build and install the libdispatch library.

  `$ export SWIFT_HOME=<path-to-swift-toolchain>`

  `$ git clone --recursive https://github.com/apple/swift-corelibs-libdispatch.git`

4. Add the following in libdispatch `src/shims/linux_stubs.h` :
 
  ```c
  #ifndef PAGE_SIZE
  #define PAGE_SIZE 4096
  #endif
  ```

5. Add the following to `<path to swift>/usr/lib/swift/clang/include/stdarg.h`:
  
  ```c
  #ifndef _VA_LIST
  #include <_G_config.h>  //Adding this line 
  typedef __builtin_va_list va_list;
  #define _VA_LIST
  #endif
  ```

5. Build and install the libdispatch library. (Get back to root of swift-corelibs-libdispatch directory)

  `$ sh ./autogen.sh && ./configure --with-swift-toolchain=$SWIFT_HOME/usr --prefix=$SWIFT_HOME/usr && make && make install`

6. Then move Dispatch.swiftmodule from  `<path to swift>/usr/lib/swift/linux/arm7vl` to `<path to swift>/usr/lib/swift/linux/arm7v`:

  `$ cp $SWIFT_HOME/usr/lib/swift/linux/arm7vl/* $SWIFT_HOME/usr/lib/swift/linux/arm7v`

## Compile your application:

Since the Swift package manager is currently broken on ARM, we need to build each of the libraries manually:

First, create a build directory:

`$ mkdir -p .build/debug`

Fetch and build BlueSocket

`$ git clone https://github.com/IBM-Swift/BlueSocket Packages/BlueSocket`

`$ swiftc -emit-library -emit-module -module-name Socket \
   Packages/BlueSocket/Sources/*.swift -o .build/debug`

Fetch and build BlueSSLService:

`$ git clone https://github.com/IBM-Swift/BlueSSLService`

`$ swiftc -emit-library -emit-module -module-name SSLService \
   BlueSSLService/Sources/*.swift -I .build/debug -o .build/debug`

Fetch and build Aphid:

`$ git clone https://github.com/IBM-Swift/Aphid`

```
$ swiftc -emit-library -emit-module -module-name Aphid \
   Sources/*.swift -I ./Packages/ -Xcc -fblocks -o .build/debug`
```

## Build your application with the Aphid, BlueSocket, and BlueSSLService

```
$ swiftc -emit-executable Sources/Basic/*.swift -I ./Packages/Aphid \ 
  -I ./Packages/Aphid/Packages -Xcc -fblocks \
  -L ./Packages/Aphid -L ./Packages/Aphid/Packages \
  -lAphid -lSocket -lSSLService
```