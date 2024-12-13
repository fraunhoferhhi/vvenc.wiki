The encoder performance tests focus on the most relevant HD (1920x1080) and UHD
(3840x2160) resolution use cases, in the following denoted as HD4K use case, with random
access encoding as defined in the JVET common test conditions (CTC) <sup>[10](#ref10)</sup>. Unless stated
otherwise, all presented results are shown for the CTC test sequences, i.e. classes A1 and A2 for
UHD and class B for HD sequences. Constant QP encoding is used with quantization paramter (QP) values of 22, 27, 32
and 37 according to VTM CTC. Reported rate distortion results are calculated as Bjøntegaard
delta rate (BD-rate) <sup>[11](#ref11)</sup><sup>,[12](#ref12)</sup> to evaluate the compression performance based on the following
weighted average of peak signal-to-noise ratio (PSNR) and multiscale structural similarity measure
(MS-SSIM) <sup>[13](#ref13)</sup> values per color component:

 _PSNR<sub>YUV</sub>_ = (6 * _PSNR<sub>Y</sub>_ + _PSNR<sub>Cb</sub>_ + _PSNR<sub>Cr</sub>_) / 8

 _MS-SSIM<sub>YUV</sub>_ = (6 * _MS-SSIM<sub>Y</sub>_ + _MS-SSIM<sub>Cb</sub>_ + _MS-SSIM<sub>Cr</sub>_) / 8

For VVenC and x265, multi-threading with 8 threads has been enabled to generate all results. For
HM and VTM, multi-threading is not supported. All tests have been performed on Dell Servers with AMD EPYC 7502P 32-Core Processor @2.5GHz. Since v1.7.0 the AMD EPYC architecture is used. All anchors and older versions are remeasured on that platform. Before the performance was measured on Supermicro servers with Intel Xeon processors E5-2697A v4 @2.6GHz.

# PSNR Optimized Use Case

The PSNR<sub>YUV</sub> BD-rate gain of VVenC over the HEVC test model reference software HM-17.0 is shown in _Figure 1_. PSNR<sub>YUV</sub> BD-rate represents the approximate average bit-rate savings between two encoders for the same objective quality (as quantified by _PSNR<sub>YUV</sub>_ above). Here lower values mean larger bit-rate savings with respect to the HM-17.0 anchor. Please note the logarithmic scale of the relative encoder runtime in comparison to HM-17.0.

With the slower preset and multi-threading enabled the BD-rate gain of VVenC over HM is similar to VTM-19.2 CTC, but a speedup of more than 20x for HD4K sequences is achieved over VTM.  

With the faster preset and multi-threading the BD-rate gain over HM is still approx. 13.7%, with a speedup of more than 2300x for HD4K over VTM-19.2. Comparing the runtime with HM gives a speedup of around 370x.  

As a good tradeoff between encoder runtime and BD-rate performance, we recommend the medium preset with multi-threading enabled. Here, the BD-rate gain over HM is approx. 35.8%, which is close to the slower preset and VTM CTC, but in comparison to VTM-19.2 the encoder runs 280x faster for HD4K sequences. Compared to HM-17.0 this is an encoder runtime speedup of 45x. A summary of all results is shown in _Table III_.

_Table III: PSNR<sub>YUV</sub> BD-rate and multi-threaded (8 threads) encoder speedup for HD, UHD and both test sequences, for VVenC v1.13.0._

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
    <td align="right">-10.9%</td>
    <td align="right">350x</td>
    <td align="right">2300x</td>
    <td align="right">-15.0%</td>
    <td align="right">400x</td>
    <td align="right">2400x</td>
    <td align="right">-13.2%</td>
    <td align="right">380x</td>
    <td align="right">2400x</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">-25.6%</td>
    <td align="right">150x</td>
    <td align="right">990x</td>
    <td align="right">-27.1%</td>
    <td align="right">170x</td>
    <td align="right">1000x</td>
    <td align="right">-26.4%</td>
    <td align="right">160x</td>
    <td align="right">1000x</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">-34.7%</td>
    <td align="right">41x</td>
    <td align="right">270x</td>
    <td align="right">-36.3%</td>
    <td align="right">56x</td>
    <td align="right">340x</td>
    <td align="right">-35.6%</td>
    <td align="right">49x</td>
    <td align="right">310x</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">-38.9%</td>
    <td align="right">12.0x</td>
    <td align="right">80x</td>
    <td align="right">-40.2%</td>
    <td align="right">17.0x</td>
    <td align="right">100x</td>
    <td align="right">-39.6%</td>
    <td align="right">14x</td>
    <td align="right">92x</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">-41.8%</td>
    <td align="right">2.7x</td>
    <td align="right">17x</td>
    <td align="right">-43.1%</td>
    <td align="right">3.8x</td>
    <td align="right">23x</td>
    <td align="right">-42.5%</td>
    <td align="right">3.2x</td>
    <td align="right">20x</td>
  </tr>
</table>

![VVenC MT preset history](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.1-1.13.png)

_Figure 1: PSNR<sub>YUV</sub> BD-rate gain and relative encoder runtime for VVenC in comparison to HM-17.0 and VTM (JVET HD and UHD test sequences, MCTF enabled for HM-17.0 and VTM-19.2). Results are given for the 5 preset options: faster, fast, medium, slow and slower. VVenC is running multi-threaded using 6 threads for version <= 0.2 and 8 threads for version >=1.0. Lower PSNR YUV BD-rate values mean a better compression for the same objective quality in terms of PSNR<sub>YUV</sub>_

Additionally, _Figure 2_ includes multi-threaded results for the HEVC open-source encoder x265 v3.5 at comparable speed presets <sup>[14](#ref14)</sup>. For the comparison with VVenC, also x265 was configured to run with 8 threads. Besides sequence-specific parameters, the following parameter settings have been used for x265:

`--preset {0,1,2,3,…,9} --tune psnr --crf {17,22,27,32} --keyint 1s --min-keyint 1s --profile main10 --output-depth 10`

![VVenC MT preset](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.13.0.png)

_Figure 2: PSNR<sub>YUV</sub> BD-rate gain and relative encoder runtime in comparison to HM-17.0 for VVenC and x265 running with 8 threads. Lower PSNR YUV BD-rate values mean a better compression for the same objective quality in terms of PSNR<sub>YUV</sub>._


# Perceptually Optimized Quantization Parameter Adaptation

To improve the perceived (subjective) coding quality, VVenC supports a low-complexity quantization parameter adaptation (QPA) algorithm based on the simplified model of the human visual system adopted in the XPSNR psychovisual video quality measure <sup>[15](#ref15)</sup>. To evaluate the quality of the perceptually optimized quantization parameter adaptation (PQPA) especially in comparison to the approaches used in VTM and x265, MS-SSIM<sub>YUV</sub> as a measure of subjective video quality (see _MS-SSIM<sub>YUV</sub>_ above) is used.

In _Figure 3_ the MS-SSIM<sub>YUV</sub> BD-rate gain of VVenC over the HEVC test model reference software HM-16.24 is shown (lower is better). For VTM simulation, JVET's common test conditions CTC with additional PQPA are used (**--PerceptQPA=1**). With PQPA enabled, the speedups achieved over HM and VTM are similar to the Non-PQPA results presented in the previous section. This demonstrates the low-complexity nature of the PQPA algorithm. Also, the MS-SSIM<sub>YUV</sub> based BD-rates show that additional bit-rate reduction can be achieved. Especially for the slower preset, an MS-SSIM BD-rate gain of more than 4% over VTM CTC without PQPA is realized. We recommend using the medium preset with multi-threading and PQPA enabled as a good tradeoff between encoder runtime and resulting perceived video quality. A summary of the MS-SSIM<sub>YUV</sub> results for PQPA is shown in _Table IV_.

![VVenC MT QPA preset history](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-0.1-1.13_qpa.png)

_Figure 3: MS-SSIM YUV BD-rate gain and encoder runtime in comparison to HM-16.24 for VTM and VVenC with perceptually optimized quantization parameter adaptation enabled for HD4K sequences (MCTF enabled for HM-16.24 and VTM-19.2). VVenC results are given for the 5 preset options: faster, fast, medium, slow and slower. VVenC is running multi-threaded using 6 threads for version <= 0.2 and 8 threads for version >=1.0. Lower MS-SSIM YUV BD-rate values mean a better compression for the same quality in terms of MS-SSIM<sub>YUV</sub>._

Additionally, _Figure 4_ includes multi-threaded results for the HEVC open-source encoder x265 v3.5 tuned for SSIM at comparable speed presets <sup>[14](#ref14)</sup>. For the comparison with VVenC, also x265 was configured to run with 8 threads. Besides sequence-specific parameters, the following parameter settings have been used for x265:

`--preset {0,1,2,3,…,9} --tune ssim --crf {17,22,27,32} --keyint 1s --min-keyint 1s --profile main10 --output-depth 10`

![VVenC MT QPA](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.13.0_qpa.png)

_Figure 4: MS-SSIM<sub>YUV</sub> BD-rate gain and encoder runtime in comparison to HM-16.24 for VVenC with QPA enabled and x265 with --tune=ssim. Both VVenC and x265 are running with 8 threads. Lower YUV MS-SSIM YUV BD-rate values mean a better compression for the same quality in terms of MS-SSIM<sub>YUV</sub>._

A summary of the MS-SSIM<sub>YUV</sub> results for PQPA is shown in _Table IV_.

_Table IV: MS-SSIM<sub>YUV</sub> BD-rate gain and multi-threaded encoder speedup for HD and UHD test sequences
for VVenC v1.12.0 with perceptually optimized QPA enabled._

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
    <td align="right">-21.0%</td>
    <td align="right">340x</td>
    <td align="right">2300x</td>
    <td align="right">-20.6%</td>
    <td align="right">380x</td>
    <td align="right">2600x</td>
    <td align="right">-20.8%</td>
    <td align="right">360x</td>
    <td align="right">2500x</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">-32.4%</td>
    <td align="right">150x</td>
    <td align="right">1000x</td>
    <td align="right">-31.7%</td>
    <td align="right">170x</td>
    <td align="right">1100x</td>
    <td align="right">-32.0%</td>
    <td align="right">160x</td>
    <td align="right">1100x</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">-38.9%</td>
    <td align="right">41x</td>
    <td align="right">280x</td>
    <td align="right">-40.0%</td>
    <td align="right">56x</td>
    <td align="right">390x</td>
    <td align="right">-39.5%</td>
    <td align="right">48x</td>
    <td align="right">330x</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">-42.5%</td>
    <td align="right">12x</td>
    <td align="right">83x</td>
    <td align="right">-43.8%</td>
    <td align="right">17x</td>
    <td align="right">120x</td>
    <td align="right">-43.2%</td>
    <td align="right">14x</td>
    <td align="right">100x</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">-44.8%</td>
    <td align="right">2.6x</td>
    <td align="right">18x</td>
    <td align="right">-46.5%</td>
    <td align="right">3.8x</td>
    <td align="right">26x</td>
    <td align="right">-45.7%</td>
    <td align="right">3.2x</td>
    <td align="right">22x</td>
  </tr>
</table>

<!--
# Multi-Threading

In _Figure 5_ the multi-threading performance scaling is shown for the _faster_, _fast _and _medium _presets for up to 16 threads for HD and UHD test sequences respectively (for version 1.6.0). It is apparent, that the threading performance is better with the _fast_ and _faster _presets when utilizing more than 8 cores for HD or 12 for UHD.

![VVenC MT HD](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.6.0_mt_HD.png)
![VVenC MT UHD](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.6.0_mt_UHD.png)

_Figure 5: Multi-threading speedup dependent on the number of used threads for version 1.6.0. The tests were performed on high-performance computer with an AMD EPYC 7502P 32-core processor._

While the current multi-threading approach has only minimal influence on the compression performance of around 0.5% bit-rate increase for the same visual quality, there are additional options allowing to significantly increase the multi-threading performance.

When operating the encoder in an area where the speedup curve saturates, the multi-threading performance can be improved by setting some additional parameters. For all presets Wavefront Parallel Processing (WPP) can be enabled by **--WaveFrontSynchro=1**, which reduces the encoding lag of Coding Tree Unit (CTU) lines within a picture. Additionally, for medium, slow and slower presets, **--CTUSize=64** can be set, allowing it to achieve a scaling similar to the faster and fast presets. Both options are only available in the expert app and come with a gain trade-off. The latter option is enabled by default for the fast and faster presets. Since version 1.3.0, tile parallelism can be enabled by adding **--Tiles=CxR** to the full featured encoder command line or **--tiles CxR** to the simple encoder command line. C and R specify the number of tile columns and rows, respectively. Tile parallelism can be beneficial when the threading speedup saturates, especially for small CTU sizes and large resolutions, but it also comes at an efficiency trade-off.

Enabling both WPP and tiles increases the multi-threading scaling as show in _Figure 6_ at a cost of 3-5% bitrate increase for the same visual quality, depending on the resolution and preset.

![VVenC MT HD](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.6.0_mt_HD_wpp_tiles.png)
![VVenC MT UHD](https://github.com/fraunhoferhhi/vvenc/wiki/data/vvenc-1.6.0_mt_UHD_wpp_tiles.png)

_Figure 6: Multi-threading speedup dependent on the number of used threads for version 1.6.0 when using WPP and a 2x2 tile configuration. The tests were performed on high-performance computer with an AMD EPYC 7502P 32-core processor._
-->

# Rate Control

To support encoding with a predefined target rate instead of a fixed QP in which the final bitrate is generally unknown beforehand, VVenC includes one- and two-pass rate control <sup>[16](#ref16),[17](#ref17)</sup>. The one-pass (GOP-wise) rate control uses a short look-ahead window to collect information on-the-fly by fast encoding all frames in the group of pictures (GOP) covered by the window. It is intended for applications that cannot perform a full first pass through the entire sequence. The two-pass (sequence-wise) rate control includes a first, fast encoding pass in which the statistics for the entire sequence are collected in advance. This information is then used in the second pass to improve the rate control performance at the cost of increased encoding time. In addition, rate capping by means of a maximum rate parameter is supported in one- and two-pass mode <sup>[18](#ref18)</sup>.

PSNR<sub>YUV</sub> BD-rate results of both rate control variants for HD4K content over a fixed QP VVenC encoding are shown in Table V. It should be noted that 10-second versions of the CTC sequences from classes A1 and A2 are used for the rate control tests. The target rates for the rate control runs were set based on the resulting target rates from the fixed QP runs. All runs were executed using 8 threads and an Intra period of 1 second. The one-pass approach achieves BD-rate performance that is similar to that of the fixed QP encoding, while keeping the encoding runtime overhead low. The BD-rate performance of the two-pass version is sometimes even better than that of the fixed QP encoding. For both rate control variants, the computational overhead is decreasing as presets become slower due to the constant complexity of the look-ahead pass. The average bitrate deviation for the one-pass approach is around 2%, while in the two-pass case it is around 1.3%.

_Table V: PSNR<sub>YUV</sub> BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding for all presets. Encoders were running with 8 threads and version v1.12.0._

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
    <td align="right">1.84%</td>
    <td align="right">116%</td>
    <td align="right">0.40%</td>
    <td align="right">118%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">2.19%</td>
    <td align="right">107%</td>
    <td align="right">1.02%</td>
    <td align="right">113%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">2.27%</td>
    <td align="right">107%</td>
    <td align="right">1.14%</td>
    <td align="right">109%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">2.45%</td>
    <td align="right">106%</td>
    <td align="right">1.25%</td>
    <td align="right">102%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">2.57%</td>
    <td align="right">104%</td>
    <td align="right">1.38%</td>
    <td align="right">105%</td>
  </tr>
</table>

For improved perceived video quality, the rate control can be used in combination with the PQPA method introduced above. The MS-SSIM<sub>YUV</sub> BD-rate results for a combination of rate control and QPA over a fixed QP VVenC encoding with QPA are shown in _Table VI_. The results are similar to the results shown in _Table V_.

_Table VI: MS-SSIM<sub>YUV</sub> BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding with QPA for all presets. Encoders were running with 8 threads and version v1.12.0._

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
    <td align="right">4.67%</td>
    <td align="right">116%</td>
    <td align="right">2.10%</td>
    <td align="right">124%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">5.04%</td>
    <td align="right">109%</td>
    <td align="right">2.72%</td>
    <td align="right">117%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">2.44%</td>
    <td align="right">111%</td>
    <td align="right">0.99%</td>
    <td align="right">114%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">2.48%</td>
    <td align="right">102%</td>
    <td align="right">1.34%</td>
    <td align="right">104%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">2.40%</td>
    <td align="right">96%</td>
    <td align="right">0.96%</td>
    <td align="right">101%</td>
  </tr>
</table>


To test the rate control in conditions that correspond to the real-world use cases, experiments were conducted with the intra period size of approximately 4 seconds. The results for the rate control without and with PQPA are shown in _Table VII_ and _Table VIII_. The results are similar to the results for the intra period length of 1 second in _Table V_ and _Table VI_. This confirms the robustness of the rate control methods in VVenC.

_Table VII: PSNR<sub>YUV</sub> BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding for all presets with intra period size 4 seconds. Encoders were running with 8 threads and version v1.12.0._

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
    <td align="right">0.60%</td>
    <td align="right">120%</td>
    <td align="right">0.18%</td>
    <td align="right">121%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">1.02%</td>
    <td align="right">108%</td>
    <td align="right">0.59%</td>
    <td align="right">116%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">1.27%</td>
    <td align="right">107%</td>
    <td align="right">0.96%</td>
    <td align="right">108%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">1.40%</td>
    <td align="right">105%</td>
    <td align="right">0.97%</td>
    <td align="right">102%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">1.48%</td>
    <td align="right">106%</td>
    <td align="right">1.07%</td>
    <td align="right">104%</td>
  </tr>
</table>

The MS-SSIM<sub>YUV</sub> BD-rate results for a combination of rate control and QPA over a fixed QP VVenC encoding with QPA for 4 seconds intra period are shown in _Table VIII_. The results are similar to the results shown in _Table VI_.

_Table VIII: MS-SSIM<sub>YUV</sub> BD-rate and relative encoding runtime for 1- and 2-pass rate control on HD4K sequences in comparison to a VVenC fixed QP encoding with QPA for all presets with intra period size 4 seconds. Encoders were running with 8 threads and version v1.12.0._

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
    <td align="right">2.87%</td>
    <td align="right">110%</td>
    <td align="right">3.05%</td>
    <td align="right">120%</td>
  </tr>
  <tr>
    <td><strong>fast</strong></td>
    <td align="right">3.39%</td>
    <td align="right">100%</td>
    <td align="right">2.51%</td>
    <td align="right">113%</td>
  </tr>
  <tr>
    <td><strong>medium</strong></td>
    <td align="right">1.66%</td>
    <td align="right">106%</td>
    <td align="right">1.28%</td>
    <td align="right">110%</td>
  </tr>
  <tr>
    <td><strong>slow</strong></td>
    <td align="right">1.78%</td>
    <td align="right">105%</td>
    <td align="right">1.19%</td>
    <td align="right">103%</td>
  </tr>
  <tr>
    <td><strong>slower</strong></td>
    <td align="right">1.59%</td>
    <td align="right">107%</td>
    <td align="right">0.93%</td>
    <td align="right">105%</td>
  </tr>
</table>

# References
* <a name="ref10">[10]</a> F. Bossen, X. Li, V. Seregin, K. Sharman, and K. Sühring, “VTM and HM common test conditions and software reference configurations for SDR 4:2:0 10-bit video,” Doc. JVET-Y2010 of Joint Video Experts Team (JVET), Feb. 2022. [Online]. Available: https://www.jvet-experts.org/doc_end_user/current_document.php?id=11471
* <a name="ref11">[11]</a> G. Bjøntegaard, “Improvement of BD-PSNR Model,” Doc. VCEG-AI11 of ITU-T SG16/Q6, Berlin, Germany, July 2008. [Online]. Available: http://wftp3.itu.int/av-arch/video-site/0807_Ber/
* <a name="ref12">[12]</a> ITU-T and ISO/IEC JTC 1, Working practices using objective metrics for evaluation of video coding efficiency experiments, Technical Paper ITU-T HSTP-VID-WPOM and ISO/IEC DTR 23002-8, 2020.
* <a name="ref13">[13]</a> Z. Wang, E. Simoncelli, and A. C. Bovik, “Multi-Scale Structural Similarity for Image Quality Assessment,” in Proc. IEEE Asilomar Conf. Signals, Systems, and Comp., Pacific Grove, Nov. 2003.
* <a name="ref14">[14]</a> x265 software repository, version 3.4. Available online: https://github.com/videolan/x265/tree/Release_3.4
* <a name="ref15">[15]</a> C. R. Helmrich, S. Bosse, H. Schwarz, D. Marpe, and T. Wiegand, “A Study of the Extended Perceptually Weighted Peak Signal-to-Noise Ratio (XPSNR) for Video Com­pression with Different Resolutions and Bit Depths,” ITU Journal: ICT Dis­coveries – Special Issue: The Future of Video and Immersive Media, vol. 3, no. 1, May 2020. [Online]. Available: https://www.itu.int/en/journal/2020/001/Pages/08.aspx, https://github.com/fraunhoferhhi/xpsnr
* <a name="ref16">[16]</a> C. R. Helmrich, I. Zupancic, J. Brandenburg, V. George, A. Wieckowski, and B. Bross, “Visually Optimized Two-Pass Rate Control for Video Coding Using the Low-Complexity XPSNR Model”, in Proc. IEEE Int. Conf. Visual Communications and Image Processing (VCIP), Munich, Dec. 2021. DOI: [10.1109/VCIP53242.2021.9675364](https://doi.org/10.1109/VCIP53242.2021.9675364)
* <a name="ref17">[17]</a> C. R. Helmrich, C. Bartnik, J. Brandenburg, V. George, T. Hinz, C. Lehmann, I. Zupancic, A. Wieckowski, B. Bross, and D. Marpe, “A Scene Change and Noise Aware Rate Control Method for VVenC, an Open VVC Encoder Implementation”, in Proc. IEEE Picture Coding Symposium (PCS), San Jose, Dec. 2022. DOI: [10.1109/PCS56426.2022.10018041](https://doi.org/10.1109/PCS56426.2022.10018041)
* <a name="ref18">[18]</a>  C. R. Helmrich, C. Bartnik, J. Brandenburg, A. Wieckowski, B. Bross, and D. Marpe, “A Constrained Variable Bit Rate (CVBR) Algorithm for VVenC, an Open VVC Encoder Imple­mentation”, in Proc. IEEE International Conf. Visual Communications and Image Processing (VCIP), Jeju, Dec. 2023.
