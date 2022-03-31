The encoder performance tests focus on the most relevant HD (1920x1080) and UHD
(3840x2160) resolution use cases, in the following denoted as HD4K use case, with random
access encoding as defined in the JVET common test conditions (CTC) <sup>[10](#ref10)</sup>. Unless stated
otherwise, all presented results are shown for the CTC test sequences, i.e. classes A1 and A2 for
UHD and class B for HD sequences. Constant QP encoding is used with QP values of 22, 27, 32
and 37 according to VTM CTC. Reported rate distortion results are calculated as Bjøntegaard
delta rate (BD-rate) <sup>[11](#ref11)</sup><sup>,[12](#ref12)</sup> to evaluate the compression performance based on the following
weighted average of peak signal-to-noise ratio (PSNR) and multiscale structural similarity measure
(MS-SSIM) <sup>[13](#ref13)</sup> values per color component:

 _PSNR<sub>YUV</sub>_ = (6 * _PSNR<sub>Y</sub>_ + _PSNR<sub>Cb</sub>_ + _PSNR<sub>Cr</sub>_) / 8

 _MS-SSIM<sub>YUV</sub>_ = (6 * _MS-SSIM<sub>Y</sub>_ + _MS-SSIM<sub>Cb</sub>_ + _MS-SSIM<sub>Cr</sub>_) / 8

For VVenC and x265, multi-threading with 8 threads has been enabled to generate all results. For
HM and VTM, multi-threading is not supported. All tests have been performed on Supermicro
servers with Intel Xeon processors E5-2697A v4 @2.6GHz.

# PSNR Optimized Use Case

The PSNR<sub>YUV</sub> BD-rate gain of VVenC over the HEVC test model reference software HM-16.24 is shown in _Figure 1_. PSNR<sub>YUV</sub> BD-rate represents the approximate average bit-rate savings between two encoders for the same objective quality (as quantified by _PSNR<sub>YUV</sub>_ above). Here lower values mean larger bit-rate savings with respect to the HM-16.24 anchor. Please note the logarithmic scale of the relative encoder runtime in comparison to HM-16.24.

With the slower preset and multi-threading enabled the BD-rate gain of VVenC over HM is similar to VTM-15.0 common test conditions (CTC), but a speedup of more than 17x for HD4K sequences is achieved over VTM.  

With the faster preset and multi-threading the BD-rate gain over HM is still approx. 10.4%, with a speedup of more than 1300x for HD4K over VTM. Comparing the runtime with HM gives a speedup of around 180x.  

As a good tradeoff between encoder runtime and BD-rate performance, we recommend the medium preset with multi-threading enabled. Here, the BD-rate gain over HM is approx. 33.3%, which is close to the slower preset and VTM CTC, but in comparison to VTM-15.0 the encoder runs 210x faster for HD4K sequences. Compared to HM-16.24 this is an encoder runtime
speedup of 29x. A summary of all results is shown in _Table III_.

_Table III: PSNR<sub>YUV</sub> BD-rate and multi-threaded (8 threads) encoder speedup for HD, UHD and both test sequences._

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

_Figure 1: PSNR<sub>YUV</sub> BD-rate gain and relative encoder runtime for VVenC in comparison to HM-16.24 and VTM (JVET HD and UHD test sequences, MCTF enabled for HM-16.24 and VTM-15.0). Results are given for the 5 preset options: faster, fast, medium, slow and slower. VVenC is running multi-threaded using 6 threads for version <= 0.2 and 8 threads for version >=1.0. Lower PSNR YUV BD-rate values mean a better compression for the same objective quality in terms of PSNR<sub>YUV</sub>_

Additionally, _Figure 2_ includes multi-threaded results for the HEVC open-source encoder x265 v3.4 at comparable speed presets <sup>[14](#ref14)</sup>. For the comparison with VVenC, also x265 was configured to run with 8 threads. Besides sequence-specific parameters, the following parameter settings have been used for x265:

`--preset {0,1,2,3,…,9} --tune psnr --crf {17,22,27,32} --keyint 1s --min-keyint 1s --profile main10 --output-depth 10`

![VVenC MT preset](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.4.0.png)

_Figure 2: PSNR<sub>YUV</sub> BD-rate gain and relative encoder runtime in comparison to HM-16.24 for VVenC and x265 running with 8 threads. Lower PSNR YUV BD-rate values mean a better compression for the same objective quality in terms of PSNR<sub>YUV</sub>._


# Perceptually Optimized Quantization Parameter Adaptation

To improve the perceived (subjective) coding quality, VVenC supports a low-complexity quantization parameter adaptation (QPA) algorithm based on the simplified model of the human visual system adopted in the XPSNR psychovisual video quality measure <sup>[15](#ref15)</sup>. To evaluate the quality of the perceptually optimized quantization parameter adaptation (PQPA) especially in comparison to the approaches used in VTM and x265, MS-SSIM<sub>YUV</sub> as a measure of subjective video quality (see _MS-SSIM<sub>YUV</sub>_ above) is used.

In _Figure 3_ the MS-SSIM<sub>YUV</sub> BD-rate gain of VVenC over the HEVC test model reference software HM-16.24 is shown (lower is better). For VTM simulation, JVET's common test conditions CTC with additional PQPA are used (**--PerceptQPA=1**). With PQPA enabled, the speedups achieved over HM and VTM are similar to the Non-PQPA results presented in the previous section. This demonstrates
the low-complexity nature of the PQPA algorithm. Also, the MS-SSIM<sub>YUV</sub> based BD-rates show that additional bit-rate reduction can be achieved. Especially for the slower preset, an MS-SSIM BD-rate gain of more than 4% over VTM CTC without PQPA is realized. We recommend using the medium preset with multi-threading and PQPA enabled as a good tradeoff between encoder runtime and resulting perceived video quality. A summary of the MS-SSIM<sub>YUV</sub> results for PQPA is shown in _Table IV_.

![VVenC MT QPA preset history](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.1-1.4_qpa.png)

_Figure 3: MS-SSIM YUV BD-rate gain and encoder runtime in comparison to HM-16.24 for VTM and VVenC with perceptually optimized quantization parameter adaptation enabled for HD4K sequences (MCTF enabled for HM-16.24 and VTM-15.0). VVenC results are given for the 5 preset options: faster, fast, medium, slow and slower. VVenC is running multi-threaded using 6 threads for version <= 0.2 and 8 threads for version >=1.0. Lower MS-SSIM YUV BD-rate values mean a better compression for the same quality in terms of MS-SSIM<sub>YUV</sub>._

Additionally, _Figure 4_ includes multi-threaded results for the HEVC open-source encoder x265 v3.4 tuned for SSIM at comparable speed presets <sup>[14](#ref14)</sup>. For the comparison with VVenC, also x265 was configured to run with 8 threads. Besides sequence-specific parameters, the following parameter settings have been used for x265:

`--preset {0,1,2,3,…,9} --tune ssim --crf {17,22,27,32} --keyint 1s --min-keyint 1s --profile main10 --output-depth 10`

![VVenC MT QPA](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.4.0_qpa.png)

_Figure 4: MS-SSIM<sub>YUV</sub> BD-rate gain and encoder runtime in comparison to HM-16.24 for VVenC with QPA enabled and x265 with --tune=ssim. Both VVenC and x265 are running with 8 threads. Lower YUV MS-SSIM YUV BD-rate values mean a better compression for the same quality in terms of MS-SSIM<sub>YUV</sub>._

A summary of the MS-SSIM<sub>YUV</sub> results for PQPA is shown in _Table IV_.

_Table IV: MS-SSIM<sub>YUV</sub> BD-rate gain and multi-threaded encoder speedup for HD and UHD test sequences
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

When operating the encoder in an area where the speedup curve saturates, the multi-threading performance can be improved by setting some additional parameters. For all presets **--WaveFrontSynchro=1** can be enabled, which reduces the encoding lag of CTU lines within a picture. Additionally, for medium, slow and slower presets, **--CTUSize=64** can be set, allowing it to achieve a scaling similar to the faster and fast presets. Both options are only available in the expert app and come with a gain trade-off. The latter option is enabled by default for the fast and faster presets. Since version 1.3.0, tile parallelism can be enabled by adding **--Tiles=CxR** to the full featured encoder command line or **--tiles CxR** to the simple encoder command line. C and R specify the number of tile columns and rows, respectively. Tile parallelism can be beneficial when the threading speedup saturates, especially for small CTU sizes and large resolutions, but it also comes at an efficiency trade-off.

# Rate Control

To support encoding with a predefined target rate instead of fixed QP in which the final bitrate is generally unknown beforehand, VVenC includes one- and two-pass rate control. The one-pass rate control uses a short look-ahead window to collect some information about the sequence and is intended for applications where encoder latency is a critical factor. On the other hand, the two-pass rate control includes a first pass in which the statistics for the encoded sequence are collected. This information is then used in the second pass to improve the rate control performance at a cost of the encoding time increase.

PSNR<sub>YUV</sub> BD-rate results of both rate control variants for HD4K content over a fixed QP VVenC encoding are shown in Table V. It should be noted that 10-second versions of the CTC sequences from classes A1 and A2 are used for the rate control tests. The target rates for the rate control runs were set based on the resulting target rates from the fixed QP runs. All runs were executed using 8 threads and an Intra period of 1 second. The one-pass approach achieves BD-rate performance that is similar to that of the fixed QP encoding, while keeping the encoding runtime overhead low. The BD-rate performance of the two-pass version is sometimes even better than that of the fixed QP encoding. For both rate control variants, the computational overhead is decreasing as presets become slower due to the constant complexity of the look-ahead pass. The average bitrate deviation for the one-pass approach is around 2%, while in the two-pass case it is around 0.7%.

_Table V: PSNR<sub>YUV</sub> BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding for all presets. Encoders were running with 8 threads and version 1.4.0._

<table>
  <tr>
    <td></td>
    <td colspan="6" align="center" valign="center"><strong>HD4K</strong></td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2" align="center" valign="center"><strong>1-pass RC</strong></td>
    <td colspan="2" align="center" valign="center"><strong>2-pass RC</strong></td>
  </tr>
  <tr>
    <td><strong>Preset</strong></td>
    <td>PSNR<sub>YUV</sub><br />BD-rate vs.<br />Fixed QP</td>
    <td>Encoding<br />Time vs.<br />Fixed QP</td>
    <td>PSNR<sub>YUV</sub><br />BD-rate vs.<br />Fixed QP</td>
    <td>Encoding<br />Time vs.<br />Fixed QP</td>
  </tr>
  <tr>
    <td><strong>faster</strong></td>
    <td align="right">0.55% </td>
    <td align="right">125%</td>
    <td align="right">-0.48%</td>
    <td align="right">142%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">0.65%</td>
    <td align="right">117%</td>
    <td align="right">-0.08%</td>
    <td align="right">129%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">1.17%</td>
    <td align="right">105%</td>
    <td align="right">0.60%</td>
    <td align="right">110%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">1.33%</td>
    <td align="right">100%</td>
    <td align="right">0.73%</td>
    <td align="right">106%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">1.07%</td>
    <td align="right">97%</td>
    <td align="right">0.83%</td>
    <td align="right">103%</td>
  </tr>
</table>

For improved perceived video quality, the rate control can be used in combination with the PQPA method introduced above. The MS-SSIM<sub>YUV</sub> BD-rate results for a combination of rate control and QPA over a fixed QP VVenC encoding with QPA are shown in _Table VI_. The results are similar to the results shown in _Table V_.

_Table VI: MS-SSIM<sub>YUV</sub> BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding with QPA for all presets. Encoders were running with 8 threads and version 1.4.0._

<table>
  <tr>
    <td></td>
    <td colspan="6" align="center" valign="center"><strong>HD4K</strong></td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2" align="center" valign="center"><strong>1-pass RC</strong></td>
    <td colspan="2" align="center" valign="center"><strong>2-pass RC</strong></td>
  </tr>
  <tr>
    <td><strong>Preset</strong></td>
    <td>MS-SSIM<sub>YUV</sub><br />BD-rate vs.<br />Fixed QP<br />with QPA</td>
    <td>Encoding<br />Time vs.<br />Fixed QP<br />with QPA</td>
    <td>MS-SSIM<sub>YUV</sub><br />BD-rate vs.<br />Fixed QP<br />with QPA</td>
    <td>Encoding<br />Time vs.<br />Fixed QP<br />with QPA</td>
  </tr>
  <tr>
    <td><strong>faster</strong></td>
    <td align="right">2.07% </td>
    <td align="right">124%</td>
    <td align="right">-0.22%</td>
    <td align="right">139%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">2.67%</td>
    <td align="right">113%</td>
    <td align="right">0.35%</td>
    <td align="right">127%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">2.52%</td>
    <td align="right">103%</td>
    <td align="right">0.63%</td>
    <td align="right">111%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">2.65%</td>
    <td align="right">100%</td>
    <td align="right">1.11%</td>
    <td align="right">105%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">2.31%</td>
    <td align="right">97%</td>
    <td align="right">0.69%</td>
    <td align="right">100%</td>
  </tr>
</table>


To test the rate control in conditions that correspond to the real-world use cases, experiments were conducted with the intra period size of approximately 4 seconds. The results for the rate control without and with PQPA are shown in _Table VII_ and _Table VIII_. The results are similar to the results for the intra period length of 1 second in _Table V_ and _Table VI_. This confirms the robustness of the rate control methods in VVenC.

_Table VII: PSNR<sub>YUV</sub> BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding for all presets with intra period size 4 seconds. Encoders were running with 8 threads and version 1.4.0._

<table>
  <tr>
    <td></td>
    <td colspan="6" align="center" valign="center"><strong>HD4K</strong></td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2" align="center" valign="center"><strong>1-pass RC</strong></td>
    <td colspan="2" align="center" valign="center"><strong>2-pass RC</strong></td>
  </tr>
  <tr>
    <td><strong>Preset</strong></td>
    <td>PSNR<sub>YUV</sub><br />BD-rate vs.<br />Fixed QP</td>
    <td>Encoding<br />Time vs.<br />Fixed QP</td>
    <td>PSNR<sub>YUV</sub><br />BD-rate vs.<br />Fixed QP</td>
    <td>Encoding<br />Time vs.<br />Fixed QP</td>
  </tr>
  <tr>
    <td><strong>faster</strong></td>
    <td align="right">0.81% </td>
    <td align="right">126%</td>
    <td align="right">-0.88%</td>
    <td align="right">144%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">1.29%</td>
    <td align="right">126%</td>
    <td align="right">-0.07%</td>
    <td align="right">129%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">1.80%</td>
    <td align="right">104%</td>
    <td align="right">0.49%</td>
    <td align="right">111%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">1.33%</td>
    <td align="right">100%</td>
    <td align="right">0.73%</td>
    <td align="right">106%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">1.07%</td>
    <td align="right">97%</td>
    <td align="right">0.83%</td>
    <td align="right">103%</td>
  </tr>
</table>

For improved perceived video quality, the rate control can be used in combination with the PQPA method introduced above. The MS-SSIM<sub>YUV</sub> BD-rate results for a combination of rate control and QPA over a fixed QP VVenC encoding with QPA for 4 seconds intra period are shown in _Table VIII_. The results are similar to the results shown in _Table VII_.

_Table VIII: MS-SSIM<sub>YUV</sub> BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding with QPA for all presets with intra period size 4 seconds. Encoders were running with 8 threads and version 1.4.0._

<table>
  <tr>
    <td></td>
    <td colspan="6" align="center" valign="center"><strong>HD4K</strong></td>
  </tr>
  <tr>
    <td></td>
    <td colspan="2" align="center" valign="center"><strong>1-pass RC</strong></td>
    <td colspan="2" align="center" valign="center"><strong>2-pass RC</strong></td>
  </tr>
  <tr>
    <td><strong>Preset</strong></td>
    <td>MS-SSIM<sub>YUV</sub><br />BD-rate vs.<br />Fixed QP<br />with QPA</td>
    <td>Encoding<br />Time vs.<br />Fixed QP<br />with QPA</td>
    <td>MS-SSIM<sub>YUV</sub><br />BD-rate vs.<br />Fixed QP<br />with QPA</td>
    <td>Encoding<br />Time vs.<br />Fixed QP<br />with QPA</td>
  </tr>
  <tr>
    <td><strong>faster</strong></td>
    <td align="right">2.80% </td>
    <td align="right">127%</td>
    <td align="right">-1.14%</td>
    <td align="right">144%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">2.53%</td>
    <td align="right">127%</td>
    <td align="right">-0.03%</td>
    <td align="right">133%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">2.80%</td>
    <td align="right">127%</td>
    <td align="right">0.66%</td>
    <td align="right">112%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">3.29%</td>
    <td align="right">101%</td>
    <td align="right">0.75%</td>
    <td align="right">105%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">3.05%</td>
    <td align="right">101%</td>
    <td align="right">0.62%</td>
    <td align="right">100%</td>
  </tr>
</table>

# References
* <a name="ref10">[10]</a> F. Bossen, X. Li, V. Seregin, K. Sharman, and K. Sühring, “VTM and HM common test conditions and software reference configurations for SDR 4:2:0 10-bit video,” Doc. JVET-Y2010 of Joint Video Experts Team (JVET), Feb. 2022. [Online]. Available: https://www.jvet-experts.org/doc_end_user/current_document.php?id=11471
* <a name="ref11">[11]</a> G. Bjøntegaard, “Improvement of BD-PSNR Model,” Doc. VCEG-AI11 of ITU-T SG16/Q6, Berlin, Germany, July 2008. [Online]. Available: http://wftp3.itu.int/av-arch/video-site/0807_Ber/
* <a name="ref12">[12]</a> ITU-T and ISO/IEC JTC 1, Working practices using objective metrics for evaluation of video coding efficiency experiments, Technical Paper ITU-T HSTP-VID-WPOM and ISO/IEC DTR 23002-8, 2020.
* <a name="ref13">[13]</a> Z. Wang, E. Simoncelli, and A. C. Bovik, “Multi-Scale Structural Similarity for Image Quality Assessment,” in Proc. IEEE Asilomar Conf. Signals, Systems, and Comp., Pacific Grove, 2003.
* <a name="ref14">[14]</a> x265 software repository, version 3.4. Available online: https://github.com/videolan/x265/tree/Release_3.4
* <a name="ref15">[15]</a> C. R. Helmrich, S. Bosse, H. Schwarz, D. Marpe, and T. Wiegand, “A Study of the Extended Perceptually Weighted Peak Signal-to-Noise Ratio (XPSNR) for Video Com­pression with Different Resolutions and Bit Depths,” ITU Journal: ICT Dis­coveries – Special Issue: The Future of Video and Immersive Media, vol. 3, no. 1, May 2020. [Online]. Available: https://www.itu.int/en/journal/2020/001/Pages/08.aspx, https://github.com/fraunhoferhhi/xpsnr

