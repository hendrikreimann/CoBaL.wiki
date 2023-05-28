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

# 2. Find relevant events and determine levels of experimental conditions
At this stage, we extracting information about the data that is actually relevant for the analysis. We first determine events, like heel-strikes, push-offs and stimulus triggers, and use this information to define the stretches that we will extract and analyze. Information is still stored in a single file for each trial, located in the analysis folder.
1. findStepEvents
2. determineStretchesToAnalyze
3. eventGui

# 3. Analysis and visualization
Here we start extracting data based on the events determined during the last block. The EMG normalization still works on trials and stores data in individual files for each trial in the processed folder. All other steps store data in single files for the whole session in the results folder. For perturbation experiments, this file is created by processStretchVariables and then edited by the subsequent steps. Which scripts are needed at this stage depends on the paradigm.

## Perturbation experiments 
1. processEmgNormalization (optional)
2. processStretchVariables
3. processStimulusResponse (optional, requires inverse kinematics and a stimulus-response paradigm)
4. processAnalysisVariables
5. plotResults

## Linear Model Analysis
1. extractSelfPacingData
2. processStretchVariables
3. processAnalysisVariables
4. extractLinearModelVariables
5. processLinearModels
6. plotLinearModelResults

For group analysis
1. collectLinearModelGroupResults
2. plotLinearModelGroupResults
3. exportLinearModelGroupResults

# 4. Data export
These are run from the study folder.
1. collectPopulationResults
2. exportResultsDiscrete

# Currently not working, but should be fixed
calculateCohortStatistics