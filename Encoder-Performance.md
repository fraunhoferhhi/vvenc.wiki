The encoder performance tests focus on the most relevant HD (1920x1080) and UHD
(3840x2160) resolution use cases, in the following denoted as HD4K use case, with random
access encoding as defined in the JVET common test conditions (CTC) <sup>[10](#ref10)</sup>. Unless stated
otherwise, all presented results are shown for the CTC test sequences, i.e. classes A1 and A2 for
UHD and class B for HD sequences. Constant QP encoding is used with QP values of 22, 27, 32
and 37 according to VTM CTC. Reported rate distortion results are calculated as Bjøntegaard
delta rate (BD-rate) <sup>[11](#ref11)</sup><sup>[12](#ref12)</sup> to evaluate the compression performance based on the following
weighted average of peak signal-to-noise ratio (PSNR) and multiscale structural similarity measure
(MS-SSIM) <sup>[13](#ref13)</sup> values per color component:

![f1]

![f2]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=PSNR_Y_U_V=\frac{1}{8}(6*PSNR_Y%2BPSNR_C_B%2BPSNR_C_R)

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=MSSSIM_Y_U_V=\frac{1}{8}(6*MSSSIM_Y%2BMSSSIM_C_B%2BMSSSIM_C_R)

For VVenC and x265, multi-threading with 8 threads has been enabled to generate results. For
HM and VTM, multi-threading is not supported. All tests have been performed on Supermicro
servers with Intel Xeon processors E5-2697A v4 @2.6GHz.

# PSNR Optimized Use Case

The PSRN(YUV) BD-rate gain of VVenC over the HEVC test model reference software HM-16.24 is shown in _Figure 1_. PSNR(YUV) BD-rate represents the approximate average bit-rate savings between two encoders for the same objective quality (PSNR(YUV)). Here lower values mean larger bit-rate savings with respect to the HM-16.24 anchor. Please note the logarithmic scale of the relative encoder runtime in comparison to HM-16.24.  

With the slower preset and multi-threading enabled the BD-rate gain of VVenC over HM is similar to VTM-15.0 common test conditions (CTC), but a speedup of more than 17x for HD4K sequences is achieved over VTM.  

With the faster preset and multi-threading the BD-rate gain over HM is still approx. 10.4%, with a speedup of more than 1300x for HD4K over VTM. Comparing the runtime with HM gives a speedup of around 180x.  

As a good tradeoff between encoder runtime and BD-rate performance, we recommend the medium preset with multi-threading enabled. Here, the BD-rate gain over HM is approx. 33.3%, which is close to the slower preset and VTM CTC, but in comparison to VTM-15.0 the encoder runs 210x faster for HD4K sequences. Compared to HM-16.24 this is an encoder runtime
speedup of 29x. A summary of all results is shown in the _Table III_.

_Table III: PSNR(YUV) BD-rate and multi-threaded (8 threads) encoder speedup for HD, UHD and both test sequences._

<table>
  <tr>
    <td></td>
    <td colspan="3" align="center" valign="center"><strong>HD</strong></td>
    <td colspan="3" align="center" valign="center"><strong>UHD</strong></td>
    <td colspan="3" align="center" valign="center"><strong>HD4K</strong></td>
  </tr>
  <tr>
    <td><strong>Preset</strong></td>
    <td>PSNR<br />BD-rate<br />vs. HM</td>
    <td>Speedup<br />vs. HM</td>
    <td>Speedup<br />vs. VTM</td>
    <td>PSNR<br />BD-rate<br />vs. HM</td>
    <td>Speedup<br />vs. HM</td>
    <td>Speedup<br />vs. VTM</td>
    <td>PSNR<br />BD-rate<br />vs. HM</td>
    <td>Speedup<br />vs. HM</td>
    <td>Speedup<br />vs. VTM</td>
  </tr>
  <tr>
    <td><strong>faster</strong></td>
    <td align="right">-7.9%</td>
    <td align="right">160x</td>
    <td align="right">1200x </td>
    <td align="right">-12.4%</td>
    <td align="right">190x</td>
    <td align="right">1400x</td>
    <td align="right">-10.4%</td>
    <td align="right">180x</td>
    <td align="right">1300x</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">-21.4%</td>
    <td align="right">92x</td>
    <td align="right">700x </td>
    <td align="right">-24.0%</td>
    <td align="right">110x</td>
    <td align="right">780x</td>
    <td align="right">-22.8%</td>
    <td align="right">100x</td>
    <td align="right">740x</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">-31.7%</td>
    <td align="right">25x</td>
    <td align="right">190x </td>
    <td align="right">-34.6%</td>
    <td align="right">33x</td>
    <td align="right">240x</td>
    <td align="right">-33.3%</td>
    <td align="right">29x</td>
    <td align="right">210x</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">-35.3%</td>
    <td align="right">8.7x</td>
    <td align="right">66x</td>
    <td align="right">-38.0%</td>
    <td align="right">12x</td>
    <td align="right">88x</td>
    <td align="right">-36.8%</td>
    <td align="right">10x</td>
    <td align="right">77x</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">-38.8%</td>
    <td align="right">1.9x</td>
    <td align="right">14x </td>
    <td align="right">-41.5%</td>
    <td align="right">2.6x</td>
    <td align="right">19x</td>
    <td align="right">-40.3%</td>
    <td align="right">2.3x</td>
    <td align="right">17x</td>
  </tr>
</table>

![VVenC MT preset history](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.1-1.4.png)

_Figure 1: PSNR(YUV) BD-rate gain and relative encoder runtime for VVenC in comparison to HM-16.24 and VTM (JVET HD and UHD test sequences, MCTF enabled for HM-16.24 and VTM-15.0). Results are given for the 5 preset options: faster, fast, medium, slow and slower. VVenC is running multi-threaded using 6 threads for version <= 0.2 and 8 threads for version >=1.0. Lower PSNR YUV BD-rate values mean a better compression for the same objective quality in terms of PSNR(YUV)_

Additionally, _Figure 2_ includes multi-threaded results for the HEVC open-source encoder x265 v3.4 at comparable speed presets <sup>[14](#ref14)</sup>. For the comparison with VVenC, also x265 was configured to run with 8 threads. Besides sequence-specific parameters, the following parameter settings have been used for x265:

`--preset {0,1,2,3,…,9} --tune psnr --crf {17,22,27,32} --keyint 1s --min-keyint 1s --profile main10 --output-depth 10`

![VVenC MT preset](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.4.0.png)

_Figure 2: PSNR(YUV) BD-rate gain and relative encoder runtime in comparison to HM-16.24 for VVenC and x265 running with 8 threads. Lower PSNR YUV BD-rate values mean a better compression for the same objective quality in terms of PSNR(YUV)._


# Perceptually optimized quantization parameter adaption

To improve the perceived (subjective) coding quality, VVenC supports a low-complexity quantization parameter adaptation (QPA) algorithm based on a model of the human visual system. To evaluate the quality of the perceptually optimized quantization parameter adaptation (PQPA), MS-SSIM(YUV) is used.  

In _Figure 3_ the MS-SSIM(YUV) BD-rate gain of VVenC over the HEVC test model reference software HM-16.24 is shown (lower is better). For VTM simulation, common test conditions CTC with additional PQPA is used (**--PerceptQPA=1**). With PQPA enabled, the speedups achieved over HM and VTM are similar to the Non-PQPA results presented in the previous section. This demonstrates
the low-complexity nature of the PQPA algorithm. Comparing the MS-SSIM YUV based BD-rates, additional bit-rate reduction can be achieved. Especially for the slower preset, an MS-SSIM BD-rate gain of more than 4% over VTM CTC without PQPA is realized. We recommend using the medium preset with multi-threading and PQPA enabled as a good tradeoff between encoder runtime and resulting perceived video quality. A summary of the MS-SSIM YUV results for PQPA is shown in _Table IV_.

![VVenC MT QPA preset history](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.1-1.4_qpa.png)

_Figure 3: MS-SSIM YUV BD-rate gain and encoder runtime in comparison to HM-16.24 for VTM and VVenC with perceptually optimized quantization parameter adaptation enabled for HD4K sequences (MCTF enabled for HM-16.24 and VTM-15.0). VVenC results are given for the 5 preset options: faster, fast, medium, slow and slower. VVenC is running multi-threaded using 6 threads for version <= 0.2 and 8 threads for version >=1.0. Lower MS-SSIM YUV BD-rate values mean a better compression for the same quality in terms of MS-SSIM(YUV)._

Additionally, _Figure 4_ includes multi-threaded results for the HEVC open-source encoder x265 v3.4 tuned for SSIM at comparable speed presets <sup>[14](#ref14)</sup>. For the comparison with VVenC, also x265 was configured to run with 8 threads. Besides sequence-specific parameters, the following parameter settings have been used for x265:

`--preset {0,1,2,3,…,9} --tune ssim --crf {17,22,27,32} --keyint 1s --min-keyint 1s --profile main10 --output-depth 10`

![VVenC MT QPA](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.4.0_qpa.png)

_Figure 4: MS-SSIM(YUV) BD-rate gain and encoder runtime in comparison to HM-16.24 for VVenC with QPA enabled and x265 with --tune=ssim. Both VVenC and x265 are running with 8 threads. Lower YUV MS-SSIM YUV BD-rate values mean a better compression for the same quality in terms of MS-SSIM(YUV)._

A summary of the MS-SSIM(YUV) results for PQPA is shown in the _Table IV_.

_Table IV: MS-SSIM(YUV) BD-rate gain and multi-threaded encoder speedup for HD and UHD test sequences
for VVenC with perceptually optimized QPA enabled._

<table>
  <tr>
    <td></td>
    <td colspan="3" align="center" valign="center"><strong>HD</strong></td>
    <td colspan="3" align="center" valign="center"><strong>UHD</strong></td>
    <td colspan="3" align="center" valign="center"><strong>HD4K</strong></td>
  </tr>
  <tr>
    <td><strong>Preset</strong></td>
    <td>SSIM<br />BD-rate<br />vs. HM</td>
    <td>Speedup<br />vs. HM</td>
    <td>Speedup<br />vs. VTM</td>
    <td>SSIM<br />BD-rate<br />vs. HM</td>
    <td>Speedup<br />vs. HM</td>
    <td>Speedup<br />vs. VTM</td>
    <td>SSIM<br />BD-rate<br />vs. HM</td>
    <td>Speedup<br />vs. HM</td>
    <td>Speedup<br />vs. VTM</td>
  </tr>
  <tr>
    <td><strong>faster</strong></td>
    <td align="right">-16.1%</td>
    <td align="right">150x</td>
    <td align="right">1200x</td>
    <td align="right">-14.9%</td>
    <td align="right">180x</td>
    <td align="right">1500x</td>
    <td align="right">-15.4%</td>
    <td align="right">170x</td>
    <td align="right">1300x</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">-28.3%</td>
    <td align="right">89x</td>
    <td align="right">700x</td>
    <td align="right">-27.2%</td>
    <td align="right">100x</td>
    <td align="right">830x</td>
    <td align="right">-27.7%</td>
    <td align="right">97x</td>
    <td align="right">770x</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">-36.7%</td>
    <td align="right">24x</td>
    <td align="right">190x</td>
    <td align="right">-37.7%</td>
    <td align="right">32x</td>
    <td align="right">260x</td>
    <td align="right">-37.3%</td>
    <td align="right">28x</td>
    <td align="right">220x</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">-40.0%</td>
    <td align="right">8.7x</td>
    <td align="right">68x</td>
    <td align="right">-41.1%</td>
    <td align="right">12x</td>
    <td align="right">97x</td>
    <td align="right">-40.6%</td>
    <td align="right">10x</td>
    <td align="right">83x</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">-42.6%</td>
    <td align="right">1.9x</td>
    <td align="right">15x</td>
    <td align="right">-44.3%</td>
    <td align="right">2.6x</td>
    <td align="right">21x</td>
    <td align="right">-43.5%</td>
    <td align="right">2.3x</td>
    <td align="right">18x</td>
  </tr>
</table>

# Multi-Threading

In Figure 5 the multi-threading performance scaling is shown for the faster and fast presets for up to 16 threads and up to 32 threads for HD and UHD test sequences respectively (for version 0.3.0.0). Additionally, the scaling for the medium preset for up to 16 threads is given. The advanced threading since version 0.3 greatly improves scaling over earlier versions. It is apparent, that the threading performance is better with the fast and faster presets when utilizing more than 8 cores for HD or 12 for UHD.

![VVenC MT HD](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.3.0.0_mt_HD.png)

![VVenC MT UHD](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.3.0.0_mt_UHD.png)

_Figure 5: Multi-threading speedup dependent on the number of used threads for version 0.3.0.0. The tests were performed on high-performance computer with an AMD EPYC 7502P 32-core processor._

While the current multi-threading approach has only minimal influence on the compression performance of less than 1% bit-rate increase for the same visual quality, there are additional options allowing to significantly increase the multi-threading performance.

When operating the encoder in an area where the speedup curve saturates, the multi-threading performance can be improved by setting some additional parameters. For all presets --WaveFrontSynchro=1 can be enabled, which reduces the encoding lag of CTU lines within a picture. Additionally, for medium, slow and slower presets, --CTUSize=64 can be set, allowing it to achieve a scaling similar to the faster and fast presets. Both options are only available in the expert app and come with a gain trade-off. The latter option is enabled by default for the fast and faster preset. Since version 1.3.0, tile parallelism can be enabled by adding --Tiles=CxR to the full featured encoder command line or --tiles CxR to the smple encoder command line. C and R specify the number of tile columns and rows, respectively. Tile parallelism can be beneficial when the threading speedup saturates, especially for low CTU sizes and large resolutions, but it also comes at an efficiency trade-off.

# Rate control

To support encoding with a predefined target rate instead of fixed QP in which the final bitrate is generally unknown beforehand, VVenC includes one- and two-pass rate control. The one-pass rate control uses limited information about the sequence and is intended for applications where encoder latency is a critical factor. On the other hand, two-pass rate control includes the first pass in which the statistics for the encoded sequence are collected. This information is then used in the second pass to improve the rate control performance at a cost of the encoding time increase.

PSNR(YUV) BD-rate results of both rate control versions for HD4K content over a fixed QP VVenC encoding are shown in Table V. It should be noted that 10-second versions of CTC sequences from classes A1 and A2 are used for the rate control tests. The target rates for the rate control runs were set based on the resulting target rates from the fixed QP runs. All runs were executed fixed QP encoding. At the same time, the relative complexity of the two-pass approach is decreasing as presets become slower due to the constant complexity of the first pass. The one-pass approach achieves acceptable BD-rate performance while keeping the encoding runtime overhead low, especially for faster presets. The average bitrate deviation for one-pass approach is around 1.1%, while in the two-pass case it is around 0.6%. using 8 threads. The BD-rate performance of the two-pass version is almost the same as that of fixed QP encoding. At the same time, the relative complexity of the two-pass approach is decreasing as presets become slower due to the constant complexity of the first pass. The one-pass approach achieves acceptable BD-rate performance while keeping the encoding runtime overhead low, especially for faster presets. The average bitrate deviation for one-pass approach is around 1.1%, while in the two-pass case it is around 0.6%.

_Table V: MS-SSIM(YUV) PSNR(YUV) BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K
sequences in comparison to a VVenC fixed QP encoding for all presets. Encoders were running with 8 threads_

<table>
  <tr>
    <td></td>
    <td colspan="6" align="center" valign="center"><strong>HD4K</strong></td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2" align="center" valign="center"><strong>1-pass RC</strong></td>
    <td colspan="2" align="center" valign="center"><strong>Look-ahead RC</strong></td>
    <td colspan="2" align="center" valign="center"><strong>2-pass RC</strong></td>
  </tr>
  <tr>
    <td><strong>Preset</strong></td>
    <td>PSNR(YUV)<br />BD-rate vs.<br />Fixed QP</td>
    <td>Encoding<br />Time vs.<br />Fixed QP</td>
    <td>PSNR(YUV)<br />BD-rate vs.<br />Fixed QP</td>
    <td>Encoding<br />Time vs.<br />Fixed QP</td>
    <td>PSNR(YUV)<br />BD-rate vs.<br />Fixed QP</td>
    <td>Encoding<br />Time vs.<br />Fixed QP</td>
  </tr>
  <tr>
    <td><strong>faster</strong></td>
    <td align="right">7.43%</td>
    <td align="right">113%</td>
    <td align="right">0.50% </td>
    <td align="right">130%</td>
    <td align="right">-0.58%</td>
    <td align="right">141%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">7.61%</td>
    <td align="right">112%</td>
    <td align="right">1.20%</td>
    <td align="right">121%</td>
    <td align="right">-0.08%</td>
    <td align="right">128%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">6.76%</td>
    <td align="right">128%</td>
    <td align="right">1.55%</td>
    <td align="right">110%</td>
    <td align="right">0.37%</td>
    <td align="right">112%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">6.90%</td>
    <td align="right">132%</td>
    <td align="right">1.72%</td>
    <td align="right">106%</td>
    <td align="right">0.52%</td>
    <td align="right">109%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">6.85%</td>
    <td align="right">132%</td>
    <td align="right">1.67%</td>
    <td align="right">103%</td>
    <td align="right">0.65%</td>
    <td align="right">105%</td>
  </tr>
</table>

For the improved perceived video quality, the rate control can be used in combination with PQPA.
The MS-SSIM(YUV) BD-rate results for a combination of rate control and QPA over a fixed QP VVenC
encoding with QPA are shown in _Table VI_. The results are similar to the results shown in Table V,
apart from the higher BD-rates for one-pass rate control.

_Table VI: MS-SSIM(YUV) BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding with QPA for all presets. Encoders were running with 8 threads._

<table>
  <tr>
    <td></td>
    <td colspan="6" align="center" valign="center"><strong>HD4K</strong></td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2" align="center" valign="center"><strong>1-pass RC</strong></td>
    <td colspan="2" align="center" valign="center"><strong>Look-ahead RC</strong></td>
    <td colspan="2" align="center" valign="center"><strong>2-pass RC</strong></td>
  </tr>
  <tr>
    <td><strong>Preset</strong></td>
    <td>PSNR(YUV)<br />BD-rate vs.<br />Fixed QP<br />with QPA</td>
    <td>Encoding<br />Time vs.<br />Fixed QP<br />with QPA</td>
    <td>PSNR(YUV)<br />BD-rate vs.<br />Fixed QP<br />with QPA</td>
    <td>Encoding<br />Time vs.<br />Fixed QP<br />with QPA</td>
    <td>PSNR(YUV)<br />BD-rate vs.<br />Fixed QP<br />with QPA</td>
    <td>Encoding<br />Time vs.<br />Fixed QP<br />with QPA</td>
  </tr>
  <tr>
    <td><strong>faster</strong></td>
    <td align="right">16.93%</td>
    <td align="right">119%</td>
    <td align="right">1.21% </td>
    <td align="right">132%</td>
    <td align="right">-0.18%</td>
    <td align="right">145%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">16.73%</td>
    <td align="right">118%</td>
    <td align="right">1.26%</td>
    <td align="right">124%</td>
    <td align="right">0.5%</td>
    <td align="right">134%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">15.85%</td>
    <td align="right">123%</td>
    <td align="right">1.75%</td>
    <td align="right">113%</td>
    <td align="right">0.58%</td>
    <td align="right">114%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">15.96%</td>
    <td align="right">129%</td>
    <td align="right">1.87%</td>
    <td align="right">106%</td>
    <td align="right">1.07%</td>
    <td align="right">107%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">16.33%</td>
    <td align="right">132%</td>
    <td align="right">1.77%</td>
    <td align="right">103%</td>
    <td align="right">0.77%</td>
    <td align="right">103%</td>
  </tr>
</table>

## Experimental pre-analysis for single-pass rate control

VVenC 1.3.0 includes a new experimental algorithm for look-ahead based single-pass rate
control, offering improved objective and subjective performance over VVenC's existing single-
pass rate control method (see the results in Table V and Table VI). This new algorithm can be
activated using **--LookAhead=1** in the full feature application's command-line, e.g., as follows:

`vvencFFapp options --TargetBitrate=1000000 --NumPasses=1 --LookAhead=1`

The look-ahead duration used by this experimental mode is currently set to match the Intra period,
causing excessive RAM consumption. Therefore, it is currently disallowed with long Intra periods.

# References
* <a name="ref10">[10]</a> F. Bossen, J. Boyce, X. Li, V. Seregin, and K. Suehring, “JVET common test conditions and software reference configurations for SDR video,” document JVET-N1010, Joint Video Experts Team (JVET), Apr. 2019.
* <a name="ref11">[11]</a> G. Bjøntegaard, “Improvement of BD-PSNR Model,” Doc. VCEG-AI11 of ITU-T SG16/Q6, Berlin, Germany, July 2008. [Online]. Available: http://wftp3.itu.int/av-arch/video-site/0807_Ber/
* <a name="ref12">[12]</a> ITU-T and ISO/IEC JTC 1, Working practices using objective metrics for evaluation of video coding efficiency experiments, Technical Paper ITU-T HSTP-VID-WPOM and ISO/IEC DTR 23002-8, 2020.
* <a name="ref13">[13]</a> Z. Wang, E. Simoncelli, and A. C. Bovik, “Multi-Scale Structural Similarity for Image Quality Assessment,” in Proc. IEEE Asilomar Conf. Signals, Systems, and Comp., Pacific Grove, 2003.
* <a name="ref14">[14]</a> x265 software repository, version 3.4. Available online: https://github.com/videolan/x265/tree/Release_3.4

