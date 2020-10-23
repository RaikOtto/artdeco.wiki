Adding a new model requires 1) training data and 2) a labeling vector of the training data specifying the cell type of each training sample.
There is a training function for each included algorithm (NMF, MuSiC, BSeq-sc):
* `add_deconvolution_training_model_NMF`
* `add_deconvolution_training_model_music`
* `add_deconvolution_training_model_bseqsc`   

Each training function has different parameters. Please see the manuals of the functions for more details.

```R
data(Lawlor) # Data from Lawlor et al.
Lawlor[1:5,1:5] # training data
#          GSM2303146 GSM2303147 GSM2303148 GSM2303149 GSM2303150
#SACS-AS1        0.00          0       0.00       0.00       0.00
#LINC00327       0.00          0       1.64       1.64       0.00
#SOX21-AS1       0.00          0       0.00       0.00       0.00
#LINC00557       0.00          0       0.00       0.00       0.00
#SPATA13        13.87          0      88.41       6.09      57.55

data(meta_data)

subtype_vector = as.character(meta_data$Subtype) # extract the training sample subtype labels
subtype_vector[1:6] # show subtype definition
#[1] "None/Other" "Beta"       "Beta"       "Beta"       "None/Other" "Beta"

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
#[1] "Variance filtering"
#[1] "Calculating marker genes for subtype: None/Other"
#[1] "Calculating marker genes for subtype: Beta"
#[1] "Calculating marker genes for subtype: Stellate"
#[1] "Calculating marker genes for subtype: Ductal"
#[1] "Calculating marker genes for subtype: Alpha"
#[1] "Calculating marker genes for subtype: Acinar"
#[1] "Calculating marker genes for subtype: Gamma"
#[1] "Calculating marker genes for subtype: Delta"
#[1] "Finished extracting marker genes for subtypes"
#[1] "Commencing NMF training, this may take some time"
#[1] "Amount of parallel processes utilized:  1"
#[1] "Succesfully finished NMF training"
#[1] "Storing model: ~/artdeco/Models/NMF/my_model.RDS"
#[1] "Finished training model: my_model"
```
Please note the convention for `transcriptome_data` that the row names have to contain the gene names and the column names have to contain the sample names. The `subtype_vector` has to be a character vector.