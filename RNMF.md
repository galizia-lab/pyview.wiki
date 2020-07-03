## About this method
* **Plugin name for component segmentation in VIEW:** rnmf
* **Reference:** Soelter, J., Schumacher, J., Spors, H., & Schmuker, M. (2014). Automatic segmentation of odor maps in the mouse olfactory bulb using regularized non-negative matrix factorization. NeuroImage, 98, 279–288. https://doi.org/10.1016/j.neuroimage.2014.04.041
* Part of [FUImaging](https://github.com/jansoe/FUImaging). [Here](https://gitlab.inf.uni-konstanz.de/ag-galizia/FUImaging) is the recommended fork to use, which is installable and compatible with Python3
* **Must read before using plugin** :
    * Readme of the respository

## Plugin Parameters
| Plugin Name | Param Name     | Method Type          | Param Description | Param Value Type | Param Default Value | 
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|----------------------|-----------------------------------------------------------------------------------------------------------|------------------|---------------------| 
| rnmf | num_components | component_estimation | number of components expected | int             | 100  | 
| rnmf | maxcount       | component_estimation | maximal number of iterations | int              | 100  | 
| rnmf | smooth_param   | component_estimation | strength of smoothness regularisation | float   | 0    | 
| rnmf | sparse_param   | component_estimation | strength of sparseness regularisation | float   | 0    | 
| rnmf | sparse_fct     | component_estimation | 'global_sparse': sparseness regularisation over all components;'local_sparse': sparseness regularisation within a component | str            | global_sparse | 
| rnmf                                                                                                                                                               | neg_time       | component_estimation | if True negative activations are allowed                                                                  | bool             | False               | 
| rnmf                                                                                                                                                               | init           | component_estimation | "initial guess of factorization. Valid values are 'convex' ,'random' or dictionary with keys 'A' and 'X'" | str              | convex              | 
| rnmf                                                                                                                                                               | eps            | component_estimation | value to avoid divisions by zero                                                                          | float            | 1e-5                | 
| rnmf                                                                                                                                                               | verbose        | component_estimation | number of iterations with output to stdout                                                                | int              | 0                   | 

