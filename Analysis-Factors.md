The unit of data analysis is a *stretch* of data. This refers to a stretch of time within the trial. Stretches start and end at certain times, e.g. at gait events. Details depend on the experimental paradigm. Each stretch of data is associated with experimental factors. A factor is something that depends either on some experimental manipulation, e.g. the direction of a stimulus, or on the subject, e.g. gender. Values of a factor are called *levels*. The function `determineStrechesToAnalyse` will go through the trial data and the identified events and determine stretches and the levels of different factors associated with each stretch of data. For each trial, `determineStretchesToAnalyse` creates a `...relevantDataStretches.mat` file.

Each stretch is defined by a list of stretch times, where the first and last entry are the start and end times of the stretch and the intermediate entries are the starts of different *bands* of data within the stretch. A band is a sub-division in the longer stretch of data, e.g. where a stretch of data is one gait cycle consisting of two bands, defined by the steps within the gait cycle, separated by a heel-strike. This information is stored in `stretch_times`, which is an NxB double array, where N is the number of stretches and B the number of bands per stretch.

The condition information associated with the data stretches is stored in `conditions_trial`. This is a struct with one entry for each factor. Each entry is a Nx1 cell array with one entry per stretch holding a label that identifies the stretch, e.g. TRIGGER_LEFT as a level of the TRIGGER_FOOT factor. For each experimental paradigm, code has to be included in `determineStretchesToAnalyze` to provide the stretch times and factor levels.

### Conditions
The `conditions` entry in the `studySettings.txt` determines which factors are relevant for the analysis in this study. This block is a table with four columns. Each row is one factor. The first column is the factor label. The second column is the name of the list holding the levels in the `conditions_trial` struct. The third column is the label of the control level for this factor, or "&#126;" if this factor does not have a control condition. The fourth column is the label of the level for this factor that will be used in the EMG normalization, or "&#126;" if this factor is irrelevant for EMG normalization.

### Trial Types
Each trial is associated with a trial `type`. The trial type can indicate the level of an experimental factor in some cases. In other cases it indicates whether to analyze this trial at all or not, e.g. data from trials of type "adaptation" will usually be saved, but not analyzed. Different trials of the same type are numbered. The combination of trial type and trial number uniquely identifies a trial.

Excluding trials: `trials_to_exclude` is an entry in the `subjectSettings.txt` given as a table with one column for trial_type and one column for trial_number. Each row of the table specifies one unique trial that will be completely excluded from the analysis. This happens during `saveSubjectDataToFile`, which parses the available trials and compiles a list of available trial type and trial number combinations for further analysis. Any unique combination specified in `trials_to_exclude` will be dropped from this list before saving. Any future analysis refers to this list and will automatically not process the dropped trials. Use case: when finding a severe problem with a trial that cannot be fixed, e.g. both ASIS markers dropped during the trial, it should be excluded. Add it to the `trials_to_exclude` table, then run `saveSubjectDataToFile`.

### Plotting

* `condition_to_compare` ...

* `conditions_to_ignore` is an entry in the `plotSettings.txt`, given as a list of conditions that will be ...

* `levels_to_remove` ...

