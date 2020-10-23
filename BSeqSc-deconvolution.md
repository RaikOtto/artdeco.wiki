For the deconvolution of transcriptome data using BSeq-sc, the parameter `deconvolution_algorihtm` of the function `Deconvolve_transcriptome()` is set to `"bseqsc"`.

For this sample analysis, the data set [GSE73338](https://github.com/RaikOtto/artdeco/wiki/Deconvolving-transcriptomes) is used.
Please note the convention for `transcriptome_data` that the row names have to contain the gene names and the column names have to contain the sample names.  

Prior to applying the `CIBERSORT` algorithm of the BSeq-sc package to the `transcriptome_data`, it is necessary to 
1. install the [`bseqsc`](https://github.com/shenorrLab/bseqsc) package
```{r}
# install devtools if necessary
install.packages("devtools")

# install the bseqsc package
devtools::install_github("shenorrlab/bseq-sc")

# load
library("bseqsc")
```
2. Follow the [instructions](https://shenorrlab.github.io/bseqsc/vignettes/pages/installation.html) for detailed installation and download of the source code of `CIBERSORT`. It is obligated to obtain a permit for the download of the source code.

#### Conduct the analysis
```{r}
bseqsc_config('/path/to/downloaded/source/CIBERSORT.R')

deconvolution_results = Deconvolve_transcriptome(
  transcriptome_data = transcriptome_data,
  deconvolution_algorithm = "bseqsc"
)
# show results
deconvolution_results[1:2,] 
```

#### References
* _A single-cell transcriptomic map of the human and mouse pancreas reveals inter- and intra-cell population structure_  
  M. Baron, A. Veres, S.L. Wolock, A. L. Faust, R. Gaujoux, A. Vetere, J. Hyoje Ryu, B. K. Wagner, S. Shen-Orr, A. M. Klein, D. A. Melton, I. Yanai  
  Cell Systems. 2016 Oct 26 [https://doi.org/10.1016/j.cels.2016.08.011](https://doi.org/10.1016/j.cels.2016.08.011)
