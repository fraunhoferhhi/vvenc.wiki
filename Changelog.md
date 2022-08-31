This sections shows all the changelog which includes records of major changes, new features and bug fixes.  
All White papers can also be found for each version.

# v1.6
* Speedups: 15% for faster, fast, medium, slower; 6% for slow
* Improvements to rate control stability, especially for single pass and high rates
* Various improvements, cleanups and fixes

# v1.5
* Speedups and improvements: 
  * faster: 10% speedup, 1.3% BD-rate gain
  * fast  : 12% speedup, 1.3% BD-rate gain
  * medium: 11% speedup
  * slow  :  8% speedup
  * slower:  6% speedup
* Improvements to rate control stability, mostly regarding to noisy input and scene changes
* Allowing arbitrary intra periods (not required to be multiples of the GOP size)
* Added a low-decoding-energy configuration roughly matching the medium preset
* Portability fixyed
* Multi-threading improvements
* Memory reduction

# v1.4.0
* White paper: please refer to this wiki
* Changed license to unmodified Clear BSD
* Explicitly added the authors as copyright holders
* Removed legacy 1-pass RC, now only allowing lookahead-based 1pRC
* Implemented GOP-based scene-cut detection allowing to insert I-frames instead of TL-0 B-frames
* Added header reading functionality
* Allowed specifying of bitrate using common suffixes (Mbps, M, Kbps, K, and bps)
* Integrated Y4M input support
* Various fixes and improvements
* Fixed TreatAsSubPic

# v1.3.1
* White paper: [VVenC v1.3.1](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v1.3.1-v1.pdf)
* Fixed tiles when QPA is enabled
* Fixed version prompt in the simple app, and aligned the prompts of simple and FF apps
* Added encoding for subpicture merging support

# v1.3.0
* Combined quality improvements and speedup improvements for all presets
* Introduce string API to set encoder configuration parameters
* Perceptual QPA improvements for lower bitrates
* Reduce overall encoder memory consumption
* Change logging interface to support multiple encoder instances
* Enable setting of fractional framerate
* Write HRD timing information per default into the bit-stream
* Add CRA with constrained RASL encoding (cra_cre), previously **--RPR=2**
* Added tile support and tile parallelism
* Experimental: Add pre-analysis to improve single pass rate control (currently expert app
only)

# v1.2.0
* White paper: [VVenC v1.2.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v1.2.0-v1.pdf)
* Major efficiency improvement for faster, minor speedups for fast and medium
* Implemented two-pass rate control encoding with separate encoder calls (storing the statistics data in a file)
* Added support for packed 10 bit YUV
* Improved single picture rate control
* Added IDR2 refresh type using IDR_W_RADL instead of IDR_N_LP in the first intra period
* Various improvements, cleanups and bugfixes

# v1.1.0
* White paper: [VVenC v1.1.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v1.1.0-v1.pdf)
* Speedups:
  * 20% for faster
  * 15% for fast
  * 7% for medium
* Added BCW
* Redefined the presets
* Improved SCC and 2-pass RC accuracy
* Various bugfixes and improvements

# v1.0.0
* White paper: [VVenC v1.0.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v1.0.0-v1.pdf)
* External interface rewritten to C
* New tool added: IBC
* Support for piped raw YUV input
* Improvements to rate control based on the XPSNR model
* Various bugfixes

# v0.3.1.0
* White paper: [VVenC v0.3.1.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.3.1-v1.pdf)
* Corrected compatibility with C++17
* Rate control cleanup (changes to external interface)
* Added vvencCfgExpert::m_log2MinCodingBlockSize interface variable
* Added Log2MinCodingBlockSize parameter to the expert app to restrict minimal allowed block size
* Fixed interaction between LMCS and ISP
* Fixed motion clipping in DMVR
* Reduced and defragmented memory usage
* Adapted and improved fast and faster presets
* Minor speed-ups to other presets

# v0.3.0.0
* White paper: [VVenC v0.3.0.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.3-v1.pdf) 
* Minor bugfixes
* Preset refinement
* Added HDR parameter support
* Memory reduction
* Improved multi-threading
* Added a mode allowing for RPR switching with constrained drift
* Additional improvements and speed-ups
* New parameters: **-aud**, **-vui**, **-hrd**, **-hdr** (controlling the generation of appropriate
* parameter sets and optimized HDR settings)
* Changed parameter: **--qpa** (now only 0/1)
* Lib-interface changed (unified between the apps, now supporting all options available to the expert app)

# v0.2.1.0
* White paper: [VVenC v0.2.1.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.2.1-v1.pdf)
* Harmonization of QPA and 2-pass rate control
* Memory savings
* Minor bugfixes

# v0.2.0.0
* White paper: [VVenC v0.2.0.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.2-r1.pdf)
* Changed the license to modified 3-clause BSD
* Bugfixes to AUD and Decoded Picture Hash SEI generation
* New tools added: Intra Sub-Partitions (ISP), Transform Skip Residual Coding (TSRC),
* Block-level Differential Pulse Code Modulation (BDPCM)
* Added 2-pass rate control
* Added 1-pass rate control support for GOP32
* Using GOP32 as default in all presets
* Added slower preset
* New simple-app parameters: **--refreshsec**, **--internal-bitdepth**, **--passes**, **--segment**
* Using GNUInstallDirs
* Using Cmake versioning
* Added basic tests (“make test”)
* Added address sanitizer support
* Many small speed-ups and improvements

# v0.1.0.1
* Fix for SIMD setting using the simple-app

# v0.1.0.0
* White paper: [VVenC v0.1.0.0](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-v0.1-v1.pdf)
* Initial release