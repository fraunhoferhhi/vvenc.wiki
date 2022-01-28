The encoder performance tests focus on the most relevant HD (1920x1080) and UHD
(3840x2160) resolution use cases, in the following denoted as HD4K use case, with random
access encoding as defined in the JVET common test conditions (CTC) [10]. Unless stated
otherwise, all presented results are shown for the CTC test sequences, i.e. classes A1 and A2 for
UHD and class B for HD sequences. Constant QP encoding is used with QP values of 22, 27, 32
and 37 according to VTM CTC. Reported rate distortion results are calculated as Bjøntegaard
delta rate (BD-rate) [11][12] to evaluate the compression performance based on the following
weighted average of peak signal-to-noise ratio (PSNR) and multiscale structural similarity measure
(MS-SSIM) [13] values per color component:

![f1]

![f2]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=PSNR_Y_U_V=\frac{1}{8}(6*PSNR_Y%2BPSNR_C_B%2BPSNR_C_R)

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=MSSSIM_Y_U_V=\frac{1}{8}(6*MSSSIM_Y%2BMSSSIM_C_B%2BMSSSIM_C_R)

For VVenC and x265, multi-threading with 8 threads has been enabled to generate results. For
HM and VTM, multi-threading is not supported. All tests have been performed on Supermicro
servers with Intel Xeon processors E5-2697A v4 @2.6GHz.

# PSNR Optimized Use Case
The PSRN(YUV) BD-rate gain of VVenC over the HEVC test model reference software HM-16.24 is shown in Figure 1. PSNR(YUV) BD-rate represents the approximate average bit-rate savings between two encoders for the same objective quality (PSNR(YUV)). Here lower values mean larger bit-rate savings with respect to the HM-16.24 anchor. Please note the logarithmic scale of the relative encoder runtime in comparison to HM-16.24.

With the slower preset and multi-threading enabled the BD-rate gain of VVenC over HM is similar to VTM-14.2 common test conditions (CTC), but a speedup of more than 17x for HD4K sequences is achieved over VTM.

With the faster preset and multi-threading the BD-rate gain over HM is still approx. 10.2%, with a speedup of more than 1300x for HD4K over VTM. Comparing the runtime with HM gives a speedup of around 180x.

As a good tradeoff between encoder runtime and BD-rate performance, we recommend the medium preset with multi-threading enabled. Here, the BD-rate gain over HM is approx. 33.2%, which is close to the slower preset and VTM CTC, but in comparison to VTM-14.2 the encoder runs 210x faster for HD4K sequences. Compared to HM-16.24 this is an encoder runtime
speedup of 29x. A summary of all results is shown in the table:

## HD
| **Preset** | **PSNR BD-rate vs. HM**    |  Speedup vs. HM | Speedup vs. VTM |
| :---       | ---:                       | ---:            | ---:            |
| faster     | -7.7%  | 170x | 1200x 
| fast       | -21.2% | 94x  |  700x
| medium     | -31.5% | 25x  |  180x
| slow       | -35.1% | 8.7x |   65x
| slower     | -38.6% | 1.9x |   14x

## UHD
| **Preset** | **PSNR BD-rate vs. HM**    |  Speedup vs. HM | Speedup vs. VTM |
| :---       | ---:                       | ---:            | ---:            |
| faster     | -12.4% | 200x | 1400x 
| fast       | -23.9% | 110x |  780x
| medium     | -34.5% | 33x  |  240x
| slow       | -37.9% | 12x  |   88x
| slower     | -41.4% | 2.6x |   19x

## HD4K
| **Preset** | **PSNR BD-rate vs. HM**    |  Speedup vs. HM | Speedup vs. VTM |
| :---       | ---:                       | ---:            | ---:            |
| faster     | -10.2% | 180x | 1300x 
| fast       | -22.7% | 100x |  740x
| medium     | -33.2% | 29x  |  210x
| slow       | -36.6% | 10x  |   76x
| slower     | -40.2% | 2.3x |   17x

# Perceptually optimized quantization parameter adaption

To improve the perceived (subjective) coding quality, VVenC supports a low-complexity
quantization parameter adaptation (QPA) algorithm based on a model of the human visual
system. To evaluate the quality of the perceptually optimized quantization parameter adaptation
(PQPA), MS-SSIM YUV is used.
In Figure 3 the MS-SSIM YUV BD-rate gain of VVenC over the HEVC test model reference software
HM-16.24 is shown (lower is better). For VTM simulation, common test conditions CTC with
additional PQPA is used (--PerceptQPA=1). With PQPA enabled, the speedups achieved over HM
and VTM are similar to the Non-PQPA results presented in the previous section. This demonstrates
the low-complexity nature of the PQPA algorithm. Comparing the MS-SSIM YUV based BD-rates,
additional bit-rate reduction can be achieved. Especially for the slower preset, an MS-SSIM BD-
rate gain of more than 2% over VTM CTC without PQPA is realized. We recommend using the
medium preset with multi-threading and PQPA enabled as a good tradeoff between encoder
runtime and resulting perceived video quality. A summary of the MS-SSIM YUV results for PQPA is
shown in the table:

## HD
| **Preset** | **PSNR BD-rate vs. HM**    |  Speedup vs. HM | Speedup vs. VTM |
| :---       | ---:                       | ---:            | ---:            |
| faster     | -16.1% | 150x | 1200x 
| fast       | -28.3% | 90x  |  700x
| medium     | -36.6% | 24x  |  190x
| slow       | -40.0% | 8.7x |   67x
| slower     | -42.6% | 1.9x |   15x

## UHD
| **Preset** | **PSNR BD-rate vs. HM**    |  Speedup vs. HM | Speedup vs. VTM |
| :---       | ---:                       | ---:            | ---:            |
| faster     | -14.8% | 190x | 1500x 
| fast       | -27.2% | 110x |  840x
| medium     | -37.6% | 32x  |  250x
| slow       | -40.9% | 12x  |   95x
| slower     | -44.2% | 2.6x |   20x

## HD4K
| **Preset** | **PSNR BD-rate vs. HM**    |  Speedup vs. HM | Speedup vs. VTM |
| :---       | ---:                       | ---:            | ---:            |
| faster     | -15.4% | 170x | 1300x 
| fast       | -27.7% | 98x  |  770x
| medium     | -37.1% | 28x  |  210x
| slow       | -40.5% | 10x  |   81x
| slower     | -43.4% | 2.2x |   18x
