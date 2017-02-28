## Example run adapted from [this script](https://github.com/vanmooylipidomics/LipidomicsToolbox/blob/master/prepOrbidata.R)

Assumes mzXML files of a given ion mode are in the current working directory.

```R
# list directory

setwd("/path/to/my/mzxml/files")
mzXMLfiles <- list.files(".", full.names=TRUE)

# set this to whatever your ion mode is
subset.polarity <- "negative"

# peak-picking parameters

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

library(xcms)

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

# loess parameters

loess.missing = 1
loess.extra = 1
loess.smoothing = "loess"
loess.span = c(0.2)
loess.family = "gaussian" # want to leave outliers in for the time being
loess.plottype = "mdevden" # none

# group density settings

density.bw = 5
density.max = 50
density.minfrac = 0.25
density.minsamp = 2
density.mzwid = 0.015
density.sleep = 0

# initial grouping

xset_gr = group(xset_centWave,
                method = "density",
                bw = density.bw,
                minfrac = density.minfrac,
                minsamp = density.minsamp,
                mzwid = density.mzwid,
                max = density.max,
                sleep = density.sleep
)

# retention time correction

xset_gr.ret = retcor(xset_gr,
                     missing = loess.missing,
                     extra = loess.extra,
                     smooth = "loess",
                     span = loess.span,
                     family = loess.family,
                     plottype = loess.plottype,
                     col = NULL,
                     ty = NULL
)

# post-retcor grouping

xset_gr.ret.rg = group(xset_gr.ret,
                      method = "density",
                      bw = density.bw,
                      minfrac = density.minfrac,
                      minsamp = density.minsamp,
                      mzwid = density.mzwid,
                      max = density.max,
                      sleep = density.sleep
)

# fill missing peaks

xset_gr.ret.rg.fill = fillPeaks.chrom(xset_gr.ret.rg)

# done with xcms. Next up: CAMERA

# workaround namespace issue https://support.bioconductor.org/p/69414/

imports = parent.env(getNamespace("CAMERA"))
unlockBinding("groups", imports)
imports[["groups"]] = xcms::groups
lockBinding("groups", imports)

# perform isotope peak identification using CAMERA

library(CAMERA)

xset_a = annotate(xset_gr.ret.rg.fill,

                  quick=FALSE,
                  sample=NA, # use all samples
                  nSlaves=4, # use 4 sockets

                  # group FWHM settings
                  # using defaults for now

                  sigma=6,
                  perfwhm=0.6,

                  # groupCorr settings
                  # using defaults for now

                  cor_eic_th=0.75,
                  graphMethod="hcs",
                  pval=0.05,
                  calcCiS=TRUE,
                  calcIso=TRUE,
                  calcCaS=FALSE, # weird results with this set to TRUE

                  # findIsotopes settings

                  maxcharge=4,
                  maxiso=4,
                  minfrac=0.5, # 0.25?

                  # adduct annotation settings

                  psg_list=NULL,
                  rules=NULL,
                  polarity=subset.polarity,
                  multiplier=3,
                  max_peaks=100,

                  # common to multiple tasks

                  intval="into",
                  ppm=2.5,
                  mzabs=0.0015

                  )

cleanParallel(xset_a) # kill sockets

# LOBSTAHS

screened <- doLOBscreen(xset_a, match.ppm = 2.5)
```

