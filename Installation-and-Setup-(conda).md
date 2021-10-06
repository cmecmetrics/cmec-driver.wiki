
## Installation in a new conda environment:    
conda config --add channels conda-forge  
conda config --set channel_priority strict  
conda create -y -n cmec -c conda-forge/label/cmec_dev python=3.9 cmec_driver  
conda activate cmec  
cmec-driver --help  

## Commands:   
cmec-driver register <module path>  
cmec-driver unregister <module name>  
cmec-driver list --all  
cmec-driver setup --conda_source <path> --env_root <path> --clear_conda  
cmec-driver run --obs <model> <output> <module name>  

The library file and configuration file are created in the user's home directory as .cmeclibrary and .cmec/cmec.json. These files do not exist until cmec-driver register is run for the first time.

## Examples  
Usage is similar to older versions of cmec-driver.  
 
cmec-driver register ../Drought_Metrics  
> Registering /Users/ordonez4/Documents/git/Drought_Metrics  
> Validating settings.json  
> Writing default settings to /Users/ordonez4/.cmec/cmec.json  
> Reading CMEC library  
> Adding new module to library  
> Writing CMEC library  

cmec-driver list  
> Reading CMEC library  
> CMEC library contains 1 modules  
> \------------------------------------------------------------  
>  Drought_Metrics [1 configuration]  

cmec-driver setup --conda_source ~/miniconda3/etc/profile.d/conda.sh --env_root ~/miniconda3/envs  
> Reading CMEC library  
> Validating conda install location    
> Setting conda root  
> Validating environment directory  
> Setting environment root  
> Writing CMEC library  

cmec-driver run --obs obs/ model/ output/ Drought_Metrics    
> Reading CMEC library  
> Identifying drivers  
> The following 1 modules will be executed:  
> \------------------------------------------------------------  
> MODULE_NAME: Drought_Metrics  
> MODULE_PATH: Drought_Metrics  
>   /Users/user/Drought_Metrics/cmec_drought_metrics.sh  
> \------------------------------------------------------------  
> The following environment variables will be set:  
> \------------------------------------------------------------  
> CMEC_OBS_DATA=/Users/user/cmec-driver/obs/Drought_Metrics  
> CMEC_MODEL_DATA=/Users/user/cmec-driver/model/Drought_metrics  
> CMEC_WK_DIR=/Users/user/cmec-driver/output/$MODULE_NAME  
> CMEC_CODE_DIR=$MODULE_PATH  
> CMEC_CONFIG_DIR=/Users/user/.cmec  
> \------------------------------------------------------------  
> Creating output directories  
> Path /Users/user/cmec-driver/output/Drought_Metrics already exists. Overwrite? [y/n] y  
> /Users/user/cmec-driver/output/Drought_Metrics/cmec_run.bash  
> Executing driver scripts  
> \------------------------------------------------------------  
> Drought_Metrics  
> Running drought metrics   
> Creating CMEC output  
> \------------------------------------------------------------  

cmec-driver unregister Drought_Metrics  
> Reading the CMEC library  
> Removing configuration  
> Removing module  
> Writing CMEC library  