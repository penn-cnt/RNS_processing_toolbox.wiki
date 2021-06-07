### <**UNDER CONSTRUCTION**>

[Pennsieve](https://docs.pennsieve.io) is a cloud-based data hosting and viewing platform. It is well-equipped for displaying multi-channel iEEG timeseries data and data annotations, and is particularly useful for data sharing and collecting new annotations. 

Data can be uploaded and downloaded from Pennsieve using the Pennsieve API and Python Package. Before you can use the Pennsieve toolkit, you will need to create a Pennsieve account and register a Pennsieve profile on your local machine. <TODO: add links>

If you are uploading any data, you will also need to install the "Pennseive agent": <link here>

Now, you can upload patient files to a Blackfynn project using the 'pennsieve_pipeline.py` script. 

1. activate the rns environment on your commandline `conda activate rns_processing_toolbox`
2. cd into RNS_processing_toolbox/rns_py_tools 
3. Run the script: `python pennsieve_pipeline.py`


## Pennsieve Organizational Details

As of June 2021, a dataset append function was not available on the Pennsieve platform. Thus, patient data will be uploaded to monthly folders, named as HUP123_2020_01, HUP123_2020_02, ... etc. 

The .dat format provided by NeuroPace does not need to be modified, and a .lay file will accompany the .dat uploads for each monthly folder. 

