## Setup

### Create conda environment

Run the following command to create a new CMEC conda environment:
```
conda create -n cmec -c conda-forge cmec_driver autodataman python=3.10
```

Activate this conda environment using:
```
conda activate cmec
```
#### Notes on conda environment
Your CMEC conda environment can use any valid conda environment name. "cmec" will be used as the environment name in this tutorial.  
The Python version installed must be greater than 3.6. 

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

## Module Manager
The CMEC Module Manager contains pre-written download and installation scripts for several CMEC modules. The source code is available at https://github.com/cmecmetrics/cmec-module-man. It is not currently available through conda-forge.

### Setting up the module manager 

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

Edit the following variables in .module_manager_user_settings based on your conda setup and git setup. This file uses JSON formatting. See the [README](https://github.com/cmecmetrics/cmec-module-man#readme) for more information.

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

### Installing modules with the Module Manager

#### Before you get started
Only install the modules you wish to run. Some modules require substantial storage space or long installation times (for example, some users find that installing the MDTF_Diagnostics conda environments can take 10-30 minutes).   

**PMP only**: It is recommended that you respond "n" to the prompt "Download PMP sample data?" during the workshop. If you wish to obtain that dataset at a later time, run the following code in the module manager repository (replace <sample data dir> with your sample data directory): 
```
conda activate _CMEC_pcmdi_metrics
python modules/PMP/download_sample_data.py <sample data dir>
conda deactivate
```
**ILAMB only:** ILAMB includes a command to download the complete observational dataset. This command is called “ilamb-fetch” and is documented at https://www.ilamb.org/doc/ilamb_fetch.html. Activate the “ilamb” conda environment created by the module manager before running ilamb-fetch on the command line.  


#### Instructions
Use the "setup_module.py" script in the Module Manager repository to install modules. This script must be run in your "cmec" conda environment.

Install commands follow the pattern:
```
python setup_module.py <module name>
```
For example:
```
python setup_module.py CMECTEST
python setup_module.py PMP
python setup_module.py ILAMB
python setup_module.py MDTF_Diagnostics
```
Running this command starts a dialogue. An example from the CMECTEST module is shown below.
```
python setup_module.py CMECTEST
Run CMECTESt recipe? [Y/n] y
...
Example CMEC Module requires 1 or more conda environments for use.
Install Example CMEC Module conda environments? [Y/n] y
...
Creating test dataset.
Test dataset created in cmec-module-man/sample_data_tmp/CMECTEST/test_data/.

Removing existing module registration from CMEC library if present

Registering module CMECTEST
Module CMECTEST successfully registered
```

## Autodataman

Autodataman was installed into the “cmec” conda environment in the “Create Conda Environment” section. Autodataman can be found on GitHub at https://github.com/cmecmetrics/autodataman. 

This tutorial uses just a few of the autodataman features. To learn more about the autodataman capabilities, see the [README](https://github.com/cmecmetrics/autodataman#command-line) on GitHub.    

#### Create new repository
Choose a location for this directory that has 200MB – 1GB of space available. Activate a CMEC conda environment.  

Use the following commands in your CMEC conda environment to create a new autodataman repo with “initrepo”. Optionally, set it as the default repo with “setrepo”.
```
autodataman initrepo cmec_tutorial_repo
autodataman setrepo cmec_tutorial_repo  # optional
```
#### Obtain sample data
(Optional) Use “setserver” to set the tutorial server as your default data server.  
```
autodataman setserver https://cmec.llnl.gov/cmec-data/cmec_tutorial_data
```
The “autodataman get” command is used to download a specified sample dataset from a specified server. The next three commands show how to download any of the three sample datasets available on server https://cmec.llnl.gov/cmec-data/cmec_tutorial_data.   

Using default server and repo, if set:  
```
autodataman get PMP
autodataman get ILAMB
autodataman get MDTF_Diagnostics
```

Same command, but explicitly providing server (-s) and local repo (-l) for the PMP:   
```
autodataman get -s https://cmec.llnl.gov/cmec-data/cmec_tutorial_data -l cmec_tutorial_repo PMP
```

Approximate sizes of sample datasets:  
ILAMB: 350 MB  
MDTF: 120 MB  
PMP: 330 MB  

Verify the datasets available in the repo using autodataman "list": 
```
autodataman list -l cmec_tutorial_data
```
## Running Modules with CMEC driver

