# Installation
## CMEC driver
The cmec-driver code is obtained by cloning the cmec-driver repository. Navigate to https://github.com/cmecmetrics/cmec-driver. Click the green “Code” button and choose your preferred method of cloning the repository.

For example, to clone via https, navigate to the location on your machine where you want to store the cmec-driver repo and type:

`git clone https://github.com/cmecmetrics/cmec-driver.git`

This will create a local cmec-driver repository with the latest cmec-driver code.

If the cmec-driver repository was copied to the wrong location, the directory can be moved or deleted (you can use `rm -rf` when deleting on the command line to avoid numerous prompts).

## Python 3 and Conda
The cmec-driver interface requires the Python 3+ standard library to run. 

However, the modules that can be run via cmec-driver can require a conda installation (version >= 4.4) and other dependencies. Miniconda and Anaconda are two common options for acquiring conda and managing conda environments. CMEC driver can be run in the `base` environment of either of these distributions with Python 3.

# Setup

## Register conda environment variables
If you want to run modules that activate conda environments, you will need to do a one-time setup to register your conda installation with cmec-driver. Your installation details are turned into environment variables at runtime that modules can then use. The basic setup command looks like this:

`python cmec-driver.py setup -conda_source <path to conda source file> -env_root <path to conda env directory>`

Both `-conda_source` and `-env_root` need to be set to work. This command will overwrite the `conda_source` and `conda_env_root` parameters in your CMEC library each time it is run.

The `conda_source` flag takes the executable that is used in a "source" command to activate conda on your system. In a typical Miniconda installation, the path to this file looks like miniconda3/etc/profile.d/conda.sh. It may be different in an institutional conda installation. 

The `env_root` flag takes the folder that your CMEC environments will be located in. For example, in a Miniconda installation this is miniconda3/envs/ by default.  

This is an example of the full command for a Miniconda installation:

`python cmec-driver.py setup -conda_source ~/miniconda3/etc/profile.d/conda.sh -env_root ~/miniconda3/envs`

To **remove** these variables from your CMEC library, use the following command:

`python cmec-driver.py setup -clear_conda`

## Create conda environments
Many CMEC modules activate a specific conda environment at runtime. Follow the instructions provided with the module to create the required environments.

## Data Directories

CMEC driver requires, at a minimum, one input and one output directory. Modules that require observational/control data need two input directories. To get started, create a "model", "obs", and "output" directory under cmec-driver.  
`mkdir model`  
`mkdir obs`  
`mkdir output`  

When running cmec-driver, move model/test files into the "model" directory and observational/control data to the "obs" directory. The output directory will be populated with results from cmec-driver. 

Any name can be used for the input and output directories. One alternative is to use "control" and "test" instead of "obs" and "model". CMEC driver only requires that the obs folder follows the `-obs` flag in the cmec-driver command and that the model and output directories are the first two positional arguments:
`python cmec-driver.py run -obs <obs folder> <model folder> <output folder> Module/Config`  

