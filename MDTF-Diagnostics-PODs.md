(Deprecated in v1.1.6) CMEC driver v1.1.1+ can run individual PODs from the MDTF Diagnostics framework. Each POD is treated as a single module, bypassing the MDTF driver.

## POD Installation
The [CMEC Module Manager](https://github.com/cmecmetrics/cmec-module-man) has a script to install and register MDTF Diagnostics. Alternatively, follow the [MDTF Quickstart](https://github.com/NOAA-GFDL/MDTF-diagnostics#quickstart-installation-instructions) instructions (Steps 1 and 2) to install the MDTF code. Step 1 is required. 

## Inputs
### Observations
Users must download the digested observational data from Step 2 of the [MDTF Quickstart](https://github.com/NOAA-GFDL/MDTF-diagnostics#quickstart-installation-instructions) instructions. The model datasets from Step 2 are optional for running the sample cases. The locations of the observations (and sample cases, if needed) should be noted for later use.

### Model files
Users should ensure that their model files comply with the format expected by the PODs they wish to run.
Input model files should follow the MDTF conventions for [directory structure](https://mdtf-diagnostics.readthedocs.io/en/latest/sphinx/ref_data_sources.html#ref-data-source-localfile) and [data requirements](https://mdtf-diagnostics.readthedocs.io/en/latest/sphinx/ref_conventions.html). In addition, this [Getting Started guide](https://mdtf-diagnostics.readthedocs.io/en/latest/sphinx/start_config.html#preparing-your-data-for-use-by-the-package) about preparing data for use with the MDTF driver may also be helpful. 

CMEC driver does not process the model files in any way. It passes the model directory to the POD(s) via an environment variable, along with any settings from the cmec.json configuration. 

### Settings
There are five variables that must be set for each POD after it is registered. These can be edited in ~/.cmec/cmec.json. Empty values are initially provided for "CASENAME", "model", "convention", "FIRSTYR", and "LASTYR". The meaning of these variables is documented in the [Options controlling the analysis](https://mdtf-diagnostics.readthedocs.io/en/latest/sphinx/start_config.html#options-controlling-the-analysis) section of the MDTF documentation.

## Basic commands
To register a POD, use the path to the POD code within the MDTF codebase.  
`cmec-driver register path/to/MDTF-diagnostics-3.0-beta.3/diagnostics/pod_name`  
For example:  
`cmec-driver register MDTF-diagnostics-3.0-beta.3/diagnostics/EOF_500hPa`   

To see which PODs are registered:  
`cmec-driver list --all`  

To unregister a POD:  
`cmec-driver unregister pod_name`  
For example:  
`cmec-driver unregister EOF_500hPa`  

To run a POD:  
`cmec-driver run --obs obs_data/ model/ output/ pod_name1 pod_name_2 ...`  
For example:  
`cmec-driver run --obs obs_data/ model/ output/ EOF_500hPa`  

### Run with sample data  
Register the PODs to run.  

Instructions for downloading the sample data can be found on the [MDTF code README](https://github.com/NOAA-GFDL/MDTF-diagnostics#2-download-the-sample-data).  

Update the CMEC configuration (~/.cmec/cmec.json) with the case information for the sample data. For example:  
```
{
    "EOF_500hPa": {
            "CASENAME": "QBOi.EXP1.AMIP.001",
            "model": "CESM",
            "convention": "NCAR",
            "FIRSTYR": 1977,
            "LASTYR": 1981
    }
}
```  
In the following example, the "obs_data" folder contains a sub-folder with pre-processed observations for each POD, and the "model" folder contains sub-folders with model data for each case. The "output" folder is a pre-made directory for CMEC output.  

To run a POD:  
`cmec-driver run --obs obs_data/ model/ output/ EOF_500hPa`  

## Other notes  
CMEC driver does not preprocess model files in the same way that MDTF driver does. It can translate file names between conventions via environment variables, but it will not edit the model files in any way. Users should ensure that their model files are formatted to use the correct units, time coordinates, and time ranges as needed by the POD.

### Precipitation variable mis-match  
CMEC driver will warn about the specific case where the precipitation variable name in one convention does not match what is expected by the POD. CMEC driver is only using the variable name, and not the metadata, to issue this warning, so if the user has edited the variable value to match the POD this warning will still display.
<img width="922" alt="Screen Shot 2021-11-22 at 5 02 22 PM" src="https://user-images.githubusercontent.com/18147700/142957035-a50d1b75-381d-4ff1-9041-8c7b1d1cee60.png">

### No convention  
Users can set "convention: "None"" in the cmec.json configuration if their model files use cf-units and do not require variable name translation. If the model files originally used the NCAR convention and still use the CESM native date index, the "date_int_offset" should be set to 1 in cmec.json. 