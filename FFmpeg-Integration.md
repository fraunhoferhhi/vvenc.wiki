Currently there is no official support for VVC in FFmpeg. But community patches have been submitted, so it is possible to apply them manually.

The submitted patch series is called ['Add support for H266/VVC'](https://patchwork.ffmpeg.org/project/ffmpeg/list/?series=8138) and adds support for VVdeC and VVenC to FFmpeg.

* To build FFmpeg the general compilation guide is needed:  
[https://trac.ffmpeg.org/wiki/CompilationGuide](https://trac.ffmpeg.org/wiki/CompilationGuide)

* To patch FFmpeg for VVenC and VVdeC support follow the guide depending on your operating system.

# Linux

0. Build and install VVenC and VVdeC onto your system
1. Download the VVC patchset from ffmpeg patchwork  
* `wget -O Add-support-for-H266-VVC.patch https://patchwork.ffmpeg.org/series/8138/mbox/`  
2. Clone FFmpeg and to into the downloaded folder  
* `git clone https://git.ffmpeg.org/ffmpeg.git ffmpeg`
* `cd ffmpeg`
3. Patch FFmpeg with the downloaded patch file for VVC support  
* `git apply --check ../Add-support-for-H266-VVC.patch`  
* `git apply ../Add-support-for-H266-VVC.patch`  
4. Configure and build FFmpeg  
* `./configure  --enable-pthreads --enable-pic --arch=amd64 --enable-libvvdec --enable-libvvenc`  
  * Add more options to your configure command to enable all needed tools and codecs
* `make`  
5. Install ffmpeg (optional step)  
* `sudo make install`  

# MacOS

For MacOS you can follow the guidelines for Linux.  
When running on an ARM device (M1 and M2 processors) change the architecture to `--arch=arm64` in the configure command.

# Windows

As building FFmpeg for Windows can be tricky, we recommend the [Media Autobuild Suite](https://github.com/m-ab-s/media-autobuild_suite).  
VVenC and VVdeC are already part of the suite and must be enabled during the script setup to get VVC support in FFmpeg.

Follow the guide given in the Media Autobuild Suite to build FFmpeg.

1. Clone the media-autobuild_suite  
* `git clone https://github.com/m-ab-s/media-autobuild_suite`  
* `cd media-autobuild_suite`  
2. Patch media-autobuild_suite to enable ffmpeg with vvc support  
*  Open the file `media-autobuild_suite/build/media-suite_compile.sh` in your favorite Editor
* Search for line `lib/cmake/vvenc/vvencConfig.cmake)`:
```sh
if [[ $bits = 64bit && $vvenc = y ]] &&
     do_vcs "$SOURCE_REPO_LIBVVENC"; then
 # vvenc implementation
fi
```
*  change the line `fi` to following code:
```sh
else
    pc_exists libvvenc || do_removeOption "--enable-libvvenc"
fi
```
* Search for line `lib/cmake/vvdec/vvdecConfig.cmake)`:
```sh
if [[ $bits = 64bit && $vvdec= y ]] &&
     do_vcs "$SOURCE_REPO_LIBVVDEC"; then
 # vvdecimplementation
fi
```
*  change the line `fi` to following code:
```sh
else
    pc_exists libvvdec || do_removeOption "--enable-libvvdec"
fi
```
* Search for line `do_changeFFmpegConfig`:  
```sh
do_changeFFmpegConfig "$license"
```
* Go into next line and insert the following code:  
```sh
if [[ $bits = 64bit ]] && enabled_any libvvdec libvvenc; then
    do_patch "https://patchwork.ffmpeg.org/series/8138/mbox/" am  ||
    do_removeOptions "--enable-libvvdec --enable-libvvenc"
fi
```
* Save and close the file `media-autobuild_suite/build/media-suite_compile.sh`
* Open the file `media-autobuild_suite/media-autobuild_suite.bat` in your favorite Editor
* Search for the line:  
    `libdav1d libaom --disable-debug libfdk-aac`
* Change the line to:  
    `libdav1d libaom --disable-debug libfdk-aac libvvdec libvvenc`
* Save and close the file `media-autobuild_suite/media-autobuild_suite.bat`

3. Open the Windows PowerShell and run:  
`media-autobuild_suite.bat`
4. Follow the instructions given by the script and enable VVenC and VVdeC when asked

# Usage

## Check for valid FFmpeg installation
`ffmpeg -hide_banner -codecs | grep vvc`  
`DEV.L. vvc                  H.266 / VVC (Versatile Video Coding) (decoders: libvvdec ) (encoders: libvvenc )`  

## Available options
Run FFmpeg full help to see available options
`ffmpeg -h full`

`libvvenc-vvc encoder AVOptions:`  
`  -preset            <int>        E..V....... set encoding preset(0: faster - 4: slower (from 0 to 4) (default medium)`  
`     faster          0            E..V....... 0`  
`     fast            1            E..V....... 1`  
`     medium          2            E..V....... 2`  
`     slow            3            E..V....... 3`  
`     slower          4            E..V....... 4`  
`  -qp                <int>        E..V....... set quantization (from 0 to 63) (default 32)`  
`  -period            <int>        E..V....... set (intra) refresh period in seconds (from 1 to INT_MAX) (default 1)`  
`  -subjopt           <boolean>    E..V....... set subjective (perceptually motivated) optimization (default true)`  
`  -vvenc-params      <dictionary> E..V....... set the vvenc configuration using a :-separated list of key=value parameters`  
`  -levelidc          <int>        E..V....... vvc level_idc (from 0 to 105) (default 0)`  
`     0               0            E..V....... auto`  
`     1               16           E..V....... 1`  
`     2               32           E..V....... 2`  
`     2.1             35           E..V....... 2.1`  
`     3               48           E..V....... 3`  
`     3.1             51           E..V....... 3.1`  
`     4               64           E..V....... 4`  
`     4.1             67           E..V....... 4.1`  
`     5               80           E..V....... 5`  
`     5.1             83           E..V....... 5.1`  
`     5.2             86           E..V....... 5.2`  
`     6               96           E..V....... 6`  
`     6.1             99           E..V....... 6.1`  
`     6.2             102          E..V....... 6.2`  
`     6.3             105          E..V....... 6.3`  
`  -tier              <int>        E..V....... set vvc tier (from 0 to 1) (default main)`  
`     main            0            E..V....... main`  
`     high            1            E..V....... high`  

# Disclaimer
This installation guide will only work as long as the patch series can be merged with the FFmpeg master.  
The used patchset is an community submitted patch and not merged into the master nor checked by the developer team.  
This guide was tested with the FFmpeg commit `faf0afb5d9`.









