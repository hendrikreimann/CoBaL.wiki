# Frequently Asked Questions

[How do I install the CoBaL code?](#how-do-i-install-the-cobal-code)

[How do I fill markers in MATLAB?](#how-do-i-fill-markers-in-matlab)

[How can I remove problematic data stretches from the analysis?](#how-can-i-remove-problematic-data-stretches-from-the-analysis)

[How can I show another variable in the eventGui?](#how-can-i-show-another-variable-in-the-event-gui)

[How do I add a new variable to the analysis?](#how-do-i-add-a-new-variable-to-the-analysis)


***

### How do I install the CoBaL code?
1. Create a new repository in sourcetree. Use the "Clone from URL" option. For the source URL, go to github.com/hendrikreimann/cobal, click the green "code" button and copy the URL. Select a suitable location on your local hard disk for the repository. Ideally this should be the actual hard disk, not a cloud drive.
2. If the code you want is in a branch, check out that branch from the remote: Unfold the remote branches by clicking the triangle next to the remote in the sidebar, then double-click the branch you need.
3. In MATLAB, add the location of the newly installed CoBaL code to the path by clicking "Home --> Set Path", then "Add With Subfolders" and select the "code" subfolder of CoBaL.

Sometimes things might have gotten messed up. To create a clean slate, remove all instances of CoBaL code from your disk. Delete any CoBaL repository links you might have in Sourcetree. Remove all entries related to CoBaL code from the MATLAB path (Home --> Set Path). Now re-install following the steps above.

### How do I fill markers in MATLAB?

The only way to fill a marker is to reconstruct the marker trajectory for one complete trial based on three other markers that share a rigid body segment with the missing one. To do that, you need to add the required information to the subjectSettings.txt, in the form of a `marker_fill_table` entry. The `marker_fill_table` needs to have six columns, two to specify the trial type and number, one to specify the target marker that will be filled and three to specify the source markers that will be used for the rigid body fill. For example
> marker_fill_table_header: trial_type, trial_number, marker_to_fill, marker_source_1, marker_source_2, marker_source_3\
> marker_fill_table:\
> {\
> &nbsp;&nbsp;  walking, 9, RASI, LASI, LPSI, RPSI\
> &nbsp;&nbsp;  walking, 12, RASI, LASI, LPSI, RPSI\
> }
This will fill the RASI marker in two trials, walking_009 and walking_012, using a rigid body fill based on the LASI, LPSI and RPSI markers. The information in this table will be read and applied during `preprocessMarkerData`. 

Note: the algorithm will use the relation between the specified markers from the static reference trial specified in the subjectSettings.txt, so the static reference trial itself cannot be filled this way.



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
* Set a manual ignore marker by clicking "Add Problem Marker" in the GUI, then clicking on the problematic trajectory at the time that you want to remove from analysis. An orange circle marker should appear, and the stretch around it should become un-shaded, which means it won't be analyzed.    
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
  - stretches of data are further sub-divided into *bands*
  - bands are the unit of data that are time-normalized to a pre-set number of data points, usually 101
  - for gait data, a stretch might be the four gait cycles following a sensory perturbation, subdivided into eight bands, with each *band* representing one step, separated by heel-strikes
* The gait events are determined in `findStepEvents`
* Those events that delimit a *stretch* of data for further analysis are identified during `determineStretchesToAnalyze`
* `processStretchVariables` 
  - iterates through the available *trials*
  - loads the data
  - cuts out the *stretches*
  - calculates dependent variables and
  - saves the stretches of data from all trials in a single file in the `results` folder.
* Most of this functionality is implemented in the `WalkingDataCustodian` class
  - within this class, data on the *trial* level is referred to as "basic", data on the *stretch* level as "stretch"

To add a new variable `my_new_variable`, you need to do the following things in WalkingDataCustodian

1. Provide information about what data you need to calculate `my_new_variable`. 
  * Go to the `determineVariables` method of `WalkingDataCustodian`
  * Add a new conditional statement `if strcmp(this_variable_name, 'my_new_variable') ... end`
  * In this conditional statement, add all basic variables you need
    - use the `addBasicVariable` method of the `WalkingDataCustodian` object
    - the object is accessible via the `this` handle
    - any basic variable must be load-able via the `loadData` function
  * Add any other stretch variables that you might need to calculate `my_new_variable`
    - e.g., to calculate the margin of stability, we need the extrapolated center of mass
  * Add `my_new_variable` as a stretch variable
    - use the `addStretchVariable` method of the `WalkingDataCustodian` object
    - this lets the WalkingDataCustodian prepare containers that are currently empty, but will be filled with the stretch data later
  * The order matters here, make sure to add variables in order of dependency

2. Implement the calculation of your new variable
  * Go to the `calculateStretchVariables` method of `WalkingDataCustodian`
  * Within the two loops that iterate over the stretches and variables, there is a block of conditional statements for specific variables. 
  * Add a new conditional statement `if strcmp(this_variable_name, 'my_new_variable') ... end`
  * In this conditional statement, implement the calculation of `my_new_variable` for the current stretch
    - here you can access the basic variable data for that stretch using the `getTimeNormalizedData` method, 
    - e.g. `LANK_y = this.getTimeNormalizedData('marker:LANK_y', this_stretch_times);` will cut out the stretch of data in the "LANK_y" column of `marker_trajectories` specified by `this_stretch_times` and assign it to the variable `LANK_y`
    - the stretch data will generally either be time-normalized trajectories
      - e.g. 801 data points in a stretch of data
      - with 8 bands of 101 data points per band
      - adjacent bands share the data point at the border
    - or the stretch data will be discrete, i.e. a single number describing a gait parameter across a band
      - e.g. 8 data points in a stretch of data
      - with 8 bands of a 1 data point per band
    - Assign the result of the calculation to the variable `stretch_data` at the end of the conditional statement
    - The `WalkingDataCustodian` will then store the newly calculated stretch of `my_new_variable` in the appropriate location.

3. Add directions for your new variable
  Each variable comes with associated direction information
  * the direction information is a 2 x 1 cell array 
  * The first entry contains a label indicating what the *positive* direction of the variable represents, e.g. "forward" for `trunk_angle_ap`. 
  * The second entry contains a label indicating what the *negative* direction of the variable represents, e.g. "backward" for `trunk_angle_ap`. 

  To add directions for `my_new_variable`
  * Go to the `registerStretchVariableDirections` method of `WalkingDataCustodian`
  * Add a new conditional statement `if strcmp(this_variable_name, 'my_new_variable') ... end`
  * In this conditional statement, create a 2 x 1 cell array `stretch_directions_new`
  * Store labels describing the positive and negative direction of `my_new_variable` in the first and second element of `stretch_directions_new`
  * If your variable depends on other variables during calculation, check whether the direction information of these variables is as expected.
    - e.g., we assigned `stretch_directions_new = {'forward'; 'backward'}` for the variable `trunk_angle_ap`.
    - during the calculation of `trunk_angle_ap `, we used position data from the C7, LPSI and RPSI markers.
    - assigning "forward" as a positive label for `trunk_angle_ap` assumes that the positive direction of the y-component of each marker also corresponds to "forward"
    - test whether this assumption, and other similar assumptions are actually true, 
      - use conditional statements
      - throw an error if an assumption is violated
    - refer to the code for details on how to implement this
  * NOTE: the last step is not strictly necessary for the analysis to work. Rather, it is done for "data hygiene", to ensure that the data is well-documented and understandable at each point throughout the analysis, and to avoid mis-interpretation. If you are in a rush and decide to skip this step, please add a comment with a "TODO" tag that states that this is missing, e.g. `% TODO: check assumptions about directions`

4. To actually calculate your new variable for a data set, add the variable name to the `stretch_variables` entry of the `studySettings.txt`.