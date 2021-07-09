# Preset configuration

## Version 1.0.0

The basic preset configuration resembles a HEVC configuration with most of the VVC tools inherited from HEVC enables,
such as SAO, TMVP and deblocking filter. Some of the fast tools are enabled for each preset,
such as Intra-in-Inter speedup (PBIntraFast option). Additionally, screen content specific tools (TS, ChromaTS, BDPCM, and IBC) are enabled
in the smart-mode (=2), meaning they are only enabled for frames detected to be screen-content.

In the following table the VVC specific tool configurations for each preset are described.
Some tools can be enabled with setting the parameter to a non-zero value, with values higher than
"1" implying an faster search options for that specific tools search space. If a field is empty, a tool
cannot be enabled because it is dependent on another deactivated tool.

The options were derived in an extensive optimization process and adapted to reflect points from a Pareto-Optimal
set of operating points (with regard to runtime and PSNR-BD-Rate gains vs HEVC).

Options in *cursive* denote tools that do not increase the encoder search space.

|Option|faster|fast|medium|slow|slower|
|:-----|-----:|---:|-----:|---:|-----:|
|CTUSize|64|64|128|128|128|
|MinQTLumaISlice|4|4|8|8|8|
|MinQTChromaISliceInChromaSamples|2|2|4|4|4|
|MinQtNonISlice|4|4|8|8|8|
|MaxMTTHierarchyDepth|0|0|1|2|3|
|MaxMTTHierarchyDepthISliceL|0|1|2|3|3|
|MaxMTTHierarchyDepthISliceC|0|1|2|3|3|
|Affine|0|2|2|2|1|
|ALF|0|1|1|1|1|
|*BIO*|1|1|1|1|1|
|CCALF|0|1|1|1|1|
|DepQuant|0|0|1|1|1|
|*DMVR*|1|1|1|1|1|
|EncDbOpt|0|0|2|2|2|
|Geo|0|0|3|1|1|
|IMV|0|5|5|1|1|
|ISP|0|0|3|3|1|
|JointCbCr|0|0|1|1|1|
|LFNST|0|1|1|1|1|
|LMChroma|1|1|1|1|1|
|LMCSEnable|0|0|1|1|1|
|MCTF|0|2|2|2|2|
|MIP|0|0|1|1|1|
|MMVD|0|0|3|3|1|
|MRL|0|0|1|1|1|
|MTS|0|0|0|0|1|
|*MTSImplicit*|1|1|1|1|0|
|*PROF*||1|1|1|1|
|SBT|0|0|0|1|1|
|SbTMVP|0|0|1|1|1|
|SignHideFlag|1|1|0|0|0|
|SMVD|0|0|3|1|1|
|TransformSkip|2|2|2|2|2|
|UseNonLinearAlfLuma/Chroma||0|0|0|1|

In the following, explicit fast search strategies' configuration is described for each preset.

|Option|faster|fast|medium|slow|slower|
|:-----|-----:|---:|-----:|---:|-----:|
|QtbttExtraFast|2|2|2|2|1|
|ContentBasedFastQtbt|1|1|1|0|0|
|FastMrg|2|2|2|2|1|
|FastMip|||4|4|1|
|FastSubPel|1|1|1|1|0|
|FastIntraTools|0|0|1|0|0|
|IBCFastMethod|6|4|3|1|1|
