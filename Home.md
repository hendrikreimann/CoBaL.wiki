README for the CoBaL walking code

# General Workflow
Data is stored in files, either .csv/.tsv for ascii data or .mat for matlab. Each script 
loads data from previous processing steps and saves output in new files. There is a 
certain order in which scripts should be called.

# File/folder naming convention
The code expects a certain file and folder structure and may fail if that is not met.

## Folders
* Make one folder for each subject. Use the subject code as name. Example: XYZ
* Within the subject folder, make folders for the ascii data, name them by `type`. Example: qtm and labview. This is all that is necessary for UD CoBaL data.

## Files
File names contain relevant information separated by underscores. The order is 
1. date,
2. subject ID, 
3. trial type, 
4. trial number, 
5. data type (optional), 
e.g. 20160324_JXG_walking_002_labviewData.
The date convention YYYYMMDD, but that is not assumed or enforced in the code. 
The subject ID and trial types can be any textual strings.
The trial number is a number string with at least three digits.
The data type is a description of what kind of data the file holds, e.g. markers, devices, labviewData.
There are also summary files, containing data from many trials. These drop the trial type 
and number, e.g. 20160518_HR_resultsMarker.mat.

# Processing
All scripts are called from the subject folder. Most functions will process all available files by default. To process only specific files, you can pass name-value pairs to the function giving a list of the condition and/or trial numbers you want to process. Example `findRelevantDataStretches('condition', {'baseline', 'post'}, 'trials', {1:5, [1 3 4]})`

# Order of processing is

## Import and pre-processing
1. importAscii or importQTM (UD CoBaL)
2. saveSubjectInfoToFile
3. preprocessRawData
4. createModel

## Determine and groom events
1. findStepEvents
2. findRelevantDataStretches
3. stepEventGui

## Kinematics and Dynamics
This is optional and should only be run if the results are actually needed. Could also be run more time-effectively through Visual 3D.
1. calculateKinematicTrajectories (run before findStepEvents if analyzing arm and/or leg swing)
2. optimizeKinematicTrajectories (run after stepEventGui)
3. calculateDynamicMatrices
4. inverseDynamics
5. calculateGroundReactionWrenches

## EMG normalization
findEmgNormalization [optional]

## Analysis and visualization
1. processStretchVariables
2. processAnalysisVariables
3. processGroupInformation
4. plotResults