Use `eventGui` to visually check automatically detected events, and manually correct them if desired.

* The eventGui consists of one control figure and a variable number of data figures. 
* The setup of the data figures is determined in a settings file.
  - The [settings file](#settings-files) `eventGuiSettings.txt` will be loaded by default. 
  - To use a different settings file, pass the filename with path as a name-value pair when calling eventGui from the MATLAB command line, e.g. `eventGui('settings', '../mySettingsFile.txt').
* Interaction is partially via [buttons](#button-controls) in the control figure and partially via [keyboard](#keyboard-controls). 
* The next/last trial commands will cycle through trials and trial types in default order. 
  - Calibration trials are excluded
  - To start at a particular trial, specify the trial type and/or trial number as a name-value pair when starting the GUI from the MATLAB command line, e.g. `eventGui('type', 'stimulus', 'trial', 15)`.
* Click on an event in any data figure to select that event. 
  - The event will be marked with an orange circle and a vertical line. 
  - You can now move that event using [keyboard](#keyboard-controls)

## Keyboard controls
Keyboard controls only work when the focus is on either a data figure, or the control figure, but not any sub-element of the control figure.
* `w` - zoom in
* `x` - zoom out
* `q` - move view backward in time
* `e` - move view forward in time
* `a` - select last event
* `d` - select next event
* `z` - move selected event backward in time (`shift-z` for larger step)
* `c` - move selected event forward in time (`shift-c` for larger step)
* `s` - center view on selected event
* `r` - load previous trial
* `t` - load next trial

## Button controls
* Figure Control: buttons in this area currently don't work as intended
  - `Toggle Legends` toggles legends on and off for all data figures
* Events Control
  - `Find Events` calls the function that finds events, depending on the `study_type` setting in the study settings file. By default, this is `findStepEvents`, for study type `MS` this is `findEvents_MS`. After finding the events, it calls `determineStretchesToAnalyze`. Both functions are run for the currently active trial only.
  - `Save Events` saves the events after manually modifying them via [keyboard](#keyboard-controls). Events are stored in an `...events.mat` file in the `analysis` folder.
  - `Lock Add` locks the currently active Add-button in the row below
  - `Add \<event\>' - when pressing any of these buttons, the cursor will turn into a cross-hair. Click anywhere on the axes in a data figure with the cross-hair to add an event of the selected type. The timestamp of the event will correspond to the time of the point closest to the mouse click on any data curve.
  - `Add Ignore Marker` - when pressing this button, the cursor will turn into a cross-hair. Click anywhere on the axes in a data figure with the cross-hair to add an ignore marker. Ignore markers are visualized as red circles. Any stretch containing an ignore marker will be excluded from further analysis. TODO: ignore markers are currently not showing up at all.
  - `Find Stretches` calls determineStretchesToAnalyze for the currently selected trial.
  - `Auto-Find Stretches` - when this is toggled, adding or deleting an event will automatically update the stretches to analyze by calling determineStretchesToAnalyze.

* Files: provides information about the currently loaded file type and trial number
  - `Next Trial` will load the next trial of the current type, or switch to the next type if the current trial is the last one of the current type.
  - `Previous Trial` will load the previous trial of the current type, or switch to the previous type if the current trial is the first one of the current type.
  - `Quit` will close all figures in the eventGui.

* Selection: displays the time stamp of the currently selected event
  - `update` will update set time stamp of the currently selected event to the value in the box.

## Settings Files


