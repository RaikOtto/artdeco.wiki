For the deconvolution of transcriptome data using NMF, the parameter `deconvolution_algorihtm` of the function `Deconvolve_transcriptome()` is set to `"nmf"`.   

For this sample analysis, the data set [GSE73338](https://github.com/RaikOtto/artdeco/wiki/Deconvolving-transcriptomes) is used. Please note the convention for `transcriptome_data` that the row names have to contain the gene names and the column names have to contain the sample names.

#### Conduct the analysis
```R
deconvolution_results = Deconvolve_transcriptome(
    transcriptome_data = transcriptome_data,
    deconvolution_algorithm = "nmf"
)
# show results
deconvolution_results[1:2,]
#                                                model     alpha      beta     gamma
#GSM1891230 Alpha_Beta_Gamma_Delta_Acinar_Ductal_Baron 0.1542316 0.1689070 0.1563792
#GSM1891231 Alpha_Beta_Gamma_Delta_Acinar_Ductal_Baron 0.1683431 0.1678068 0.1488444
#               delta    acinar     ductal hisc Strength_subtype Subtype
#GSM1891230 0.1154661 0.3469766 0.05803957    0             34.7  acinar
#GSM1891231 0.1262634 0.3209754 0.06776705    0             32.1  acinar
#                           score
#GSM1891230 -1.49057807648983e+24
#GSM1891231 -1.54824165261811e+24
```
### Explanation test run results

Percent-wise similarities of the testdata samples to all scRNA derived training samples are shown, both as written interpretation   
e.g. "significant similarity (to this cell type)" or "no significant similarity (to this cell type)" as well as percent scalars.

### Explanation percent similarities 

The percent value quantifies to what extend a given transcriptome can be reconstructed utilizing a given reference cell type   
e.g. by the insulin producing 'beta' cell type as basis. The nu-SVM regression based similarity determination has the limitation   
that the returned unit-less scalar is challenging to interpret: It is not clearly decidable whether a scalar indicates a high or   
low similarity. Thus, artdeco interprets the returned scalar. Measurements may be calculated based on a trained model (absolute) or relative to all analyzed within a given run (relative).  
The default 'absolute' mode interprets the returned scalar for a given sample relative to the maximal similarity measured for each model subtype during training. I.e. the returned scalar is divided by the maximal similarity observed for training set samples. E.g. when a scRNA beta cell received the similarity 5.7 to the beta set, than all subsequent beta similarities are divided by 5.7 to show how similar they are relative to the self-identification of cell subtypes.    
The 'relative' mode divides by the maximal similarity measured for a given set of query data, i.e. the maximally measured similarity is taken as divisor.