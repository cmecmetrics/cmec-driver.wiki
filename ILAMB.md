A CMEC driver interface is provided in [ILAMB 2.6](https://github.com/rubisco-sfa/ILAMB). 

## Installation  
The [CMEC Module Manager](https://github.com/cmecmetrics/cmec-module-man) has a script to install and register ILAMB (Replacing steps 1-4 here). Alternatively, follow the steps below to install ILAMB with cmec driver:  
1. [Install](https://github.com/cmecmetrics/cmec-driver/wiki/Installation-and-Setup-(conda)) cmec-driver
2. Clone the [ILAMB code repository](https://github.com/rubisco-sfa/ILAMB)
3. Create and activate an environment with the ILAMB 2.6 ([instructions](https://www.ilamb.org/doc/install.html)).
4. Register ILAMB with cmec-driver:
`cmec-driver register <path to ILAMB repository>`. After registration, the ILAMB settings will be populated in config/cmec.json.

## Run ILAMB
5. Obtain the ILAMB [observations database](https://www.ilamb.org/doc/ilamb_fetch.html).
6. Create a model data input folder, following the ILAMB [model folder structure](https://www.ilamb.org/doc/add_model.html).
7. Create an output folder if one does not already exist.
8. Make any needed changes to the configuration file ~/.cmec/cmec.json.
9. Run your desired ILAMB configuration. For example, if the observations are in the DATA folder and models are in the my_models folder:
`cmec-driver run --obs DATA/ my_models/ output/ ILAMB/Sample`
10. For new runs with different model data or settings, only steps 6-9 need to be repeated.

Custom Configuration:
Along with several preset configurations, there is an option to select a subset of confrontations from the [CMIP configuration](https://github.com/rubisco-sfa/ILAMB/blob/master/cmec-driver/cmip.json). This configuration is called "Custom". Which confrontations are run is controlled by the "confrontations" key under "ILAMB/Custom" in the cmec.json settings file. By default, the "Surface Upward SW Radiation" and "Albedo" confrontations are listed, but these can be replaced with any H1 or H2 heading from the [cmip.cfg](https://github.com/rubisco-sfa/ILAMB/blob/master/src/ILAMB/data/cmip.cfg) file.
