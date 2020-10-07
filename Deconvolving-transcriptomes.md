## Download example data
97 representative NEN samples are utilized for this wiki from the GSE73338 GSE package.   
In the following, these will be analyzed by three different algorithms included in artdeco to demonstrate the utilization of artdeco.

```{r}
if (!requireNamespace("BiocManager", quietly=TRUE))
    install.packages("BiocManager")

BiocManager::install("GEOquery")

library("artdeco")
library("GEOquery")
# obtain path to testdata
gse73338 = getGEO('GSE73338')
transcriptome_data = exprs(gse73338$GSE73338_series_matrix.txt.gz)
gene_names = featureData(gse73338$GSE73338_series_matrix.txt.gz)[[3]]
rownames(transcriptome_data) = gene_names
```
**Important**   
Note the convention for `transcriptome_data` that the row names have to contain the gene names and the column names have to contain the sample names.  

## Deconvolution algorithms
The artdeco R package offers three different algorithms to perform deconvolution of transcriptomic data: 
1. Non-negative matrix factorization ([NMF](https://github.com/RaikOtto/artdeco/wiki/NMF-deconvolution))
2. Multi-subject Single Cell deconvolution ([MuSiC](https://github.com/RaikOtto/artdeco/wiki/MuSiC-deconvolution))
3. Deconvolution of Bulk Sequencing Experiments using Single Cell Data ([BSeq-sc](https://github.com/RaikOtto/artdeco/wiki/BSeqSC-deconvolution))

