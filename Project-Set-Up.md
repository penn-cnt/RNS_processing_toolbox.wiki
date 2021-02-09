## System Requirements
* anaconda >= 3.0
* Python >= 3.5
* Matlab >= 2018a

## Running the toolbox

1. Download or clone the toolbox in a command window: ```clone git@github.com:b-schd/RNS_processing_toolbox.git```  
2. Create a new conda environment using the environment.yml file: ```conda env create -f environment.yml```  
3. Activate the new conda environment ```conda activate rns_toolbox_env```

## Preparing config.json

Before running any toolbox pipelines, you must fill out the config.JSON file with path and subject directory information as follows:
* paths:
   * RNS_RAW_Folder: absolute path to the folder housing all the raw RNS system Data downloaded from NeuroPace.
   * RNS_DATA_Folder: absolute path to folder that will hold the parsed patient data files. 
* institution: institution name as used in the NeuroPace folder names (eg. UPenn)
* patients: 
   * ID: internal ID 
   * PDMS_ID: NeuroPace-assigned PDMS ID number
   * Initials: Initials used in NeuroPace file names
   * bf_dataset (optional): If using Blackfynn integration, Blackfynn dataset ID
   * bf_package (optional): If using Blackfynn integration, Blackfynn package ID

## Parsing the NeuroPace data for analysis

Before using this toolbox, patient data downloaded from NeuroPace must be repackaged into a format that allows for easy manipulation in a matlab or python environment. Repackaged data will be located in the RNS_DATA_folder specified in config.JASON. If this is your first time running the toolbox, or if you need to update the data files, follow the parsing steps below. 

1. All patient data downloaded from NeuroPace should be placed in the folder specified by "RNS_RAW_Folder" in the config.JASON file. The NeuroPace folder for each patient should contain an ECoG_Catalog.csv file, a Histograms folder containing hourly and daily event counts, an EpisodeDurations folder containing .csv files detailing episode durations, and a Data folder containing the recorded device files (.dat). 
2. run ```python process_raw.py```

