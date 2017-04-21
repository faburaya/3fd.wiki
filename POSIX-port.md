The project has been ported to POSIX and every release is tested in linux. The following development environment is being used:

 * **Operating System:** [Ubuntu Server](http://www.ubuntu.com/download) 16.04 x64
 * **Toolchain:** [Clang C++ compiler](http://clang.llvm.org/) v3.8 with [libc++](http://libcxx.llvm.org/)
 * **Make System:** [CMake](http://www.cmake.org/) v2.6+, or [QMake from Qt](http://qt-project.org/) 5.3+ (built by Clang with libc++)
 * **IDE (optional):** [Qt Creator](http://qt-project.org/) v3.2+

Clang with libc++ was chosen for being a modern and fast toolchain, which is already fully compliant with C++11 and can compile everything MSVC 2013 can (and more). You can set up this development environment yourself following the steps below.

## 1. Install the toolchain

Install the packages for Clang version 3.8 or later (the port is being tested with version 3.8, but version 3.3 is likely to be enough, because it is already C++11 fully compliant), along with [libc++1, libc++-dev](http://libcxx.llvm.org/), [libc++abi1 and libc++abi-dev](http://libcxxabi.llvm.org/).

## 2. Install CMake or build Qt5

The easiest way is to use CMake as make system. You can install CMake in ubuntu running the command

> sudo apt install cmake

If you want to use QMake as your make system, or if you want full integration of Qt Creator IDE with the clang compiler, then you need to build the Qt framework from source using clang and libc++.
Why? QtCreator comes with a Qt instance built by gcc64 and libstdc++, which means the make system will not work perfectly with clang & libc++. For that, you can follow [this guide](http://qt-project.org/doc/qt-5/linux-building.html). Do not forget to read [this too](http://qt-project.org/doc/qt-5/configure-options.html) and set the configure step to use "linux-clang-libc++" mkspec.

After Qt framework is built, set up QtCreator IDE to use a kit consisting of clang, the Qt5 instance you compiled and the mkspec "linux-clang-libc++".

## 3. Build POCO ++ Libraries

Build the [POCO C++ libraries](http://pocoproject.org/download/index.html) using Clang and libc++ too. You will need only Foundation, XML, Utils and Data/ODBC (built as static libraries). The remaining modules can be omitted. For that you can follow [these instructions](http://pocoproject.org/download/index.html), but not without a little trick. By the time I was writing this tutorial, POCO C++ v1.7.5 was the latest stable release and it did support building in linux using clang, but not explicitly specifying libc++ as the standard C++ library implementation. There is a simple workaround to make it happen, though. You can edit the build configuration file build/config/Linux-clang and just add the parameter "-stdlib=libc++" to CXXFLAGS and LINKFLAGS ;)

You can learn more about the building process of POCO [here](http://raw.githubusercontent.com/pocoproject/poco/poco-1.7.8/README), but it suffices to say that you will need ODBC and OpenSSL

> sudo apt install unixodbc unixodbc-dev openssl libssl-dev

then you will run

    ./configure --omit=Data/MySQL,MongoDB,PageCompiler --config=Linux-clang --static --no-tests --no-samples --prefix=/opt/poco-1.7.5
    make -s -j4
    sudo make install

Notice that you should create and use a directory like _/opt/poco-1.7.5_, which is the location where the framework projects expect to find the libraries for linking. The exact location is hardcoded into the make files.

## 4. Build Boost C++ Libraries

Download the source for [Boost C++ libraries](http://www.boost.org/) v1.6x and, once again, build it with clang & libc++. First you will [build and install Boost.build](http://www.boost.org/doc/libs/1_60_0/more/getting_started/unix-variants.html#or-build-custom-binaries). In order to get the libraries (static and with shared link to runtime) with debug symbols, you need to run

> ./tools/build/b2 -j 2 variant=debug link=static threading=multi toolset=clang cxxflags="-stdlib=libc++" linkflags="-stdlib=libc++" runtime-link=shared --layout=tagged

Finally, in order to get the same libraries in release mode, you will run

> ./tools/build/b2 -j 2 variant=release link=static threading=multi toolset=clang cxxflags="-stdlib=libc++" linkflags="-stdlib=libc++" runtime-link=shared --layout=tagged

At the end you can manually copy the compiled libraries and headers to another location, such as _/opt/boost-1.60_, which is the location where the framework projects expect to find the libraries for linking. The exact location is hardcoded into the make files.

## 5. Build googletest framework

**You can skip this step if you do not plan to run 3FD unit & integration tests.**

No need to download [googletest](https://code.google.com/p/googletest/) because it is already included in 3FD source code. But you are going to need [CMake](http://www.cmake.org/). Again, clang & libc++ need to be your toolchain, so when you run cmake, make sure to pass the following arguments:

> -DCMAKE_CXX_COMPILER="clang++" -DCMAKE_CXX_FLAGS="-stdlib=libc++"

In fact, such options are already applied by _configure.sh_ as described in the next step.

## 6. Prepare to make integration tests work

This is optional, but you might want to run the integration tests in order to test how compliant to the framework requirements your environment is. The modules that require special attention are the OpenCL wrappers and MSSQL broker helpers.

### 6.1. OpenCL

I test the OpenCL wrappers in my Linux VM, so the OpenCL tests are already adapted to use the CPU as the accelerator device. You can change it to GPU if you are running your POSIX in real hardware with OpenCL enabled drivers. My testing environment has AMD hardware, so I have installed the [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/), which should be enough to make things work. However, those things rarely install without glitches. In my case, the installation scripts always fail just after registering the OpenCL device vendor in _/etc/OpenCL/vendors_. Then I need to go into the AMD APP SDK installation directory (usually _/opt/AMDAPPSDK-X.Y_) and

 1. Merge the directory _lib/sdk_ into _lib_ (overwriting the link _libOpenCL.so_)
 2. Add this lib path to _/etc/ld.so.conf.d/amdapp_x86_64.conf_ (for x64)
 3. Run _ldconfig_ (with -v parameter to check if everything is okay)
 4. Test the setup running _bin/clinfo_ that comes with the AMD APP SDK

Notice that even when you set everything right, some tests might not pass. In my Linux environment, for example, the CPU device is not capable of enqueuing an asynchronous buffer mapping with out-of-order execution. Those things can happen even on Windows. For example, I have an Intel Core i5 machine whose integrated GPU cannot perform most of the buffer mapping operations. I guess these are short-comings of the OpenCL implementations of those vendors. (Normally, AMD hardware devices are the most compliant with Khronos OpenCL standard.)

### 6.2. Broker

The helpers for Microsoft SQL Server Service Broker rely on an ODBC connection to the SQL Server instance. For that to work, you need to make sure that

 * The SQL Server instance allows connections via TCP (take note of the port, which is 1433 by default)
 * The firewall allows your Linux box to connect to such TCP port
 * You have created the database for tests, which can be done by running the script _CreateMsSqlSvcBrokerDatabase.sql_
 * You have created the login "tester" with password "tester", and granted _db_owner_ privilege to such user in _SvcBrokerDatabase_
 * You have installed the [Microsoft ODBC driver for SQL Server](http://docs.microsoft.com/en-us/sql/connect/odbc/linux/connection-string-keywords-and-data-source-names-dsns)
 * The hardcoded connection string is right in _IntegrationTests/tests_broker.cpp_, which means there you need to have the version of the driver you installed and the network address of you SQL Server instance (including the TCP port)

**ATTENTION!**

Make sure that the MSSQL ODBC driver is correctly set for all ODBC driver managers. For example, I have 3 driver managers in my Linux box:

 1. iODBC installed via apt package manager
 2. unixODBC installed via apt package manager (this version has the dynamically linked libraries)
 3. unixODBC built from source (this version has the statically linked libraries)

My POCO C++ libraries were built using unixODBC static libraries in order to reduce dependency on 3rd party stuff, and the installation of such driver manager is in _/usr/local_, which uses _odbcinst.ini_ in _/usr/local/etc/_ instead of _/etc_. After setup of OpenCL environment (which is completely unrelated), I saw the ODBC connections failing because they could no longer find the driver. I fixed that appending the content of _/opt/microsoft/msodbcsql/etc/odbcinst.ini_ to _/usr/local/etc/odbcinst.ini_. Voilá, ODBC was working again ;)

## 7. Build 3FD

Edit 3FD project files (for qmake they are the *.pro, and for CMake they are the CMakeLists.txt inside each project directory) so as to set the correct location for your builds of POCO and Boost.

Now you can run the build using QMake (from QtCreator IDE, if you want) or CMake.

If you choose CMake, there are some scripts that can help you:

Extract the contents of _cmake_build_scripts.tar.gz_ to the root of the sources directory. You want the directory named x64 directly under the root. This directory separates the builds by project and Debug/Release modes. In this directories there are scripts that invoke CMake for you. For example, if you want to build the integration tests, all you need to do is:

    ~/projects/3FD $ cd x64/Debug/3FD/
    ~/projects/3FD/x64/Debug/3FD $ ./configure.sh
    ~/projects/3FD/x64/Debug/3FD $ make
    ...
    ~/projects/3FD/x64/Debug/3FD $ cd ../gtest/
    ~/projects/3FD/x64/Debug/gtest $ ./configure.sh
    ~/projects/3FD/x64/Debug/gtest $ make
    ...
    ~/projects/3FD/x64/Debug/gtest $ cd ../IntegrationTests/
    ~/projects/3FD/x64/Debug/IntegrationTests $ ./configure.sh
    ~/projects/3FD/x64/Debug/IntegrationTests $ make
    ...

Notice that first 3FD and gtest were built, because the integration tests depend on them. The script _configure.sh_ invokes _make clean_ and regenerates the makefile from CMakeLists.txt.

## 8. Link your project to 3FD

Once the framework is compiled, you are going to set up your solution to link to the framework just like you do for any other static library. Then there are just a couple of things to set:

* In your enviroment, define the macros _ENABLE_3FD_CST_ and _ENABLE_3FD_ERR_IMPL_DETAILS_ (recommended, so as to enable the stack tracing feature in release mode, plus exception detailed info) and _NDEBUG_ in release mode;

* Provide a XML configuration file for the framework instance used by you application. This file must have the same name of the application executable (including the extension) plus ".3fd.config". A template for this file is provided in the source. 
