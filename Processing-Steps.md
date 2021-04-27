# 1. Process data on trial level
A trial is a period of data, usually determined by the labview protocol. At this stage, all data is processed on the trial level, with the results of each step stored as new files for each trial, identified by the ending.

## Import data
1. importProtocolData
2. importLabviewData
3. [importQTM](https://github.com/hendrikreimann/CoBaL/wiki/importQTM)
4. saveSubjectInfoToFile

## Preprocess
1. preprocessEmgData
2. preprocessForceplateData
3. preprocessMarkerData
4. calculateTimeDerivatives

## Inverse Kinematics
See [Inverse-Kinematics-using-OpenSim](https://github.com/hendrikreimann/CoBaL/wiki/Inverse-Kinematics-using-OpenSim). This step is optional.

## Self Pacing Analysis
Optional: extractSelfPacingData

# 2. Extract and process data based on relevant events
At this stage, we start extracting the data that is actually relevant for the analysis, and discard irrelevant data, e.g. during wash-out periods. From this point on, (almost) all results are stored in the analysis folder. 

## Determine and groom events
Here we determine events that are relevant for the analysis, like heel-strikes, push-offs and stimulus triggers, and use this information to mark the stretches that we will extract and analyze. Information is still stored in a single file for each trial, located in the analysis folder.
1. findStepEvents
2. determineStretchesToAnalyze
3. eventGui

## Analysis and visualization
Here we start extracting data based on the events determined during the last block. The EMG normalization still works on trials and stores data in individual files for each trial in the processed folder. All other steps store data in the analysis/...results.mat file. This file is created by processStretchVariables and edited by the subsequent steps. Which scripts are needed at this stage depends on the paradigm.
1. processEmgNormalization (optional)
2. processStretchVariables
4. processStimulusResponse (optional, requires inverse kinematics and a stimulus-response paradigm)
5. processAnalysisVariables
6. plotResults

## Data export
These are run from the study folder.
1. collectPopulationResults
2. exportResultsDiscrete

[deprecated] exportResults

# Currently not working, but should be fixed
calculateCohortStatistics