### Showing models


### Removing models
Removing models is fairly straight forward; list the models after specifying the Machine-Learning algorihm i.e. 'NMF' or 'bseqsc' etc..

```{r}
models = list.files(system.file("Models/NMF", package = "artdeco"))
print(models)

model_to_be_removed = "my_model"
remove_model_NMF(
    model_name = model_to_be_removed,
    test_mode = TRUE
)
```