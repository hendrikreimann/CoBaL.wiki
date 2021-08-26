To process the inverse kinematics, i.e. the angles describing angular motions of the joints relative to a reference configuration, we use OpenSim. Before processing, you have to [install OpenSim](https://simtk.org/frs/index.php?group_id=91) and [set up the Matlab integration](https://simtk-confluence.stanford.edu/display/OpenSim/Scripting+with+Matlab).

After importing and pre-processing the data,
1. `exportToOpensim` — this generates a folder names "opensim" and several sub-folders in the session folder, saves the marker and forceplate data in OpenSim format (.trc and .mot), and creates a setup file for the subject-specific model.
2. `scaleModelInOpensim` — this generates the subject-specific model and saves it as <sessionFolder>/opensim/[date]_[subjectID].osim. Open and inspect this model in the OpenSim GUI to make sure everything went well.
3. `processInverseKinematicsInOpensim` — **this can take hours or even days**, depending on your machine's CPU. Results are saved in .mot format in opensim/inverseKinematics
4. `processBodyKinematicsInOpensim` — **this can take hours or even days**. Calculates the CoM position of each body segment and the whole body. Results are saved in .sto format in opensim/bodyKinematics
5. `importFromOpensim` — gets the data back into Matlab format. Data will be saved in processed/..._inverseKinematics.mat

Setting up MATLAB integration on Windows:
1. Unzip the Resources folder in your OpenSim installation
2. In MATLAB, change your working directory to .../Resources/Code/Matlab
3. Run configureOpenSim.m
4. Add the Opensim bin folder to your Windows path
* Open the Environment Variables dialog in Windows (search "Environment" in the start menu)
* Select the "Path" variable and click "Edit"
* Click "New"
* Type or browse to the "bin" folder in your OpenSim installation directory and click "Select"
5. Restart MATLAB
6. Run org.opensim.modeling.opensimCommon.GetVersion() from the MATLAB command line to verify that installation was successful
