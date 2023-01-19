Modules need to be compliant with the Earth System Metrics and Diagnostics (EMDS) [standards](https://github.com/Earth-System-Diagnostics-Standards/EMDS).

Along with these standards, there are some requirements that are specific to compliance with CMEC. More information about those requirements is provided below.

## Naming the module
The module name can contain alphanumeric characters and the underscore. It should not contain a slash as this character is used to specify a specific module configuration when running `cmec-driver`. `cmec-driver` will throw an error if the module name contains any other characters.

## Module inputs
### CMEC environment variables
Your module should recognize the CMEC environment variables, summarized here. More information is available in the standards documentation.  
Model data directory: $CMEC_MODEL_DATA  
Observations data directory: $CMEC_OBS_DATA  
CMEC configuration file: $CMEC_CONFIG_DIR/cmec.json  
Metrics output directory: $CMEC_WK_DIR   
Module code directory: $CMEC_CODE_DIR  
Conda source file: $CONDA_SOURCE  
Conda environment directory: $CONDA_ENV_ROOT

The values of the environment variables are printed to the command line by cmec-driver whenever the `cmec-driver run` command is executed. Developers can also open cmec_run.sh in the output directory to see these variables.

If the module has other environment requirements (for example, installed python packages), `cmec-driver` does not mandate how to meet these requirements. Users can be asked to install and activate environments ahead of running a metrics package, or a module can activate an environment at runtime (recommended). 

Conda environments can be activated in the module driver script by using the following lines. Replace 'env_name_here' with the name of your environment. It is recommended that your conda environment name follows the format _CMEC_module_name.    
```
source $CONDA_SOURCE 
conda activate $CONDA_ENV_ROOT/env_name_here
```

### User settings
Users should not need to edit any files in the module source code to run the module. If there are settings that the user can modify at runtime, these should be read from $CMEC_CONFIG_DIR/cmec.json. In this file, the module settings are contained in a JSON object. The object key is either the “module short name” (e.g. “Drought_Metrics”) or “module short name/configuration name” (e.g. “PMP/mjo” or “PMP/mean_climate”). The Drought Metrics package shows [one way](https://github.com/cmecmetrics/Drought_Metrics/blob/main/drought_metrics.py#L49) of loading the user settings in a Python script.

CMEC driver checks for a malformed cmec.json file when doing “register” or “unregister”. However, “run” does not do any checks on cmec.json.

Default values can be provided in the module/configuration settings files under the key “default_parameters” ([example from Drought Metrics package](https://github.com/cmecmetrics/Drought_Metrics/blob/main/settings.json#L35)). These defaults are populated in cmec.json when the module is registered with `cmec-driver`.

### Running the module
`cmec-driver run` executes the driver script that is linked in the settings JSON for the configuration being run. The driver script must be executable.

The module should communicate at runtime if new jobs are being launched that will outlive the module instance and should provide any information needed to monitor those jobs.

## Module outputs
An [example of the outputs](https://github.com/cmecmetrics/Drought_Metrics/tree/main/example_output) for the Drought Metrics package shows the output.json and html page.

### Output.json
As described in the standards documentation, a descriptive json must be included with the module outputs. 

### Html page
Developers are invited to include an html page in the module results bundle that helps users navigate the output metrics and figures. This is not required.

## How does CMEC driver work?
CMEC driver is a command line tool that runs earth system metrics modules. At runtime it sets up the output directory for each module, writes a custom bash script for the module, and runs the custom script in a subprocess. In the custom script (called cmec_run.bash), cmec-driver exports environment variables, activates any conda environments needed, and runs the driver script that comes with the module.  

CMEC driver has built-in support for running MDTF Diagnostics PODs without the MDTF Diagnostics preprocessor. MDTF Diagnostics must be installed using the CMEC module manager to access this support. CMEC does not currently support the multi-run capability of MDTF Diagnostics.