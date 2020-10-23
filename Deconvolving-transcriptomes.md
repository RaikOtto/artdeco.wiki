## Data preparations
97 representative NEN samples are utilized for this wiki example from the [GSE73338](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE73338) GSE package.   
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

transcriptome_data_vign[1:5,1:5]
#         GSM1891230 GSM1891231 GSM1891232 GSM1891233 GSM1891234
#A2M        6.555212   8.030696   5.911490   6.361760   7.440313
#NAT1       5.961274   5.694965   3.677564   5.687272   5.905263
#NAT2       3.973642   2.779516   3.141906   3.078043   3.784603
#SERPINA3   3.857924   5.965485   4.566858   3.461708   3.491046
#AADAC      6.463794   4.596395   4.585160   4.994465   4.079553

```
**Important**   
Note the convention for `transcriptome_data` that the row names have to contain the gene names and the column names have to contain the sample names.  

## Deconvolution algorithms
The artdeco R package offers three different algorithms to perform deconvolution of transcriptomic data with the function `Deconvolve_transcriptome`: 
1. Non-negative matrix factorization ([NMF](https://github.com/RaikOtto/artdeco/wiki/NMF-deconvolution))
2. Multi-subject Single Cell deconvolution ([MuSiC](https://github.com/RaikOtto/artdeco/wiki/MuSiC-deconvolution))
3. Deconvolution of Bulk Sequencing Experiments using Single Cell Data ([BSeq-sc](https://github.com/RaikOtto/artdeco/wiki/BSeqSC-deconvolution))

#### References
* _A Cross-Species Analysis in Pancreatic Neuroendocrine Tumors Reveals Molecular Subtypes with Distinctive Clinical, Metastatic, Developmental, and Metabolic Characteristics_   
 Sadanandam A, Wullschleger S, Lyssiotis CA, Grötzinger C, Barbi S, Bersani S, Körner J, Wafy I, Mafficini A, Lawlor RT, Simbolo M, Asara JM, Bläker H, Cantley LC, Wiedenmann B, Scarpa A, Hanahan D.  
 Cancer Discov. 2015 Dec 5 https://doi.org/10.1158/2159-8290.cd-15-0068