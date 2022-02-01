# How to obtain VVenC?
The software is hosted at GitHub under: [https://github.com/fraunhoferhhi/vvenc](https://github.com/fraunhoferhhi/vvenc)

To clone the project use:

`git clone https://github.com/fraunhoferhhi/vvenc`

# How to build VVenc?
The software uses CMake to create platform-specific build files. A working CMake installation is required for building the software. Download CMake from [http://www.cmake.org/](http://www.cmake.org/) and install it.

The following targets are supported: Windows (Visual Studio), Linux (gcc) and MacOS (clang).

## How to build for Windows?
In order to compile the software for Windows, Visual Studio 15 2017 or higher and CMake Version 3.13 or higher are required. Install gnuwin32 that provides make for Windows. To build the software open a command prompt window, change into the project directory and use:

`make install-release`

This will create the statically linked release version of the encoder applications in the `install/bin/`
subdirectory.

## How to build for Linux/MacOS?
In order to compile the software for Linux, gcc-5.0 or higher and CMake Version 3.13 or higher
are required. For MacOS Xcode and CMake Version 3.13 or higher are required. To simplify the
build process a Makefile with predefined targets is available. To build the VVenC encoder
applications open a terminal, change into the project directory and use:

`make install-release`

This will create the statically linked release version of the encoder applications in the `install/bin/`
subdirectory.

# Contributing
Feel free to contribute. To do so:
* Fork the current-most state of the master branch
* Apply the desired changes
* Create a pull-request to the upstream repository

# Third party tools

## nlohmann/json: JSON for Modern C++
JSON serialization is used for writing / reading rate control statistics. The external library is available under MIT license at [https://github.com/nlohmann/json](https://github.com/nlohmann/json). Please see [LICENSE.MIT](https://github.com/fraunhoferhhi/vvenc/blob/master/thirdparty/nlohmann_json/LICENSE.MIT) for the terms of use of the contents of this library.

