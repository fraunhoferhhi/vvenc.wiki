
| [Build](https://github.com/fraunhoferhhi/vvenc/wiki/Build) | [Usage](https://github.com/fraunhoferhhi/vvenc/wiki/Usage) | [Performance](https://github.com/fraunhoferhhi/vvenc/wiki/Encoder-Performance) |
| --- | --- | --- |
| Compiling,<br />installing and<br />developing for VVenC | Using VVenC  | Encoder Performance<br />and comparisons

# VVenC: Fraunhofer Versatile Video Encoder

VVenC is a fast and efficient VVC encoder implementation. After the release of the initial version in September 2020,
performance and runtime are improved in each next version.

The graph below shows the presets' development over time in multi-threaded operation (0.1-0.2: 6 threads, 8 threads for later versions).

![VVenC MT preset history](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.1-1.3.png)

## Overview
In July 2020, the Joint Video Experts Team (JVET), a collaborative project of the ITU-T Video Coding Experts Group (VCEG) and ISO/IEC Moving Picture Experts Group (MPEG), has finalized a new video coding standard called Versatile Video Coding (VVC) <sup>[1](#ref1)</sup> <sup>[2](#ref2)</sup>. VVC is the successor of the High Efficiency Video Coding (HEVC) standard <sup>[3](#ref3)</sup> <sup>[4](#ref4)</sup> and has been released by ITU-T as H.266 and by ISO/IEC as MPEG-I Part 3 (ISO/IEC 23090-3). The new standard targets a 50% bit-rate reduction over HEVC at the same visual quality. In addition, VVC proves to be truly versatile by including tools for efficient coding of video content in emerging applications, e.g. high dynamic range (HDR), adaptive streaming, computer generated content as well as immersive applications like 360 degree video and augmented reality (AR).  

The Fraunhofer Versatile Video Encoder (VVenC) <sup>[5](#ref5)</sup> development was initiated to provide a publicly available, fast and efficient VVC encoder implementation. The VVenC software is based on VTM <sup>[6](#ref6)</sup>, with optimizations including software redesign to mitigate performance bottlenecks, extensive SIMD optimizations, improved encoder search algorithms and multi-threading support to exploit parallelization. Additionally, VVenC supports real-world encoder features, including frame-level rate control and perceptually optimized encoding in order to provide a flexible, fast and easy to use video encoding solution for the VVC standard.  

Bit-streams encoded with VVenC can be decoded by any VVC standard compliant decoder, e.g.the fast Fraunhofer Versatile Video Decoder (VVdeC) <sup>[7](#ref7)</sup>. Alternatively, the VTM reference software decoder solution can be used. Resulting encoded raw VVC bitstreams can be encapsulated into multimedia files and used in multimedia pipelines as described in <sup>[8](#ref8)</sup>.  

### Features at a glance

* Easy to use encoder implementation with five predefined quality/speed presets.
* Optimized VVC encoder providing speedups between 17x and 1300x over VTM-14.2 for HD and UHD test sequences depending on the chosen quality/speed preset.
* Perceptual optimization to improve subjective video quality.
* Frame-level rate control supporting VBR encoding.
* Expert mode encoder interface available, allowing fine-grained control of the encoding process.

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

## References
* <a name="ref1">[1]</a> B. Bross, Y.-K. Wang, Y. Ye, S. Liu, J. Chen, G. J. Sullivan, and J.-R. Ohm, “Overview of the Versatile Video Coding (VVC) Standard and its Applications,” IEEE Transactions on Circuits and Systems for Video Technology, doi: 10.1109/TCSVT.2021.3101953, 2021.  
* <a name="ref2">[2]</a> ITU-T and ISO/IEC JTC 1, Versatile Video Coding, Rec. ITU-T H.266 and ISO/IEC 23090-3
(VVC), Aug. 2020.  
* <a name="ref3">[3]</a> G. J. Sullivan, J.-R. Ohm, W.-J. Han, and T. Wiegand, “Overview of the High Efficiency Video Coding (HEVC) Standard,” IEEE Transactions on Circuits and Systems for Video Technology,
vol. 22, no. 12, pp. 1649–1668, 2012.  
* <a name="ref4">[4]</a> ITU-T and ISO/IEC JTC 1, High Efficiency Video Coding, Rec. ITU-T H.265 and ISO/IEC
23008-2 (HEVC), Apr. 2013 (and subsequent editions).  
* <a name="ref5">[5]</a> A. Wieckowski et al., "VVenC: An Open And Optimized VVC Encoder Implementation," 2021 IEEE International Conference on Multimedia & Expo Workshops (ICMEW), 2021, pp. 1-2, doi: 10.1109/ICMEW53276.2021.9455944.  
* <a name="ref6">[6]</a> VTM software repository, version VTM-14.2. Available online: https://vcgit.hhi.fraunhofer.de/jvet/VVCSoftware_VTM  
* <a name="ref7">[7]</a> VVdeC software repository. Available online: https://github.com/fraunhoferhhi/vvdec  
* <a name="ref8">[8]</a> A. Wieckowski, C. Lehmann, B. Bross, D. Marpe, T. Biatek, M. Raulet, and J. Le Feuvre,
“A Complete End-To-End Open Source Toolchain for the Versatile Video Coding (VVC) Standard,“ 29th ACM International Conference on Multimedia (MM’21), 2021. doi: 10.1145/3474085.3478320  
