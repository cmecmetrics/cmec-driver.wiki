### Create conda environment

Run the following command to create a new CMEC conda environment:
```
conda create -n cmec -c conda-forge cmec_driver autodataman python=3.10
```

Activate this conda environment using:
```
conda activate cmec
```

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

### Module Manager
Clone the module manager in a convenient location:
```
git clone https://github.com/cmecmetrics/cmec-module-man.git
```

Enter the module manager directory to edit the user settings.
```
cd cmec-module-man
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

### Autodataman