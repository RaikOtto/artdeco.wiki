### Showing models
In order to get an overview of the included models for each algorithm, it is possible to list them with these functions:
* `show_models_NMF`
* `show_models_music`
* `show_models_bseqsc` or
* `show_models` specifying the parameter `lib_name` with either `NMF`, `music`, `bseqsc` or `all`

### Removing models
By specifying the name of the model it is possible to remove it using the following functions:
* `remove_model_NMF`
* `remove_model_music`
* `remove_model_bseqsc` or
* `remove_model` specifying the parameter `lib_name` with either `NMF`, `music`, `bseqsc` or `all`

### Example
```{r}
models = show_models_NMF()
print(models)

model_to_be_removed = "my_model"
remove_model_NMF(
    model_name = model_to_be_removed,
    test_mode = TRUE
)
```