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
A settings file consists of three parts.
* A master table `figures` with one line for each figure that will be shown in the GUI, besides the control figure
* A block of tables specifying the layout settings for each data figure
* A block of tables specifying the variables and events to be shown in each data figure

Example settings file can be found in CoBaL/resources/examples.

The **master table** `figures` has one row for each figure, and two columns, `info` and `data`. For each row, the info column holds the name of the layout info table for each figure and the data column holds the name of the data table for one figure. The names refer to tables in the settings file.

A layout info table specifies the title, origin and extensions of the figure on the part of the screen not taken up by the controller figure, in normalized units. The first entry in each row is the name of the property being set in this row, the second entry is the value, e.g. `title, right foot marker heel`, `origin_horizontal, 0`.

A figure data table has one row for each variable or event in the figure. 
* The first entry specifies whether this is a `data` or an `event` row. 
* The second entry in the line specifies what to show
  - If you want to plot one component of a composite variable, e.g. the x-direction of the LASI marker, you need to enter the name of the composite variable and the column label for the component you want to show, separated by a colon, e.g. `marker:LASI_x`. 
  - If you want to plot an elementary variable, e.g. the speed of the left treadmill belt, you need to enter the keyword `elementary` and the name of the variable, separated by a colon, e.g. `elementary:belt_speed_left_trajectory`. 
  - The variable names need to match the info in the column 1 of the `availableVariables` array ...availableVariables.mat file for each trial, stored in the analysis folder. 
  - The name of the column needs to match the entry in the label data associated with this variable, stored along with the variable data in the data file. 
  - Column 6 of `availableVariables` gives the name of the data file, and column 4 gives the variable in that data file holding the labels, preceded by an underscore. For elementary variables, this entry in column 4 is the label itself, not preceded by an underscore.

