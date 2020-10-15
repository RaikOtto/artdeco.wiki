## Visualizing similarity predictions
It is important to interpret the similarity predictions given the clustering of the data. In order to detect clusters, a correlation heatmap can be used along with an overlay of similarity predictions. The rational is, that samples that show a comparable differentiation state should cluster together, which is why a heatmap creator is included in the artdeco package and can be utilized as follows. First the analyzed [transcriptome data](https://github.com/RaikOtto/artdeco/wiki/Deconvolving-transcriptomes#data-preparations) is loaded and afterwards the similarity predictions from [step two](https://github.com/RaikOtto/artdeco/wiki/Deconvolving-transcriptomes#deconvolution-algorithms) are being passed on to the visualization function.

### Parameters of the visualization functions

### Heatmap
```{r}
create_heatmap_deconvolution(
    deconvolution_results = deconvolution_results,
    visualization_data = transcriptome_data,
    utilize_sadanandam_genes = TRUE
)
```
### PCA
Prior to creating the PCA plot of the `transcriptome_data` and the `deconvolution_results`, it is necessary to install the [`ggbiplot`](https://github.com/vqv/ggbiplot) package.

```{r}
# install devtools if necessary
install.packages('devtools')

# install the ggbiplot package
devtools::install_github("vqv/ggbiplot")

create_PCA_deconvolution(
    visualization_data = transcriptome_data,
    deconvolution_results = deconvolution_results,
    utilize_sadanandam_genes = TRUE
)
```