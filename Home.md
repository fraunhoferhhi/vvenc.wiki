# VVenC: Fraunhofer Versatile Video Encoder

VVenC is a fast and efficient VVC encoder implementation. After the release of the initial version in September 2020,
performance and runtime are improved in each next version.

The graph below shows the presets' development over time in multi-threaded operation (0.1-0.2: 6 threads, 8 threads for later versions).

![VVenC MT preset history](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.1-1.3.png)

## Whitepaper

For up-to date information please see our white-paper.

### Current version

* [VVenC v1.3.1](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v1.3.1-v1.pdf)

### Previous versions

* [VVenC v1.2.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v1.2.0-v1.pdf)
* [VVenC v1.1.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v1.1.0-v1.pdf)
* [VVenC v1.0.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v1.0.0-v1.pdf)
* [VVenC v0.3.1.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.3.1-v1.pdf)
* [VVenC v0.3.0.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.3-v1.pdf)
* [VVenC v0.2.1.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.2.1-v1.pdf)
* [VVenC v0.2.0.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.2-r1.pdf)
* [VVenC v0.1.0.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.1-v1.pdf)

## Getting Started

### How to obtain VVenC?
The software is hosted at GitHub under: [https://github.com/fraunhoferhhi/vvenc](https://github.com/fraunhoferhhi/vvenc)

To clone the project use:

`git clone https://github.com/fraunhoferhhi/vvenc`

### How to build VVenc?
The software uses CMake to create platform-specific build files. A working CMake installation is required for building the software. Download CMake from [http://www.cmake.org/](http://www.cmake.org/) and install it.

The following targets are supported: Windows (Visual Studio), Linux (gcc) and MacOS (clang).

#### How to build for Windows?
In order to compile the software for Windows, Visual Studio 15 2017 or higher and CMake Version 3.13 or higher are required. Install gnuwin32 that provides make for Windows. To build the software open a command prompt window, change into the project directory and use:

`make install-release`

This will create the statically linked release version of the encoder applications in the `install/bin/`
subdirectory.

#### How to build for Linux/MacOS?
In order to compile the software for Linux, gcc-5.0 or higher and CMake Version 3.13 or higher
are required. For MacOS Xcode and CMake Version 3.13 or higher are required. To simplify the
build process a Makefile with predefined targets is available. To build the VVenC encoder
applications open a terminal, change into the project directory and use:

`make install-release`

This will create the statically linked release version of the encoder applications in the `install/bin/`
subdirectory.

## Publications

In the following, key publications (including standardization input documents) regarding VVenC, its development and implementation aspects are listed:

* A. Wieckowski et al., "VVenC: An Open And Optimized VVC Encoder Implementation," 2021 IEEE International Conference on Multimedia & Expo Workshops (ICMEW), 2021, pp. 1-2, doi: 10.1109/ICMEW53276.2021.9455944. (**use for general referencing of VVenC**)
* A. Wieckowski, C. Lehmann, B. Bross, D. Marpe, T. Biatek, M. Raulet, and J. Le Feuvre, “A Complete End-To-End Open Source Toolchain for the Versatile Video Coding (VVC) Standard,“ 29th ACM International Conference on Multimedia (MM’21), 2021. doi: 10.1145/3474085.3478320.
* A. Wieckowski, C. Stoffers, B. Bross, D. Marpe, "VVenC, an open optimized VVC encoder, in versatile application scenarios," Proc. SPIE 11842, Applications of Digital Image Processing XLIV, 118420H (1 August 2021), doi: 10.1117/12.2595360.
* R. Skupin et al., "Open GOP Resolution Switching in HTTP Adaptive Streaming with VVC," 2021 Picture Coding Symposium (PCS), 2021, pp. 1-5, doi: 10.1109/PCS50896.2021.9477501.
* T. Nguyen, A. Wieckowski, B. Bross and D. Marpe, "Objective Evaluation of the Practical Video Encoders VVenC, x265, and aomenc AV1," 2021 Picture Coding Symposium (PCS), 2021, pp. 1-5, doi: 10.1109/PCS50896.2021.9477482.
* A. Wieckowski, B. Bross and D. Marpe, "Fast partitioning strategies for VVC and their implementation in an Open Optimized Encoder," 2021 Picture Coding Symposium (PCS), 2021, pp. 1-5, doi: 10.1109/PCS50896.2021.9477510.
* I. Zupancic, B. Bross, T. Hinz and D. Marpe, "Encoding Complexity Analysis and Reduction for a Practically-Oriented VVC Encoder Implementation," 2021 Picture Coding Symposium (PCS), 2021, pp. 1-5, doi: 10.1109/PCS50896.2021.9477405.
* A. Wieckowski et al., “Update on open, optimized VVC implementations VVenC and VVdeC”, document JVET-W0184, Joint Video Experts Team (JVET), Jul. 2021.
* A. Wieckowski et al., “Update on open, optimized VVC implementations VVenC and VVdeC”, document JVET-U0135, Joint Video Experts Team (JVET), Jan. 2021.
* A. Wieckowski et al., “Open optimized VVC encoder (VVenC) and decoder (VVdeC) implementations”, document JVET-T0099, Joint Video Experts Team (JVET), Okt. 2020.
* J. Brandenburg et al., "Towards Fast and Efficient VVC Encoding," 2020 IEEE 22nd International Workshop on Multimedia Signal Processing (MMSP), Tampere, Finland, 2020, pp. 1-6.
