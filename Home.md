README for the CoBaL walking code

# General Workflow
Data is stored in files, either .csv/.tsv for ascii data or .mat for matlab. Each script 
loads data from previous processing steps and saves output in new files. There is a 
certain order in which scripts should be called.

# File/folder naming convention
The code expects a certain file and folder structure and may fail if that is not met.

## Folders
There are three levels of folders: study, subject and session folders. In one-off paradigms, the subject and session folders will be identical. In multi-session paradigms, there will be multiple session folders in one subject folder. An example folder structure is
* Vision
  * Subject001
    * Day1
    * Day2
    * Day3
  * Subject002
    * Day1
    * Day2
  * Subject002
    * Day1
    * Day2

The rules are as follows:
1. Make one folder for each subject. The name of the folder has to be identical to the subject code that you used in the naming convention (see below). In the example above, the subject folders are named "Subject00X". In the example below, your subject folder would be named "JXG".
* Within the subject folder, make folders for the data that you will import. Name them by `type`. Possible types are: qtm, labview, marker, marker, devices. 

## Data Files
File names contain relevant information separated by underscores. This structure is expected by the code and used to determine the contents of each file and internal tracking of the data flow during processing. You have to adhere to this format during your data collection in QTM by manually typing the name. QTM will automatically add the trial number. (make sure to include the last underscore before the trial number manually).

The convention is 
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

## Supplementary Files
There are several different files with supplementary information. Some of them have to be provided by the user, others are generated during processing. In general, the user files are .csv or .txt. Getting started with a new project, you should find copies of these files from other projects and then make necessary changes. These files are
 * subjects.csv - table with some info per subject. One file per study, in the study folder. _This info is not used at the moment, but the file is still expected to be present during some of the processing steps. Make sure that each subject you want to process is listed with the correct subject code._
 * studySettings.txt - settings for how to process the data. Lists things like filter cutoff frequencies, condition labels, variables to analyze, etc. One file per study, in the study folder.
 * plotSettings.txt - settings for how to plot the data, used in plotResults(). One file per study, in the study folder.
 * eventGuiSettings.txt - settings for the event gui. One file per study, in the study folder.
 * subjectSettings.txt - settings that are potentially different for each session. One file per session, in the session folder.

# Processing
All scripts are called from the session folder (with few exceptions). Most functions will process all available files by default. To process only specific files, you can pass name-value pairs to the function giving a list of the condition and/or trial numbers you want to process. Example `findStepEvents('condition', {'baseline', 'post'}, 'trials', {1:5, [1 3 4]})`

# Order of processing is

## Import and pre-processing
1. importQTM
2. saveSubjectInfoToFile
3. preprocessRawData
4. createModel (optional)

## Determine and groom events
1. findStepEvents
2. determineStretchesToAnalyze
3. eventGui

## Kinematics and Dynamics
This is optional and should only be run if the results are actually needed. We are currently in the process of moving these steps to OpenSim.
1. calculateKinematicTrajectories (run before findStepEvents if analyzing arm and/or leg swing)
2. optimizeKinematicTrajectories (run after stepEventGui)
3. calculateDynamicMatrices
4. inverseDynamics
5. calculateGroundReactionWrenches

## EMG normalization
findEmgNormalization (optional)

## Analysis and visualization
1. processStretchVariables
2. processAnalysisVariables
3. plotResults

## Data export
These are run from the study folder.
1. collectPopulationResults
2. exportResults

## Currently not working, but should be fixed
calculateCohortStatistics

