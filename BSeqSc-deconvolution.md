For the deconvolution of transcriptome data using BSeq-sc, the parameter `deconvolution_algorihtm` of the function `Deconvolve_transcriptome()` is set to `"bseqsc"`.

For this sample analysis, the data set [GSE73338](https://github.com/RaikOtto/artdeco/wiki/Deconvolving-transcriptomes) is used.
Please note the convention for `transcriptome_data` that the row names have to contain the gene names and the column names have to contain the sample names.  

Prior to applying the `CIBERSORT` algorithm of the BSeq-sc package to the `transcriptome_data`, it is necessary to 
1. install the [`bseqsc`](https://github.com/shenorrLab/bseqsc) package
```R
# install devtools if necessary
install.packages("devtools")

# install the bseqsc package
devtools::install_github("shenorrlab/bseq-sc")

# load
library("bseqsc")
```
2. Follow the [instructions](https://shenorrlab.github.io/bseqsc/vignettes/pages/installation.html) for detailed installation and download of the source code of `CIBERSORT`. It is obligated to obtain a permit for the download of the source code.

#### Conduct the analysis
```R
bseqsc_config('/path/to/downloaded/source/CIBERSORT.R')

deconvolution_results = Deconvolve_transcriptome(
  transcriptome_data = transcriptome_data,
  deconvolution_algorithm = "bseqsc"
)
# show results
deconvolution_results[1:2,] 
#                                                model     alpha beta      gamma      delta      acinar
#GSM1891230 Alpha_Beta_Gamma_Delta_Acinar_Ductal_Baron 0.5176146    0 0.02789945 0.00000000 0.000000000
#GSM1891231 Alpha_Beta_Gamma_Delta_Acinar_Ductal_Baron 0.4755294    0 0.10611891 0.05184323 0.005968155
#              ductal hisc Strength_subtype Subtype Sig_score P_value Correlation      RMSE
#GSM1891230 0.4544859    0             51.8   alpha         0       0   0.2741096 0.9617919
#GSM1891231 0.3605403    0             47.6   alpha         0       0   0.2139028 0.9803969
```

#### References
* _A single-cell transcriptomic map of the human and mouse pancreas reveals inter- and intra-cell population structure_  
  M. Baron, A. Veres, S.L. Wolock, A. L. Faust, R. Gaujoux, A. Vetere, J. Hyoje Ryu, B. K. Wagner, S. Shen-Orr, A. M. Klein, D. A. Melton, I. Yanai  
  Cell Systems. 2016 Oct 26 [https://doi.org/10.1016/j.cels.2016.08.011](https://doi.org/10.1016/j.cels.2016.08.011)
