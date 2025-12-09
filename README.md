# icoshift

The icoshift tool for Matlab presented here is an open source and highly efficient program specifically designed for solving signal alignment problems in metabonomic NMR data analysis, but it can also properly deal with other spectra-like datasets (e.g. data from other spectroscopic methods or chromatographic data). The icoshift algorithm is based on COrrelation SHIFTing of spectral Intervals and employs an FFT engine that aligns all spectra simultaneously. The algorithm is demonstrated to be faster than similar methods found in the literature making full-resolution alignment of large datasets feasible and thus avoiding down-sampling steps such as binning. The algorithm can use missing values (NaN) as a filling alternative in order to avoid spectral artifacts at the segment boundaries. An exhaustive help is provided along with the algorithm as well as a demo working on a real NMR dataset.

V1.2 introduces ‘average2’ as a new automatic target for the alignment process. Often the mean spectrum/chromatogram is not nicely shaped for a good alignment but can slightly improve it in a way that a subsequent mean target, obtained from the roughly aligned matrix, can be a more efficient reference for aligning the raw data matrix. Furthermore the user is asked a value to be used as a multiplier for enhancing the calculated target for a better visual inspection of its shape. It is also made independent from the Statistical Toolbox V1.3 makes icoshift compatible with the new graphics handling introduced with Matlab 2014b (V. 8.4.0).

V1.2 introduces 'average2' as a new automatic target for the alignment process. Often the mean spectrum/chromatogram is not nicely shaped for a good alignment but can slightly improve it in a way that a subsequent mean target, obtained from the roughly aligned matrix, can be a more efficient reference for aligning the raw data matrix. Furthermore the user is asked a value to be used as a multiplier for enhancing the calculated target for a better visual inspection of its shape.
It is also made independent from the Statistical Toolbox

V1.3 makes icoshift compatible with the new graphics handling introduced with Matlab 2014b (V. 8.4.0).

> **Associated papers**
>
>Savorani, F.; Tomasi, G.; Engelsen, S.B. icoshift: A versatile tool for the rapid alignment of 1D NMR spectra. *Journal of Magnetic Resonance* 2010, *202* (2), 190-202, DOI: <https://doi.org/10.1016/j.jmr.2009.11.012>
>
>Savorani, F.; Tomasi, G.; Engelsen, S.B. icoshift: An effective tool for the alignment of chromatographic data. *Journal of Chromatography A* 2011, *1218* (43); 7832-7840. DOI: <https://doi.org/10.1016/j.chroma.2011.08.086>
>
>Savorani, F.; Tomasi, G.; Engelsen, S.B. Alignment of 1D NMR Data using the iCoshift Tool: A Tutorial. *Magnetic Resonance in Food Science: Food for Thought*; van Duynhoven J., Belton P.S., Webb, G.A., van As, H. Eds.; RSC Publishing, 2013; pp 14-24. DOI: <https://doi.org/10.1039/9781849737531-00014>
>
>Please cite our work if you use this tool.

## Release notes

V 0.1 - 17 May 2008: First working code based on co-shift (traditional cross-correlation engine)

V 0.2 - 11 November 2008: Automatic Splitting into regular intervals implemented

V 0.5 - 14 November 2008: FFT alignment engine implemented

V 0.6 - 24 November 2008: Automatic search for the best or the fastest allowed shift (n) for each interval

V 0.7 - 26 November 2008: Plot features improved

V 0.8 - 05 March 2009: Implementation of missing values (NaN) for interpolation

V 0.9 - 06 June 2009: Original published algorithm

V 1.0 - 15 December 2009: Implementation of users intervals defined in ppm + improved demo and help

V 1.1 - 15 November 2010: Option 'Max' works now also for alignment towards a reference signal

V 1.1.1 - 31 March 2011: Bugfix for the 'whole' case when mP<101

V 1.2 - 03 July 2012: Introducing the 'average2' xT (target) for a better automatic target definition.

V 1.3 - 09 October 2014: Compatibility with Matlab 2014b new graphics handling system. Independent from Statistical Toolbox

V 1.3.2 and 1.2.3 are just minor bug fixes of the previous two versions, one working with Matlab 2014 and above and the other with 2013 and below