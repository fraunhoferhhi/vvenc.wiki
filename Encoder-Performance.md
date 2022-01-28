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