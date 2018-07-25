To process the inverse kinematics, i.e. the angles describing angular motions of the joints relative to a reference configuration, we use OpenSim. Before processing, you have to [install OpenSim](https://simtk.org/frs/index.php?group_id=91) and [set up the Matlab integration](https://simtk-confluence.stanford.edu/display/OpenSim/Scripting+with+Matlab).

After importing and pre-processing the data,
1. In Matlab, run exportToOpensim.m -- this generates a folder names "opensim" and several sub-folders in the session folder, saves the marker and forceplate data in OpenSim format (.trc and .mot), and creates a setup file for the subject-specific model.
2. Create the subject-specific model
   * Open the base model in the OpenSim GUI, located in <CoBaL>/resources/opensim/CoBaLWalker50.osim
   * In the Scale Model-tool, load the subject-specific file [session folder]/opensim/[date]_[subjectID]_setupScale.xml
   * Run the Scaler and verify visually that everything looks ok
   * Save the model as <session folder>/opensim/[date]_[subjectID].osim
3. In Matlab, run processInverseKinematicsInOpensim.m -- **this can take hours or even days**, depending on your machine's CPU. Results are saved in .mot format in opensim/inverseKinematics
4. Run importFromOpensim.m to get the data back into Matlab format. Data will be saved in processed/..._inverseKinematics.mat
