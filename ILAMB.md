A CMEC driver interface is provided in [ILAMB 2.6](https://github.com/rubisco-sfa/ILAMB). To run ILAMB with cmec driver, follow these steps:

1. [Install](https://github.com/cmecmetrics/cmec-driver/wiki/Installation-and-Setup) cmec-driver
2. Clone the [ILAMB code repository](https://github.com/rubisco-sfa/ILAMB)
3. Create and activate an environment with the ILAMB 2.6 ([instructions](https://www.ilamb.org/doc/install.html)).
4. Register ILAMB with cmec-driver:
`python cmec-driver.py register <path to ILAMB repository>`. After registration, the ILAMB settings will be populated in config/cmec.json.
6. Obtain the ILAMB [observations database](https://www.ilamb.org/doc/ilamb_fetch.html).
7. Create a model data input folder, following the ILAMB [model folder structure](https://www.ilamb.org/doc/add_model.html).
8. Create an output folder if one does not already exist.
9. Make any needed changes to the configuration file cmec-driver/config/cmec.json.
10. From the cmec-driver directory, run your desired ILAMB configuration. For example, if the observations are in the DATA folder and models are in the my_models folder:
`python cmec-driver.py run -obs DATA/ my_models/ output/ ILAMB/forcings`
11. For new runs with different model data or settings, only steps 6-9 need to be repeated.

Custom Configuration:
Along with several preset configurations, there is an option to select a subset of confrontations from the [CMIP configuration](https://github.com/rubisco-sfa/ILAMB/blob/master/cmec-driver/cmip.json). This configuration is called "Custom". Which confrontations are run is controlled by the "confrontations" key under "ILAMB/Custom" in the cmec.json settings file. By default, the "Surface Upward SW Radiation" and "Albedo" confrontations are listed, but these can be replaced with any H1 or H2 heading from the [cmip.cfg](https://github.com/rubisco-sfa/ILAMB/blob/master/src/ILAMB/data/cmip.cfg) file.
