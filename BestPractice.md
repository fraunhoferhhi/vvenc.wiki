
# Best Practice


# Using the vvencapp application

In general the input can be defined as RAW YUV or by using y4m (https://wiki.multimedia.cx/index.php/YUV4MPEG2) input.

Basic example by using RAW YUV 420 p input:  
`vvencapp -i input.yuv -s 1920x1080 --fps 50/1 -o str.266`    
As y4m contains the particular description of the content no further parameter have to be set:  
`vvencapp -i input.y4m -o str.266`  

When using piped input the input file has to be defined as `-`.  The option `--y4m` must only be set when the piped input is in y4m syntax. e.g.:  
`vvencapp -i -  --y4m -o str.266`  

# Encoding Modes

VVenC can be used in different configurations:
* Constant Quality Mode (constant/fix QP)
* Constant Quality Factor (constant QP mode + subjecte optimization + maximum Bitrate)
* Rate control (RC) with Variable Bitrate (VBR)

## Constant Quality Mode (fix QP)

For constant Quality the quantization parameter (QP) has to be specified in the range of 0-63.  
where the default QP of 32 will give an average good quality. The higher the QP the less bitrate and the worse the quality of the compressed video. The lower the QP the more bitrate and better the video quality gets. Good results can be received in the range between QP 21 and 47.  

The following example takes the medium preset and uses the QP 30:  
`vvencapp --preset medium -i input.yuv -s 1920x1080 --fps 50/1 -q 30 -o str.266`

## Constant Quality Factor (CQF)

The Constant Quality Factor mode takes a given quantization parameter (QP) to predefine a quality and optimizes the subjective (perceived) video quality with a maximum bitrate.  
The maximum bitrate option can also be used in the constant bitrate mode.  

The following example takes the medium preset and uses the QP 27 with a maximum bitrate of 5Mbit/s:  
`vvencapp --preset medium -i input.yuv -s 1920x1080 -q 27 --qpa 1 -m 5M -o str.266`

## Variable Bitrate Mode (VBR) with rate control
When talking about rate control the Constant Bitrate Mode (CBR) comes in mind first.  
In comparisson to CBR the VBR mode tries to achieve the lowest possible file size at the highest possible quality by a given bitrate. This results in a compressed bitstream that scores in the defined bitrate in average but will distribute the bits depending on the given content.  
To prevent bitrate peaks the maximum bitrate option can be used which must be at least 1.5x the given target bitrate.  
VVenC can be uses in single-pass or two-pass rate control mode.

In the following some examples of different rate control modes are shown.

* Single-pass rate control with maximum bitrate:  
`vvencapp -i input.y4m -b 2M -m 5M -p 1 -o str.266`

* Tow-pass rate control with subjective optimization maximum bitrate:  
`vvencapp -i input.y4m -b 2M -m 5M -p 2 --qpa 1 -o str.266`

The encoder application will run the two passes internally one after another.  
Both passes can be executed individually by defining the current pass.  
The intermediate results are written into a json file which must be defined
by using the option `--rcstatsfile`.  

This example runs each pass individually by using for each run the same options but the pass number:  
`vvencapp -i input.y4m -b 2M -m 5M -p 1 --pass 1 --rcstatsfile stats.json -o str.266`  
`vvencapp -i input.y4m -b 2M -m 5M -p 2 --pass 2 --rcstatsfile stats.json -o str.266`  

When using the second pass with other options then used in the first pass unpredictable results and errors may occur.

## Special use cases with rate control

* chunk based encoding (e.g. for Dynamic Adaptive Streaming over HTTP (DASH))
`vvencapp -i input_3840x2160.y4m -b 4M -m 8M -rt cra_cre -rs 4 --additional MaxPicSize=3840x2160 -o str_3840x2160.266`  
`vvencapp -i input_1920x1080.y4m -b 2M -m 4M -rt cra_cre -rs 4 --additional MaxPicSize=3840x2160 -o str_1920x1080.266`  
`vvencapp -i input_1280x720.y4m  -b 1M -m 2M -rt cra_cre -rs 4 --additional MaxPicSize=3840x2160 -o str_1280x720.266`  
The refresh type defines the RASL encoding contraint and RPR.  
The chunk size is given as Intra period in seconds (4 seconds in this example).  
The MaxPicSize constraint defines the maximal possible resolution which is signalized in the SPS.



# Preset Options

VVenc has 5 presets that can be set by the option '--preset' and optimizes the trade-off between encoding speed and compression efficiency.  
The default preset is medium and give a balanced configuration with good compression and speedup.


| **preset**         | **faster** | **fast** | **medium** | **slow** | **slower** |
| ---                | ---        | ---      | ---        | ---      | ---        |
| **Motion Estimation**|           |          |            |          |            |
| SearchRange        |   128      | 128      |  384       | 384      |  384       |
| BiPredSearchRange  |     1      |   1      |    4       |   4      |  4         |
| minSearchWindow    |    96      |  96      |   96       |  96      |  96        |
| maxMergeCand       |     4      |   6      |    6       |   6      |    6       |
| FastInterSeachMode |   MODE3    | MODE3    |  MODE3     | MODE3    |  MODE3     |
| MotionEstSearchMethod| fastDiamond | fastDiamond | fastDiamond  |  fastDiamond | DIAMOND |
| **Partitioning**   |           |           |            |          |            |
| CTUSize            |    64     |  64       |   128      |  128     |   128      |
| DualITree          |    1      |  1        |   1        |  1       |    1       |
| MinQT0             |    4      |  4        |   8        |  8       |    8       |
| MinQT1             |    4      |  4        |   8        |  8       |    8       |
| MinQT2             |    2      |  2        |   4        |  4       |    4       |
| MaxMTTDepth        |    0      |  0        |   1        |  2       |    333332*  |
| MaxMTTDepthI       |    0      |  1        |   2        |  3       |    3       |
| **Speedups**       |           |           |            |          |            |
| qtbtt speedup      |    7      |   3       |   3        |  2       |    1       |
| fastTTSplit        |    0      |   0       |   5        |  5       |    1       |
| contentBasedFastQtbt |  1      |   1       |   1        |  1       |    0       |
| fastHad            |    1      |   0       |   0        |  0       |    0       |
| PbIntraFast        |    2      |   1       |   1        |  1       |    1       |
| FastMerge          |    3      |   3       |   2        |  3       |    1       |
| FastLocalDualTreeMode | 1      |   1       |   1        |  1       |    1       |
| FastSubPel         |    2      |   1       |   1        |  1       |    0       |
| FastIntraTools     |    0      |   0       |   1        |  0       |    0       |
| FIMMode            |    4      |   2       |   0        |  0       |    0       |
| EarlyCU            |    2      |   2       |   0        |  0       |    0       |
| IntegerET          |    1      |   0       |   0        |  0       |    0       |
| IntraEstDecBit     |    3      |   2       |   2        |  1       |    1       |
| numIntraModesFullRD |   1      |   1       |   -1       |  -1      |    -1      |
| reduceIntraChromaModesFullRD |  1 | 1      |  1         |  0       |    0       |
| MeReduceTap        |    2      |   2       |  2         |  2       |    2       |
| RefPics            |    1      |   222111*  |  222221*    |  2       |    2       |
| RefPicsSCC         |    0      |   0       |  0         |  0       |    0       |
| **Tools**          |           |           |            |           |           |
| Affine             |    0      |  5        |  4         |   3       |   1       |
| ALF                |    0      |  1        |  1         |   1       |    1      |
| ALF Speed          |    0      |  1        |  1         |   0       |    0      |
| ALF UnitSize       |    128    |  128      |  -1        |   -1      |    -1     |
| BIM                |    1      |  1        |  1         |   1       |    2      |
| BCW                |    0      |  1        |  0         |   2       |    2      |
| BDOF               |    0      |  1        |  1         |   1       |    1      |
| CCALF              |    0      |  1        |  1         |   1       |    1      |
| CIIP               |    0      |  1        |  0         |   1       |    1      |
| DepQuant           |    0      |  1        |  1         |   1       |    1      |
| DMVR               |    0      |  1        |  1         |   1       |    1      |
| EDO                |    0      |  1        |  2         |   2       |    2      |
| GEO                |    0      |  1        |  3         |   1       |    2      |
| AMVR speed         |    0      |  5        |  5         |   1       |    1      |
| ISP                |    0      |  0        |  3         |   3       |    1      |
| JointCbCr          |    0      |  1        |  1         |   1       |    1      |
| LFNST              |    0      |  1        |  1         |   1       |    1      |
| LMChroma           |    1      |  2        |  1         |   1       |    1      |
| Reshaper           |    0      |  0        |  1         |   2       |    2      |
| MCTF               |    2      |  2        |  2         |   2       |    2      |
| MCTF Speed         |    4      |  3        |  2         |   2       |    2      |
| MMVD               |    0      |  3        |  3         |   3       |    1      |
| MMVD allow DisFrac |    0      |  1        |  1         |   1       |    1      |
| MRL                |    0      |  1        |  1         |   1       |    1      |
| MTSImplicit        |    1      |  1        |  1         |   1       |           |
| MIP                |    0      |  0        |  1         |   1       |    1      |
| fastMIP            |    0      |  0        |  3         |   0       |    0      |
| MMVD               |    0      |  0        |  3         |   3       |    1      |
| MRL                |    0      |  0        |  1         |   1       |    1      |
| MTS                |    0      |  0        |  1         |   1       |    1      |
| PROF               |    0      |  1        |  1         |   1       |    1      |
| RDOQ               |    2      |  1        |  1         |   1       |    1      |
| selectiveRDOQ      |    2      |  0        |  0         |   0       |    0      |
| SBT                |    0      |  0        |  0         |   1       |    1      |
| SbTMVP             |    0      |  1        |  1         |   1       |    1      |
| SVMD               |    0      |  0        |  3         |   3       |    1      |
| nonLinearAlfChroma |    0      |  0        |  0         |   0       |    1      |
| nonLinearAlfLuma   |    0      |  0        |  0         |   0       |    1      |

\* if > 10 each digit corresponds to a specific temporal layer

# Abbreviation and Explanations


| **Abbreviation**             | **Meaning**           | **Description**  |
| ---                    | ---                   | ---              |
| ALF             |  Adaptive Loop Filter |  in-loop filter where coefficients are signaled in the bitstream based on image content and distortion of reconstructed picture
| CTU             |  Coding Tree Unit | Basic processing unit
| IDR             |  Instantaneous decoder refresh | random access picture where all reference picture are resetted.
| ISP             |  Intra Subpartition | based on Line-Based Intra Prediction (LIP) where intra-predicted blocks are devided into 2 or 4 subpartitions of at least 16 samples
| MCTF            |  Motion Compensated Temporal Filtering | Pre-Processing apporach for improving compression efficiency depending on a QP
| MIP             |  Matrix-based Intra Prediction |
| NAL             |  Network Abstraction Layer | A syntax structure containing an indication of the type of data to follow
and bytes containing that data in the form of an RBSP interspersed as necessary with emulation prevention bytes.
| QP              |  Quantization Parameter | The Quantization (https://en.wikipedia.org/wiki/Quantization_(image_processing)) is controlled by the quantization parameter in the range from 0 to 63 and is used as an index to derive a scaling matrix.
| PPS             |  Picture Parameter Set | NAL type which defines information for one or more pictures within a coded video sequence
| RBSP            |  Raw byte sequence payload | A syntax structure containing an integer number of bytes that is
encapsulated in a NAL unit.
| RC              |  Rate Control | Rate distortion optimization (RDO) to find the optimal balancing of rate and distortion which adjust by a given bit rate according to the video content.
| RPR             |  Reference Picture Resampling | Adaptive resolution change without introducing an instantaneous decoder refresh (IDR) or intra random access picture (IRAP)
| SPS             |  Sequence Parameter Set | NAL type which defines information for a series of concecutive coded video pictures

| VVC             | Versatile Video Coding<sup>[1](#ref1)</sup> <sup>[2](#ref2)</sup>  |  


# References
* <a name="ref1">[1]</a> B. Bross, Y.-K. Wang, Y. Ye, S. Liu, J. Chen, G. J. Sullivan, and J.-R. Ohm, “Overview of the Versatile Video Coding (VVC) Standard and its Applications,” IEEE Transactions on Circuits and Systems for Video Technology, doi: 10.1109/TCSVT.2021.3101953, 2021.  
* <a name="ref2">[2]</a> ITU-T and ISO/IEC JTC 1, Versatile Video Coding, Rec. ITU-T H.266 and ISO/IEC 23090-3
(VVC), Aug. 2020.  
