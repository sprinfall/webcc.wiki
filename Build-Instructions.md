## Dependencies

* [Boost](https://www.boost.org/) (_asio, system, filesystem, etc._)
* [OpenSSL](https://www.openssl.org/)
* [Zlib](https://www.zlib.net/)
* [Googletest/gtest](https://github.com/google/googletest)
* [CMake 3.1.0+](https://cmake.org/)

## Build Options

The following CMake options determine how you build the projects. They are quite self-explanatory.

```cmake
option(WEBCC_ENABLE_AUTOTEST "Build automation test?" OFF)
option(WEBCC_ENABLE_UNITTEST "Build unit test?" OFF)
option(WEBCC_ENABLE_EXAMPLES "Build examples?" OFF)

set(WEBCC_ENABLE_LOG 1 CACHE STRING "Enable logging? (1:Yes, 0:No)")
set(WEBCC_LOG_LEVEL 2 CACHE STRING "Log level (0:VERB, 1:INFO, 2:WARN, 3:ERRO or 4:FATA)")

set(WEBCC_ENABLE_SSL 0 CACHE STRING "Enable SSL/HTTPS (need OpenSSL)? (1:Yes, 0:No)")
```

### `WEBCC_ENABLE_AUTOTEST`

Automation test based on real servers (mostly [httpbin.org](http://httpbin.org/)).

### `WEBCC_ENABLE_LOG` and `WEBCC_LOG_LEVEL`

These two options define how logging behaves.
See [Wiki/Logging](https://github.com/sprinfall/webcc/wiki/Logging) for more details.

### `WEBCC_ENABLE_SSL`

For HTTPS support (need OpenSSL).

## Build on Windows

VS2013 and above is required for building `webcc` on Windows.

### Install Boost

Download the .7z or .zip from [here](https://www.boost.org/users/download/#live). Unpack it.

Open `VS Native Tools Command Prompt` from Windows start menu (the screenshot is from Windows 7, Windows 10 should be quite different):

![VS Cmd Prompts](https://github.com/sprinfall/webcc/blob/master/doc/screenshots/vs_cmd_prompts.png)

E.g., I choose `VS2015 x64 Native Tools Command Prompt` to build a 64-bit Boost.

In the prompt, `cd` to the Boost root directory. Run `bootstrap.bat` to generate `b2.exe`:

Run `b2.exe` to start the build:

```
b2 --with-system --with-filesystem variant=debug variant=release link=static threading=multi stage
```

Only `system` and `filesystem` are built. `Asio` is a header-only library, no need to build.

We don't install Boost to another place (e.g., `C:\Boost`) by specifying `stage` instead of `install` at the end of the command. In order to let CMake find Boost, please add an environment variable named `Boost_ROOT` pointing to the root directory of Boost.

### Install OpenSSL

Download from [here](http://slproweb.com/products/Win32OpenSSL.html).

The following installers are recommended for development:

- Win64 OpenSSL v1.1.0j
- Win32 OpenSSL v1.1.0j

Install 64 or 32 bit according to your need.

### Install Zlib

Zlib has been included in `third_party\src`. Maybe it's not a good idea.

In order to integrate `webcc` into your project, you have to integrate this zlib, too. This makes it complicated. I will come back to this later.

### Install Googletest/gtest

Already included in `third_party\src`. It's only for automation and unit tests. You can just disable them.

## Build on Linux (Ubuntu Based)

### Install Zlib & OpenSSL

```
sudo apt install zlib1g-dev libssl-dev
```

### Install Boost

Download the .tar.bz2 from [here](https://www.boost.org/users/download/#live). The current version is 1.70.0.

Unpack and go into the directory:

```
tar -xzf boost_1_70_0.tar.bz2
cd boost_1_70_0
```

Run `bootstrap.sh` to configure the build:

```
./bootstrap.sh --with-libraries=system,filesystem
```

You can change install prefix with `--prefix` option (default is `/usr/local`, need `sudo`), but I don't recommend.

Only `system` and `filesystem` are built. `Asio` is a header-only library, no need to build.

Build:

```
./b2
```

Install:

```
sudo ./b2 install
```

The libraries (both static and dynamic) are installed to `/usr/local/lib`. E.g.,

```
-rw-r--r--  1 root  admin  1717736 Apr 13 20:43 libboost_filesystem.a
-rwxr-xr-x  1 root  admin   145920 Apr 13 20:42 libboost_filesystem.dylib
-rw-r--r--  1 root  admin     2976 Apr 13 20:43 libboost_system.a
-rwxr-xr-x  1 root  admin     4672 Apr 13 20:43 libboost_system.dylib
```

The headers are installed to `/usr/local/include/boost`.

### Build Webcc

Create a build folder under the root (or any other) directory, and `cd` to it:

```
mkdir build
cd build
```

Generate Makefiles with the following command:

```
cmake -G"Unix Makefiles" \
    -DCMAKE_INSTALL_PREFIX=~ \
    -DWEBCC_ENABLE_LOG=1 \
    -DWEBCC_LOG_LEVEL=0 \
    -DWEBCC_ENABLE_SSL=1 \
    -DWEBCC_ENABLE_AUTOTEST=OFF \
    -DWEBCC_ENABLE_UNITTEST=OFF \
    -DWEBCC_ENABLE_EXAMPLES=OFF \
    ..
```

Feel free to change the build options according to your need.

CMake variable `CMAKE_INSTALL_PREFIX` defines where to install the output library and header files. The default is `/usr/local`. But this feature needs rework. I should come back to this later.

If everything is OK, you can then build with `make`:

```
make -j4
```

The number after `-j` depends on how many CPU cores you have. You can just ignore `-j` option.

Install the libraries:

```bash
make install
```
