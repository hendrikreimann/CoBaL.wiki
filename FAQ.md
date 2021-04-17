# Frequently Asked Questions
[How can I remove problematic data stretches from the analysis?](#how-can-i-remove-problematic-data-stretches-from-the-analysis)

***

## How can I remove problematic data stretches from the analysis?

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
