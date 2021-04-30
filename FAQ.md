# Frequently Asked Questions
[How can I remove problematic data stretches from the analysis?](#how-can-i-remove-problematic-data-stretches-from-the-analysis)

[How can I show another variable in the eventGui?](#how-can-i-show-another-variable-in-the-event-gui)

[How do I add a new variable to the analysis?](#how-do-i-add-a-new-variable-to-the-analysis)


***

### How can I remove problematic data stretches from the analysis?

1. Turn on `show_individual_trajectory_data: 1` flag in plotSettings.txt and run `plotResults`
2. Find the one (or few) individual data stretches that cause these spikes in the mean and set a data tooltip on each one. The data tooltip provides info about where that stretch of data is coming from, i.e. the trial number, start time and end time of the stretch. Note these down
3. Use the `eventGui` to look at the problematic trial(s) and mark the problems
* Ideally, visualize the variable that is actually problematic by adding it in `eventGuiSettings.txt`
* To do that, you can make a copy `eventGuiSettings_tmp.txt`, so you won't have to worry about modifying the normal one
* In `eventGuiSettings_tmp.txt`, delete some of the trajectories you don't need to see, e.g. the line `data, marker:LHEE_z, ... `, since you don't want to see the left heel marker    
* Add line(s) with the data you do want to see, e.g. `data, forceplate:copx, copx, 1, 0, 0.9098, 0.1020, 0.2941, 2` to see the CoP_x trajectory
* Run the eventGui with the modified settings file by calling `eventGui('settings', 'eventGuiSettings_tmp.txt')`
* Go to the problematic trial and verify the issue, i.e. find the problematic location in the data
* Set a manual ignore marker by clicking "Add Ignore Marker" in the GUI, then clicking on the problematic trajectory at the time that you want to remove from analysis. An orange circle marker should appear, and the stretch around it should become un-shaded, which means it won't be analyzed.    
* Repeat this until all the bad parts are excluded from the analysis
4. Re-run the analysis, starting with `processStretchVariables`
*** 

### How can I show another variable in the eventGui?
Open the eventGui.txt settings file, or make a separate settings file with a different name, e.g. eventGui_tmp.txt. The settings file has a master table `figures`, with each line specifying where to find the information for one data figure that will show up in the eventGui. The first entry names the table holding figure information like position on screen and title, the second entry names the table holding data information. Go to the data information for one of the figures in your settings file.

Figure data tables have two types of entries, trajectory data and events, specified by the first entry in the line, either `data` or `event`. The second entry in the line specifies what to show. For trajectory data, you will enter the name of the variable here. If you want to plot one component of a composite variable, e.g. the x-direction of the LASI marker, you need to enter the name of the composite variable and the column label for the component you want to show, separated by a colon, e.g. `marker:LASI_x`. If you want to plot an elementary variable, just enter the name of the variable, e.g. `elementary:belt_speed_left_trajectory` for the speed of the left treadmill belt. The variable names need to match the info in the column 1 of the `availableVariables` array ...availableVariables.mat file for each trial, stored in the analysis folder. The name of the column needs to match the entry in the label data associated with this variable, stored along with the variable data in the data file. Column 6 of `availableVariables` gives the name of the data file, and column 4 gives the variable in that data file holding the labels, preceded by an underscore. For elementary variables, this entry in column 4 is the label itself, not preceded by an underscore.


***
### How do I add a new variable to the analysis?

This applies to variables that can be calculated from the existing data, e.g. the extrapolated center of mass (XCoM), which is calculated from the center of mass position and velocity, and the stance foot position. 
* Such variables are calculated in the `WalkingDataCustodian` during the `processStretchVariables` step. 
* This step transforms data from the usual *trials* to *stretches*.
  - *trial* is the unit of data during the collection by QTM and labview, and during pre-processing
  - trials usually have a fixed duration, e.g. two minutes of steady state walking
  - trials contain both interesting data, e.g. after a stimulus, and irrelevant data, e.g. wash-out periods between stimuli
  - *stretch* is the unit of data that will be analyzed
  - a stretch of data is usually delimited by gait events, e.g. one (or several) gait cycles from heel-strike to heel-strike
* The gait events are determined in `findStepEvents`
* Those events that delimit a *stretch* of data for further analysis are identified during `determineStretchesToAnalyze`
* `processStretchVariables` 
  - iterates through the available *trials*
  - loads the data
  - cuts out the *stretches*
  - calculates dependent variables and
  - saves the stretches of data from all trials in a single file in the `results` folder.





% to add a new variable, you need to do the following things:
%
% 1. Provide information about all variables this new one depends upon. Go to the determineVariables function and add a
% new conditional statement "if this.isVariableToAnalyze('<your new variable name>') ... end". Within the
% statement, add the basic variables and stretch variables that the new variable depends upon by calling addBasicVariable 
% and addStretchVariable. The order matters here, make sure for each variable, all dependencies have already been added, 
% i.e. don't call "this.addBasicVariable('lheel_y')" before "this.addBasicVariable('marker_trajectories')", because 
% lheel_y depends upon the marker_trajectories.
%
% 2. If you added a new basic variable, but is not already available, i.e. one of the outputs of the
% preprocess scripts, you need to specify how to calculate it. Go to prepareBasicVariables and add a new conditional
% statement "if strcmp(variable_name, '<your new variable name>')". Within the statement, calculate your new
% variable, then add it to the variable_data. Also add the corresponding time vector to the time_data.
%
% 3. If the variable you want to add is a stretch variable, you need to specify how to calculate it. Go to 
% calculateStretchVariables and add a new conditional statement "if strcmp(variable_name, '<your new variable name>')".
% Within the statement, calculate the value of your new variable for a single stretch, depending upon
% this_stretch_start_time and this_stretch_end_time. Assign that value to the variable "stretch_data".


