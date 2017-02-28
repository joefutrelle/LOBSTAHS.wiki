## Install xcms, CAMERA, and LOBSTAHS under Linux (Debian Jessie)

### Install prereqs

```
apt-get install -y libnetcdf-dev libssl-dev software-properties-common libcurl4-openssl-dev
```

### Install R from CRAN Debian repository

```
apt-key adv --keyserver keys.gnupg.net --recv-key 6212B7B7931C4BB16280BA1306F90DE5381BA480
add-apt-repository 'deb http://cran.rstudio.com/bin/linux/debian jessie-cran3/'
apt-get update
apt-get install r-base
```

Note: the keyserver and repository for Ubuntu are different, see [this link](https://www.digitalocean.com/community/tutorials/how-to-install-r-on-ubuntu-16-04-2) for details
### Install Bioconductor prereqs

In R:

```
source("https://bioconductor.org/biocLite.R")
biocLite()
biocLite("CAMERA")
```

Note: the last step above will take a very long time, as large packages such as mzR are built from source.

### Install LOBSTAHS from GitHub

In R:

```
source("https://bioconductor.org/biocLite.R")
biocLite("devtools")
library(devtools)
install_github("vanooylipidomics/LOBSTAHS")
```