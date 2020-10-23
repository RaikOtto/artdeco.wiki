For the deconvolution of transcriptome data using MuSiC, the parameter `deconvolution_algorihtm` of the function `Deconvolve_transcriptome()` is set to `"music"`.

For this sample analysis, the data set [GSE73338](https://github.com/RaikOtto/artdeco/wiki/Deconvolving-transcriptomes) is used.
Please note the convention for `transcriptome_data` that the row names have to contain the gene names and the column names have to contain the sample names.  

Prior to applying the MuSiC algorithm to the `transcriptome_data`, it is necessary to install both the [`MuSiC`](https://github.com/xuranw/MuSiC) package and the [`xbioc`](https://github.com/renozao/xbioc) package.

```R
# install devtools if necessary
install.packages("devtools")

# install the MuSiC package
devtools::install_github("xuranw/MuSiC")

# load
library("MuSiC")

# install the xbioc package
install.packages("remotes")
remotes::install_github("renozao/xbioc")

# load
library("xbioc")
```
Currently, it is advised, when deconvolving with the MuSiC algorithm, to not use more than two models (default are two models).

#### Conduct the analysis
```R
deconvolution_results = Deconvolve_transcriptome(
    transcriptome_data = transcriptome_data,
    deconvolution_algorithm = "music"
)
# show results
deconvolution_results[1:2,] 
#                                                                                                model alpha beta
#GSM1891230 Alpha_Beta_Gamma_Delta_Acinar_Ductal_Baron|Alpha_Beta_Gamma_Delta_Acinar_Ductal_Hisc_Baron   3.1    0
#GSM1891231 Alpha_Beta_Gamma_Delta_Acinar_Ductal_Baron|Alpha_Beta_Gamma_Delta_Acinar_Ductal_Hisc_Baron   1.8    0
#           gamma delta acinar ductal hisc Strength_subtype Subtype
#GSM1891230   2.2     0      0   94.7  0.3             94.7  ductal
#GSM1891231   2.4     0      0   95.7  0.3             95.8  ductal
```

#### References
* _Bulk tissue cell type deconvolution with multi-subject single-cell expression reference_   
  X. Wang, J. Park, K. Susztak, N.R. Zhang, M. Li  
  Nature Communications. 2019 Jan 22 https://doi.org/10.1038/s41467-018-08023-x
