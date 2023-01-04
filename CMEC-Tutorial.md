## Project links
[CMEC website](https://cmec.llnl.gov)  
[Earth System Metrics and Diagnostics standards](https://github.com/Earth-System-Diagnostics-Standards/EMDS)  
[CMEC Module Manager](https://github.com/cmecmetrics/cmec-module-man)  
[CMEC Driver](https://github.com/cmecmetrics/cmec-driver)  
[Autodataman](https://github.com/cmecmetrics/autodataman)  
[Example CMEC Module](https://github.com/cmecmetrics/example_cmec_module)  
[CMEC Short Course Slides](https://cmec.llnl.gov/cmec-data/CMEC_workshop_slides_AMS.pdf)  


## Setup with conda

CMEC uses conda to manage software environments. There are multiple ways to install conda, and it may already be installed on your system. Some computing clusters have a central conda installation - consult the documentation for your platform.  

Don't have conda? You can follow this [guide from conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html#) to install Miniconda or Anaconda. 

### Create conda environment

Activate your base conda environment.

Run the following command to create a new CMEC conda environment:
```
conda create -n cmec -c conda-forge cmec_driver autodataman python=3.10
```

Activate this new conda environment using:
```
conda activate cmec
```
#### Notes on conda environment
Your CMEC conda environment can use any valid conda environment name. "cmec" will be used as the environment name in this tutorial.  
The Python version installed must be greater than 3.6. 

### Collect your local conda information

The module manager (next section) requires two pieces of information about your local conda installation. Locate the following:  

1. Conda environment directory: The path to the directory where conda environments are saved. 
- Run `conda info` command and look at the result for "envs directories".  
- Can also try `echo $(conda info --base)/envs` to list this directory.  
- In Miniconda3, for example, this is usually ~/miniconda3/envs.  
- Consult documentation for the platform you are working on when using HPC systems.

2. Conda executable path: The path to an executable bash script that can be used to activate conda via "source". It may be named conda.sh.  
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

Edit the following variables in .module_manager_user_settings based on your conda setup and git setup. This file uses [JSON formatting](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON). See the [README](https://github.com/cmecmetrics/cmec-module-man#readme) for more information.

| variable | definition |  
| -------- | ---------- | 
| git_clone_https | (bool) true to use https, false to use ssh |  
| conda_env_dir | (string) Path to conda environments directory |  
| conda_source_file | (string) Path to your conda.sh executable |  
| sample_data_dir | (string) Save sample data in this directory path |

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

Only install the modules you wish to run. See the notes below for specific notes on each module.   

**CMECTEST**: The example module creates a small fake data set on install. This data set is written to whatever directory was named as your "sample_data_dir" in the module manager settings. This is different from the other sample data sets in this tutorial.    

**PMP**: It is recommended that you respond "n" to the prompt "Download PMP sample data?" during the workshop due to time limitations. To obtain that data set at a later time, run the following code in the module manager repository (replace sample_data_dir with your sample data directory): 
```
conda activate _CMEC_pcmdi_metrics
python modules/PMP/download_sample_data.py sample_data_dir/PMP
conda deactivate
```
**ILAMB:** ILAMB includes a command to download the complete observational dataset. This command is called “ilamb-fetch” and is documented at https://www.ilamb.org/doc/ilamb_fetch.html. Activate the “ilamb” conda environment created by the module manager before running ilamb-fetch on the command line.   

**MDTF Diagnostics:** Some users find that installing the MDTF_Diagnostics conda environments can take 10-30 minutes. Links to the latest, complete MDTF sample model data sets and observational data sets (needed to run all the PODs) can be found in the MDTF-Diagnostics [README](https://github.com/NOAA-GFDL/MDTF-diagnostics#readme) on GitHub. As of November 2022 the MDTF Diagnostics team is planning an update to the official data, so keep an eye out.   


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

#### Autodataman Update (NEW 12/9/22)

Please update to autodataman version 0.5 in your cmec conda environment. This contains several important fixes! The previous version may not correctly unpack tar files in your repository.
```
conda activate cmec
conda update autodataman
```   

#### Servers and Data sets

Two servers are available. The three datasets in the second table are available on either server. Pick one server and one data set to download in the following sections.
| Servers |
|---------|
| https://cmec.llnl.gov/cmec-data/cmec_tutorial_data  | 
| https://climate.ucdavis.edu/cmec_tutorial   |

| Name | Approximate size |
|------|------------------|
| ILAMB | 350 MB |  
| MDTF_Diagnostics | 120 MB  
| PMP | 330 MB |  

#### Create new repository

Choose a location for this repository that space available for your desired data set(s).  

With an activate CMEC conda environment, use the following commands to create a new autodataman repo and set it as the default repo. You can choose any name for your repo; here, it is called "cmec_tutorial_repo".  
```
autodataman initrepo cmec_tutorial_repo
autodataman setrepo cmec_tutorial_repo
```

This local repo only needs to be created once, and it can store multiple data sets.

#### Obtain sample data

The “autodataman get” command is used to download a specified sample dataset from a specified server.  

The autodataman get command uses the following format:  
```
autodataman get -s your_server data_set_name
```
To set a default server use:  
```
autodataman setserver your_server
```

Example using the cmec.llnl.gov server to download the PMP:   
```
autodataman get -s https://cmec.llnl.gov/cmec-data/cmec_tutorial_data PMP
```

Warning: If you kill the "get" command after the download has started, the autodataman repo will be corrupted. You will need to use a fresh repository to download the same data set a second time. There is an open issue on GitHub for this bug. 

Verify the datasets available in the repo using autodataman "list": 
```
autodataman list
```

### Alternative

If you are not able to use Autodataman, the sample data sets can be downloaded with "wget" from the links below. Extract the files after download.   
MDTF Diagnostics: https://cmec.llnl.gov/cmec-data/cmec_tutorial_data/MDTF_Diagnostics/cmec_2022/MDTF_Diagnostics.tar.gz  
ILAMB: https://cmec.llnl.gov/cmec-data/cmec_tutorial_data/MDTF_Diagnostics/cmec_2022/minimal_ILAMB_data.tgz  
PMP: https://cmec.llnl.gov/cmec-data/cmec_tutorial_data/MDTF_Diagnostics/cmec_2022/PMP.tar.gz  

## Running Modules with CMEC driver 

This section is divided into Module options, Input data, Output, Settings, and Basic usage. Review each section before running cmec-driver.  

These are the steps you will take to run cmec-driver.   

1. Choose module and configuration to run
2. Determine input model and obs paths
3. Create output folder as needed
4. Edit settings for module and configuration (not needed for ILAMB)
5. Run cmec-driver on command line 

### Module options

These are the modules and configurations that can be run with the provided sample data:  
CMECTEST/C1  
CMECTEST/C2  
ILAMB/Sample   
MDTF_Diagnostics/EOF_500hPa  
PMP/mjo  
PMP/monsoon_sperber  
PMP/variability_modes   
 

### Input data

The sample data documented in the Autodataman section can be used as inputs here for ILAMB, MDTF Diagnostics, and PMP, following the tables below. 

Replace <local_repo> with the path to your autodataman local repo.  

ILAMB
| Input | Path |
|-------|------|
| obs | <local_repo>/ILAMB/cmec_tutorial/ILAMB_sample/DATA | 
| model | <local_repo>/ILAMB/cmec_tutorial/ILAMB_sample/MODELS | 

MDTF Diagnostics
| Input | Path |
|-------|------|
| obs | <local_repo>/MDTF_Diagnostics/cmec_tutorial/MDTF_sample/obs_data |  
| model | <local_repo>/MDTF_Diagnostics/cmec_tutorial/MDTF_sample/model |  

PMP
| Input | Path |
|-------|------|
| obs | <local_repo>/PMP/cmec_tutorial/PMP_sample/ |  
| model | <local_repo>/PMP/cmec_tutorial/PMP_sample/ |

The PMP obs and model inputs are identical for these configurations.

The sample data for CMECTEST is located in the sample data directory that was set up in the  module manager.

### Output

Create an output folder before running cmec-driver. The results in this folder will get overwritten if it is used multiple times for the same module and configuration.

### Settings

User settings in ~/.cmec/cmec.json must be updated for PMP and MDTF_Diagnostics before running those modules with the tutorial sample datasets.

PMP variability_modes, mjo, and monsoon_sperber:
```
"PMP/variability_modes": {
    "case_id": "cmec_tutorial",
    "variability_mode": "NAM",
    "seasons": [
        "DJF"
    ],
    "ConvEOF": true,
    "CBF": true,
    "modnames": [
        "ACCESS1-0"
    ],
    "modpath": "CMIP5_demo_data/psl_Amon_%(model)_historical_r1i1p1_195001-200012.nc",
    "varModel": "psl",
    "ModUnitsAdjust": "(True, 'divide', 100.0)",
    "msyear": 1950,
    "meyear": 1999,
    "eofn_mod": 1,
    "reference_data_name": "NOAA-20CR",
    "reference_data_path": "obs4MIPs_PCMDI_monthly/NOAA-ESRL-PSD/20CR/mon/psl/gn/v20210727/psl_mon_20CR_PCMDI_gn_195001-200012.nc",
    "varOBS": "psl",
    "ObsUnitsAdjust": "(True, 'divide', 100.0)",
    "osyear": 1950,
    "oeyear": 1999,
    "eofn_obs": 1,
    "nc_out": false,
    "plot": false,
    "update_json": true
},
"PMP/mjo": {
    "case_id": "cmec_tutorial",
    "modnames": [
        "GISS-E2-H"
    ],
    "modpath": "CMIP5_demo_timeseries/historical/atmos/day/pr/pr_day_%(model)_historical_r6i1p1_20000101-20051231.nc",
    "varModel": "pr",
    "msyear": 2000,
    "meyear": 2002,
    "ModUnitsAdjust": "(True, 'multiply', 86400.0, 'mm d-1')",
    "units": "mm/d",
    "reference_data_name": "GPCP-1-3",
    "reference_data_path": "obs4MIPs_PCMDI_daily/NASA-JPL/GPCP-1-3/day/pr/gn/latest/pr_day_GPCP-1-3_PCMDI_gn_19961002-19980101.nc",
    "varOBS": "pr",
    "ObsUnitsAdjust": "(True, 'multiply', 86400.0, 'mm d-1')",
    "osyear": 1997,
    "oeyear": 1998,
    "nc_out": false,
    "plot": false,
    "update_json": false
},
"PMP/monsoon_sperber": {
    "mip": "cmip5",
    "exp": "historical",
    "modnames": [
        "GISS-E2-H"
    ],
    "modpath": "CMIP5_demo_timeseries/historical/atmos/day/pr/pr_day_GISS-E2-H_historical_r6i1p1_20000101-20051231.nc",
    "modpath_lf": "CMIP5_demo_data/cmip5.historical.GISS-E2-H.sftlf.nc",
    "varModel": "pr",
    "ModUnitsAdjust": "(True, 'multiply', 86400.0)",
    "units": "mm/d",
    "msyear": 2000,
    "meyear": 2005,
    "reference_data_name": "GPCP-1-3",
    "reference_data_path": "obs4MIPs_PCMDI_daily/NASA-JPL/GPCP-1-3/day/pr/gn/latest/pr_day_GPCP-1-3_PCMDI_gn_19961002-19981231.nc",
    "reference_data_lf_path": "misc_demo_data/fx/sftlf.GPCP-IP.1x1.nc",
    "varOBS": "pr",
    "ObsUnitsAdjust": "(True, 'multiply', 86400.0)",
    "osyear": 1997,
    "oeyear": 1998,
    "includeOBS": true,
    "update_json": false,
    "nc_out": false,
    "plot": false
}
```

MDTF_Diagnostics EOF_500hPa:
```
"MDTF_Diagnostics/EOF_500hPa": {
    "CASENAME": "QBOi.EXP1.AMIP.001",
    "model": "CESM",
    "convention": "NCAR",
    "FIRSTYR": 1977,
    "LASTYR": 1981
}
```

### Basic usage

The cmec-driver run command uses the following format:
```
cmec-driver run --obs obs_dir model_dir output_dir module/configuration
```
For example:
```
cmec-driver run --obs obs model output PMP/mjo
```

Results will be located in the designated "output" folder. 

The obs input uses a flag, and the other three inputs (model dir, output dir, and module) are positional arguments. For more information, see the cmec-driver [README](https://github.com/cmecmetrics/cmec-driver#usage).  