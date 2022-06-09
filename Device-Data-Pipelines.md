A typical workflow will include loading in the configuration file then accessing patient data. Other common analysis tasks may include visualizing distinct events, and filtering for events that include particular features (such as stimulation artifacts). A brief demonstration for each of these workflow steps continues below. 

### Analysis Pipeline Setup

```
addpath(genpath('matlab_tools'))              # add path to matlab tools (alternatively, add to your user path
rns_config= jsondecode(fileread('config.JSON'));  # read in the configuration file
```

### Accessing Patient Data
```
# Load all relevant patient information
ptID = 'ID1234';
[ecogT, ecogD, stims, histT, pdms] = loadRNSptData(ptID, rns_config)

# Alternatively, use the ptPth function to easily load RNS data:
ecogT = readtable(ptPth(ptID, config, 'ecog catalog')); # Table linking events to data index
ecogD = matfile(ptPth(ptID, config, 'device data'));    # Contains AllData and EvntIdx matrix
stimD = load(ptPth(ptID, config, 'device stim'));
```

### Stimulation Detection
- Run the **rns_matlab_tools/stim_detection_pipeline.m** to collect stimulation detections for each patient. Note, once this pipeline is run, a Device_Stim.mat file will be stored in the patient's root folder for future access.
### Visualization Tools
Pass any scalar, vector, or matrix of data indices into the ```vis_event.m``` function. Each event including the indices will be shown. Press any key to iterate through all events.  

```
# Example 1: show all events containing stimulations
vis_event(AllData, ecogT, StimStartStopIndex)

# Example 2: Show the third ECoG event
vis_event(allData, ecogT, ecogT.EventStartIdx(3)
```

### Filter Events that Contain _____

Use the `filterWindows.m` function with two matrices containing the start/stop indices for two window sets respectively. The function will return the indices of windows in set 1 that completely contain windows in set 2 and that completely exclude windows in set 2.

```
% Example:
% Retrieve indices of all scheduled events that include or exclude
% stimulation windows. Filter windows takes two sets of windows (or a set
% of windows and a vector of points), and returns indices of the first
% window set that include and exclude the windows or points in the second
% set.

% Get start and stop indices of all secheduled events
i_sched = find(strcmp(ecogT.ECoGTrigger, 'Scheduled'));
evntIdx= ecogT{i_sched, {'EventStartIdx', 'EventEndIdx'}};

[incl, excl] = filterWindows(evntIdx, StimStartStopIndex); 

% Visualize all scheduled events that do not contain stimulation
vis_event(AllData, ecogT, evntIdx(excl))
