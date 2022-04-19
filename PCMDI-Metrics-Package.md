Several metrics from the [PCMDI Metrics Package (PMP)](https://github.com/PCMDI/pcmdi_metrics) now have a cmec-driver interface. A list of the available metrics can be found in the [PMP CMEC README](https://github.com/PCMDI/pcmdi_metrics/tree/master/cmec#readme), along with guidance for setting the parameter file.  

The [CMEC Module Manager](https://github.com/cmecmetrics/cmec-module-man) has a script to install and register the PMP. Alternatively, follow the steps below to set up the PMP for CMEC driver.  

## Installation and Setup
1. [Install](https://github.com/PCMDI/pcmdi_metrics/wiki/Install-using-conda-forge-(recommended)) cmec-driver. Name your conda environment "_CMEC_pcmdi_metrics".  
2. Clone the [PMP code repository](https://github.com/PCMDI/pcmdi_metrics). CMEC interface files are needed which are not included with the conda installation.  
4. Register PMP with cmec-driver:  
`cmec-driver register <path to PMP repository>`.   
After registration, the PMP default settings will be populated in config/cmec.json.
5. Obtain the PMP observations database (TBD).  

## Steps to run the PMP metrics
1. Create a model input folder containing your model files.  
2. Create an output folder if one does not already exist.  
3. Make any needed changes to the configuration file ~/.cmec/cmec.json.
4. From the cmec-driver directory, run your desired PMP configuration. For example, if the observations are in the PCMDIobs2 folder and models are in the my_models folder:  
`cmec-driver run --obs PCMDIobs2/ my_models/ output/ PMP/mean_climate`


