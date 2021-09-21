[Pennsieve](https://docs.pennsieve.io) is a secure, cloud-based data hosting and viewing platform. It is well-equipped for displaying multi-channel iEEG timeseries data and data annotations, and is particularly useful for data sharing and collecting new annotations. The RNS processing toolbox has pipelines to upload/download RNS data and to upload/download annotations.  

## First Time Set Up- Pennsieve account + Pennsieve agent
1. Create a [Pennsieve account](https://app.pennsieve.io) online if you don't have one already
2. Install the latest release of the [Pennseive agent](https://docs.pennsieve.io/docs/the-pennsieve-agent). The agent is a command line interface that helps connect your online account to your local computer. 
3. Configure the Pennsieve agent, following the [steps outlined here](https://developer.blackfynn.io/agent/agent_tutorial.html) (NOTE: This tutorial is from blackfynn, the precursor to Pennseive. Anywhere you see "blackfynn_agent", replace it with "pennsieve")

## Upload RNS data to Pennsieve
The 'pennsieve_pipeline.py` script will upload any new raw timeseries data found in the RNS_RAW_DATA directory (see [[Project Setup|Project Setup]]) to Pennseive

1. activate the rns environment on your commandline `conda activate rns_processing_toolbox`
2. cd into RNS_processing_toolbox/rns_py_tools 
3. Run the script: `python pennsieve_pipeline.py`


## Pennsieve Organizational Details

* As of June 2021, a dataset append function was not available on the Pennsieve platform. Thus, patient data will be uploaded to monthly folders, named as HUP123_2020_01, HUP123_2020_02, ... etc. 

* All times will be uploaded as UTC (Coordinated Universal Time). This is important as ordering of events is preserved through daylight savings time or during travel among different time zones. 

* The .dat format provided by NeuroPace does not need to be modified, and a .lay file will accompany the .dat uploads for each monthly folder. 

* More documentation on the Pennsieve python library can be found [here](https://developer.blackfynn.io/python/latest/index.html)

