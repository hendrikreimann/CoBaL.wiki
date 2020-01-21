# Import data
1. importProtocolData
2. importLabviewData
3. [importQTM](https://github.com/hendrikreimann/CoBaL/wiki/importQTM)
4. saveSubjectInfoToFile
## 
# Preprocess
1. preprocessEmgData
2. preprocessForceplateData
3. preprocessMarkerData

# Inverse Kinematics
See [Inverse-Kinematics-using-OpenSim](https://github.com/hendrikreimann/CoBaL/wiki/Inverse-Kinematics-using-OpenSim). This step is optional.

# Determine and groom events
1. findStepEvents
2. determineStretchesToAnalyze
3. eventGui

# Analysis and visualization
1. processEmgNormalization (optional)
2. processStretchVariables
3. processResponseVariables
4. processStimulusResponse (optional, requires inverse kinematics)
5. processAnalysisVariables
6. plotResults

# Data export
These are run from the study folder.
1. collectPopulationResults
2. exportResultsDiscrete

[deprecated] exportResults

# Currently not working, but should be fixed
calculateCohortStatistics