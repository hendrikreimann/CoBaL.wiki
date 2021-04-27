Use `eventGui` to visually check automatically detected events, and manually correct them if desired.

* The eventGui consists of one control figure and a variable number of data figures. 
* The setup of the data figures is determined in a settings file.
  - The settings file `eventGuiSettings.txt` will be loaded by default. 
  - To use a different settings file, pass the filename with path as a name-value pair when calling eventGui from the MATLAB command line, e.g. `eventGui('settings', '../mySettingsFile.txt').
* Interaction is partially via [buttons](#button-controls) in the control figure and partially via [keyboard](#keyboard-controls). 
* The next/last trial commands will cycle through trials and trial types in default order. 
  - Calibration trials are excluded
  - To start at a particular trial, specify the trial type and/or trial number as a name-value pair when starting the GUI from the MATLAB command line, e.g. `eventGui('type', 'stimulus', 'trial', 15)`.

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