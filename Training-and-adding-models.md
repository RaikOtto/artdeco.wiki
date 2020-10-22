Adding a new model requires 1) training data and 2) a labeling vector of the training data specifying the cell type of each training sample.
There is a training function for each included algorithm (NMF, MuSiC, BSeq-sc):
* `add_deconvolution_training_model_NMF`
* `add_deconvolution_training_model_music`
* `add_deconvolution_training_model_bseqsc`   

Each training function has different parameters. Please see the manuals of the functions for more details.    
Training a model with the MuSiC or BSeq-sc algorithm requires loading the corresponding libraries first and (in case of BSeq-sc) configuring the `CIBERSORT` algorithm.   
Please see the respective Wiki pages ([MuSiC](https://github.com/RaikOtto/artdeco/wiki/MuSiC-deconvolution) and [BSeq-sc](https://github.com/RaikOtto/artdeco/wiki/BSeqSC-deconvolution)) for more details.

```{r}
data(Lawlor) # Data from Lawlor et al.
Lawlor[1:5,1:5] # training data
data(meta_data)

subtype_vector = as.character(meta_data$Subtype) # extract the training sample subtype labels
subtype_vector[1:6] # show subtype definition

add_deconvolution_training_model_NMF(
    transcriptome_data = Lawlor,
    model_name = "my_model",
    subtype_vector = subtype_vector,
    rank_estimate = 0,
    exclude_non_interpretable_NMF_components = FALSE,
    training_nr_marker_genes = 100,
    parallel_processes = 1,
    nrun = 1
)
```
Please note the convention for `transcriptome_data` that the row names have to contain the gene names and the column names have to contain the sample names. The `subtype_vector` has to be a character vector.