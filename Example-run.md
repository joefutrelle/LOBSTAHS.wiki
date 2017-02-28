## Example run adapted from [this script](https://github.com/vanmooylipidomics/LipidomicsToolbox/blob/master/prepOrbidata.R)

Assumes mzXML files of a given ion mode are in the current working directory.

```R
# load libraries

library(xcms)

# list directory

setwd("/path/to/my/mzxml/files")
mzXMLfiles <- list.files(".", full.names=TRUE)

# params

# set this to whatever your ion mode is
subset.polarity <- "negative"

# "non-optimized" settings listed here are based on recommended "HPLC/Orbitrap settings"
# from Table 1 of Patti et al., 2012, "Meta-analysis of untargeted metabolomic data
# from multiple profiling experiment," Nature Protocols 7: 508-516

centW.min_peakwidth = 10
centW.max_peakwidth = 45 # lowered from Patti et al. recommended HPLC setting of 60
centW.ppm = 2.5
centW.mzdiff = 0.005
centW.snthresh = 10
centW.prefilter = c(3,7500) # 3.5k recommended by Patti et al. appears to be too low
centW.noise = 500

# other globally applicable settings

centW.fitgauss = TRUE
centW.sleep = 1
centW.mzCenterFun = c("wMean")
centW.verbose.columns = TRUE
centW.integrate = 1
centW.profparam = list(step=0.001) # setting this very low, per Jan Stanstrup
centW.nSlaves = 4

# perform peak picking with xcms

xset_centWave = xcmsSet(mzXMLfiles,
                        method = "centWave",
                        profparam = centW.profparam,
                        ppm = centW.ppm,
                        peakwidth = c(centW.min_peakwidth,centW.max_peakwidth),
                        fitgauss = centW.fitgauss,
                        noise = centW.noise,
                        mzdiff = centW.mzdiff,
                        verbose.columns = centW.verbose.columns,
                        snthresh = centW.snthresh,
                        integrate = centW.integrate,
                        prefilter = centW.prefilter,
                        mzCenterFun = centW.mzCenterFun,
                        nSlaves = centW.nSlaves
)
```

