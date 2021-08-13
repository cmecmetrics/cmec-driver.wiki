Several metrics from the [PCMDI Metrics Package (PMP)](https://github.com/PCMDI/pcmdi_metrics) now have a cmec-driver interface. A list of the available metrics can be found in the [PMP CMEC README](https://github.com/PCMDI/pcmdi_metrics/tree/master/cmec#readme), along with guidance for setting the parameter file.

## Installation and Setup
1. [Install](https://github.com/cmecmetrics/cmec-driver/wiki/Installation-and-Setup) cmec-driver
2. Clone the [PMP code repository](https://github.com/PCMDI/pcmdi_metrics)
3. Create a conda environment called "_CMEC_pcmdi_metrics" using the latest PMP version. A file is provided in the pcmdi_metrics repo to help:  
`conda env create -f pcmdi_metrics/cmec/cmec_pcmdi_metrics.yml`.  
If a different method is needed, follow the [instructions from the PMP documentation](https://pcmdi.github.io/pcmdi_metrics/install.html). 
4. Register PMP with cmec-driver:  
`python cmec-driver.py register <path to PMP repository>`.   
After registration, the PMP default settings will be populated in config/cmec.json.
5. Obtain the PMP observations database (TBD).

## Steps to run the PMP metrics
1. Create a model input folder containing your model files.
2. Create an output folder if one does not already exist.
3. Make any needed changes to the configuration file cmec-driver/config/cmec.json.
4. From the cmec-driver directory, run your desired PMP configuration. For example, if the observations are in the PCMDIobs2 folder and models are in the my_models folder:  
`python cmec-driver.py run -obs PCMDIobs2/ my_models/ output/ PMP/mean_climate`


