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
```R
models = show_models_NMF()
print(models)
# [1] "Alpha_Beta_Delta_Gamma_Xin"                           
# [2] "Alpha_Beta_Gamma_Delta_Acinar_Ductal_Baron"           
# [3] "Alpha_Beta_Gamma_Delta_Acinar_Ductal_Hisc_Baron"      
# [4] "Alpha_Beta_Gamma_Delta_Acinar_Ductal_Hisc_Lawlor"     
# [5] "Alpha_Beta_Gamma_Delta_Acinar_Ductal_Hisc_Segerstolpe"
# [6] "Alpha_Beta_Gamma_Delta_Acinar_Ductal_Lawlor"          
# [7] "Alpha_Beta_Gamma_Delta_Acinar_Ductal_Segerstolpe"     
# [8] "Alpha_Beta_Gamma_Delta_Baron"                         
# [9] "Alpha_Beta_Gamma_Delta_Lawlor"                        
#[10] "Alpha_Beta_Gamma_Delta_Segerstolpe"                   
#[11] "my_model"    

model_to_be_removed = "my_model"
remove_model_NMF(
    model_name = model_to_be_removed,
    test_mode = TRUE
)
#[1] "Deleted model: my_model"
```