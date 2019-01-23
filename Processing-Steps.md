# deprecated

`importAscii`
    scans for any .csv or .tsv and attempts to import the contained data. Will store different 
    data types in different files, e.g. marker, forcplate, emg, labview. Output is stored in folders 'raw' and 'processed'.

`saveSubjectInfoToFile`
    attempts to pull information from ../subjects.csv. Also extracts information from the files found in the current folder. All information is stored in subjectInfo.mat.

`preprocessRawData`
* takes forceplate data from either the labview data or the analog forceplate data if available. Data is filtered and transformed into the A_cw frame.
* applies a sequence of filter and rectification to the EMG data
* transforms marker data to belt space if applicable
Data is read from the 'raw' folder, outputs are stored in the 'processed' folder.

`createModel`
* extracts a reference configuration from the file specified in the beginning of the script.
* calculates joint centers, segment center of mass positions and inertia tensors.
* creates a kinematic tree object based on this information.
* everything is saved to subjectModel.mat

`calculateKinematicTrajectories` - Calculates the trajectories of the joint centers of rotation and segment centers of mass. Results are saved as kinematicTrajectories.mat for each trial.

`findStepEvents` - Finds the heelstrike and push-off events by locating peaks.

`eventGui`

`determineStretchesToAnalyze` (was: `findRelevantDataStretches`)

`processStretchVariables` - was "analyzeData", extracts data for each relevant stretch and calculates some depending variables

`findEmgNormalization` - optional, finds the reference values to normalize EMG for this session

`processStimulusResponse` - calculates the stimulus response as difference from the expected foot placement based on the state of the CoM at mid-stance

`processAnalysisVariables` - calculates responseData and analysisData

`processGroupInformation` - reads group information for each subject and leg from settings file and adds it to results files

`collectPopulationResults` - loads data from all subjects in the study and puts them together in one big pile

`exportResults` - puts the data together in a .csv, to import in R or other statistical software

`plotResults` - call from session or study folder

