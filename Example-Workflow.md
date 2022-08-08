# Example workflow

## Setup steps

### Collect conda manager information
CMEC uses conda to manage software environments. There are multiple ways to install conda, and it may already be installed on your system. Some computing clusters have a central conda installation - consult the documentation for your platform.  

Don't have conda? You can follow this [guide from conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html#) to install Miniconda or Anaconda. 

Have conda now? Locate the following two pieces of information:

1. Conda environment directory: The path to the directory where conda environments are saved. 
- Run `conda info` command and look at the result for "envs directories".  
- Can also try `ls $(conda info --base)/envs` to list this directory.  
- In Miniconda3, for example, this is usually ~/miniconda3/envs.  
- Consult documentation for the platform you are working on when using HPC systems.

2. Conda executable path: The path to your conda.sh executable.  
- Try `ls $(conda info --base)/etc/profile.d/conda.sh`. If it lists a valid file, that is probably the one you want.   
- In Miniconda3, for example, this is usually ~/miniconda3/etc/profile.d/conda.sh.  
- Consult documentation for the platform you are working on when using HPC systems.  

### CMEC driver
[Create a conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-with-commands) for CMEC ("cmec" is a suggested name for the new environment):
```
>> conda create -n cmec -c conda-forge cmec_driver
```

Activate the environment. Set up CMEC driver user settings using the conda information from the previous section:

```
>> conda activate cmec
>> cmec-driver setup --conda_source <path to conda executable> --env_root <conda env directory>
```

### Module Manager
Clone the module manager in a convenient location:
```
>> git clone https://github.com/cmecmetrics/cmec-module-man.git
```

Enter the module manager directory to edit the user settings.
```
>> cd cmec-module-man
```

Copy .module_manager_user_settings-example to .module_manager_user_settings. 
```
cp .module_manager_user_settings-example .module_manager_user_settings
```

Edit the following variables in .module_manager_user_settings based on your conda setup and git setup. This file uses JSON formatting. 

| variable | definition |  
| -------- | ---------- | 
| git_clone_https | (bool) true to use https, false to use ssh |  
| conda_env_dir | (string) Path to conda environments directory |  
| conda_source_file | (string) Path to your conda.sh executable |  
| sample_data_dir | (string) Save sample data in this directory path. Should have room for at least 2 GB of data |

For example:
```
{
    "git_clone_https": true,
    "conda_env_dir": "/Users/username/miniconda3/envs",
    "conda_source_file": "/Users/username/miniconda3/etc/profile.d/conda.sh",
    "sample_data_dir": "sample_data"
}
```

Save .module_manager_user_settings when finished editing.  


## Installing the PMP
This step will use the module manager to install the PMP and download sample data. The sample dataset is large (2 GB) and will take several minutes to download.

Activate CMEC conda environment:
```
>> conda activate cmec
```

Enter the repo:
```
>> cd cmec-module-manager
```

Run install command:
```
>> python setup_module.py PMP
```

Respond to the prompts as the installation runs.  

Respond "y" or hit enter to start the installation.
```
Run PMP recipe? [Y/n] y
```

Respond "y" or hit enter to download the PMP tarball.
```
Download PCMDI Metrics Package (PMP)? [Y/n] y
```

Respond "y" or hit enter to create the conda environment.
```
Install PMP conda environment? [Y/n] y
```

Respond "y" or hit enter to download the sample data (this will take several minutes).
```
Download sample data? [Y/n] y
```

Verify that the PMP is listed:
```
>> cmec-driver list
```

You should see something like this (may be different if you have registered additional modules).
```
Reading CMEC library
CMEC library contains 1 module
----------------------------------------------------------
 PMP [6 configurations]
----------------------------------------------------------
```
Verify that the sample data folder contains the following directories.

CMIP5_demo_clims  
CMIP5_demo_data  
CMIP5_demo_timeseries  
misc_demo_data  
obs4MIPs_PCMDI_clims  
obs4MIPs_PCMDI_daily  
obs4MIPs_PCMDI_monthly  

## Running the PMP

### Output directory
When running cmec-driver, you will need to designate an output directory. Create a CMEC output directory in a convenient location with at least 3 MB of space. Any name can be used for the directory.
```
>> mkdir output
```

### Run Mean Climate
The general pattern of the cmec-driver command is:
```
>> cmec-driver run --obs obs_directory model_directory output_directory module/configuration
```

Use the following command to run the PMP mean climate configuration, substituting the paths for your "sample_data" and "output" directories:
```
>> cmec-driver run --obs sample_data/PMP/obs4MIPs_PCMDI_clims \  
sample_data/PMP/ output/ PMP/mean_climate
```

If prompted to overwite existing output, chose yes ('y').

This message indicates a success:
```
Module PMP/mean_climate completed.
See cmec-driver log:  output/PMP/mean_climate/cmec-driver.PMP.mean_climate.log.txt
```

Navigate to the "output" directory to find the results.

### Run all the PMP metrics

Here are all of the demo run commands available (substituting your sample_data and output directory paths as needed).  

Mean Climate  
`cmec-driver run --obs sample_data/PMP/obs4MIPs_PCMDI_clims sample_data/PMP/ output/ PMP/mean_climate`  
Monsoon (Sperber)   
`cmec-driver run --obs sample_data/PMP/ sample_data/PMP output/ PMP/monsoon_sperber`  
Monsoon (Wang)  
`cmec-driver run --obs sample_data/PMP/ sample_data/PMP output/ PMP/monsoon_wang`  
MJO  
`cmec-driver run --obs sample_data/PMP/ sample_data/PMP output/ PMP/mjo`  
Modes of variability  
`cmec-driver run --obs sample_data/PMP/ sample_data/PMP output/ PMP/variability_modes`  
Diurnal Cycle  
`cmec-driver run sample_data/PMP/misc_demo_data/atm/3hr/pr/ output/ PMP/diurnal_cycle`  

### User settings (optional for sample data)
The PMP configurations have customizable user settings. The settings are saved in a hidden JSON file under the user's home directory. These do not need to be altered for use with the sample data. 

To run the PMP using your own model inputs, you will need to alter these settings. More information about the settings is availabe in this [README](https://github.com/PCMDI/pcmdi_metrics/tree/main/cmec#readme).

Locate the cmec user settings file:
```
>> ls ~/.cmec/cmec.json
```

Use a text editor to make changes to this file. Be mindful of JSON formatting requirements. Save the edits when finished. CMEC driver will read the saved settings when it runs.