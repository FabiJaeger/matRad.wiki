On this page you can find an alphabetical list of all MATLAB functions, including a short description of their purpose, that are used for the execution of matRad.

#alphabetical list of all functions used in matRad

  MATLAB function							| Short description
 :----------------------------------------------------------------------|----------------------------------------
 [**matRad.m**](https://github.com/e0404/matRad/blob/master/matRad.m)	| This is the main script that is used to run matRad and call all required functions.
 [**matRadGUI.m**](https://github.com/e0404/matRad/blob/master/matRadGUI.m) | This function launches the GUI which can be used to execute the matRad-script.
 [**matRad_addMargin.m**](https://github.com/e0404/matRad/blob/master/matRad_addMargin.m)| Function to add a margin in x,y and z direction to the specified VOI
 [**matRad_bioObjFunc.m**](https://github.com/e0404/matRad/blob/master/matRad_bioObjFunc.m)| Function returns the objective function value and its gradient, with respect to the biological effect, for a given set of beam weights.
[**matRad_bioObjFuncRBExD.m**](https://github.com/e0404/matRad/blob/master/matRad_bioObjFuncRBExD.m)| Function returns the objective function value and its gradient, with respect to the biological effective dose, for a given set of beam weights.
 [**matRad_calcDVH.m**](https://github.com/e0404/matRad/blob/master/matRad_calcDVH.m)| Function to calculate the points of a DVH (dose-volume-histogram) for all given VOIs (volumes of interest). The results are displayed together with several dose parameters.
 [**matRad_calcLQParameter.m**](https://github.com/e0404/matRad/blob/master/matRad_calcLQParameter.m)| Function to calculate the &#945;- and &#946;-values at a certain depth in dependence on the tissue type and radiation mode.
 [**matRad_calcParticleDose.m**](https://github.com/e0404/matRad/blob/master/matRad_calcParticleDose.m)| Function creates the Dij-struct (containing the dose-influence-matrix) for the given patient and beam configuration when using protons or carbon ions.
 [**matRad_calcParticleDoseBixel.m**](https://github.com/e0404/matRad/blob/master/matRad_calcParticleDoseBixel.m)| Function calculates the dose deposition of a single bixel of a certain beam.
 [**matRad_calcPhotonDose.m**](https://github.com/e0404/matRad/blob/master/matRad_calcPhotonDose.m)| Function creates the Dij-struct (containing the dose-influence-matrix) for the given patient and beam configuration when using photons
 [**matRad_calcPhotonDoseBixel.m**](https://github.com/e0404/matRad/blob/master/matRad_calcPhotonDoseBixel.m)| Function calculates the dose deposition of a single ray of a certain beam. 
 [**matRad_calcRadGeoDists.m**](https://github.com/e0404/matRad/blob/master/matRad_calcRadGeoDists.m)| Function calculates the radiological depths and lateral distances.
 [**matRad_engelLeafSequencing.m**](https://github.com/e0404/matRad/blob/master/matRad_engelLeafSequencing.m)| Multileaf collimator leaf sequencing algorithm for intensity modulatedbeams with multiple static segments accroding to Engel et al. 2005 Discrete Applied Mathematics. 
[**matRad_fluenceOptimization.m**](https://github.com/e0404/matRad/blob/master/matRad_fluenceOptimization.m)| Function defines the objective function according to the chosen treatment options and starts the optimization (see matRad_optimize.m). Afterwards the results are stored in the matRadGUI struct.
 [**matRad_generateStf.m**](https://github.com/e0404/matRad/blob/master/matRad_generateStf.m)| Function uses the ct, cst, pln and machine-data to create the "steering file" (stf). The stf contains the information about the rays/dose spots covering the target volume.
 [**matRad_getIsoCenter.m**](https://github.com/e0404/matRad/blob/master/matRad_getIsoCenter.m)| Function reads out the coordinates of all target voxels and calculates the mean of the target voxel positions (= isocenter).
 [**matRad_mxCalcDose.m**](https://github.com/e0404/matRad/blob/master/matRad_mxCalcDose.m)| Function calculates the actual dose distribution resulting from a given set of beam weights.
 [**matRad_objFunc.m**](https://github.com/e0404/matRad/blob/master/matRad_objFunc.m)| Function returns the objective function value and it's gradient for a given set of beam weights.
 [**matRad_progress.m**](https://github.com/e0404/matRad/blob/master/matRad_progress.m)	| Function to print the progress of a loop into the command window.
 [**matRad_projectedLBFGS.m**](https://github.com/e0404/matRad/blob/master/matRad_projectedLBFGS.m)| Projected L-BFGS optimizer including a positivity constraints on the optimization variable.
 [**matRad_setOverlapPriorities.m**](https://github.com/e0404/matRad/blob/master/matRad_setOverlapPriorities.m)| Function takes overlap priorities into account. Each voxel will get an unambiguous assignment
 [**matRad_siddonRayTracer.m**](https://github.com/e0404/matRad/blob/master/matRad_siddonRayTracer.m)| Function calculates the radiological depths along a central ray.
 [**matRad_verifyGradient.m**](https://github.com/e0404/matRad/blob/master/matRad_verifyGradient.m)| Function to check analytically calculated gradients against finite differences.
 [**matRad_xiaLeafSequencing.m**](https://github.com/e0404/matRad/blob/master/matRad_xiaLeafSequencing.m)| Function simulates the sequencing of the MLC (multileaf collimator) with a given set of dose levels.

[//]: # ( [**matRad_modCst.m**](matRad_modCst.m)					| GUI to edit the parameters set in the cst (e.g. min/max dose, penalty,...) )
[//]: # ( [**matRad_optimize.m**](matRad_optimize.m) | Function uses the LBSGF algorithm to minimize the objective function with respect to the bixel weights and returns the optimized weights. )
[//]: # ( [**matRad_visCtDose.m**](matRad_visCtDose.m)				| Function displays the patient ct and visualizes the dose distribution. Several options allow the visualization of different parameters. )

## dicom import functions

  MATLAB function						| Short description
:---------------------------------------------------------------|----------------------------------------
[**matRad_calcWaterEqD.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_calcWaterEqD.m) | Function to calculate the equivalent densities from a dicom ct that originally uses intensity values.
[**matRad_convRtssContours2Indices.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_convRtssContours2Indices.m) | Function to convert a polygon segmentation from an RT structure set into a binary segmentation as required within matRad's cst struct.
[**matRad_createCst.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_createCst.m) | Function to create a cst struct upon dicom import.
[**matRad_importDicom.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_importDicom.m) | Wrapper function to import a predefined set of dicom files into matRad's native data formats.
[**matRad_importDicomCt.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_importDicomCt.m) | Function to import dicom ct data.
[**matRad_importDicomGUI.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_importDicomGUI.m) | This function launches the GUI which can be used to execute the dicom import.
[**matRad_importDicomRtss.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_importDicomRtss.m) | Function to read the data of the selected dicom RT structure set file into a matlab struct.
[**matRad_interpCtCube.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_interpCtCube.m) | Function to interpolate a 3D ct cube to a different resolution.
[**matRad_scanDicomImportFolder.m**](https://github.com/e0404/matRad/blob/master/dicomImport/matRad_scanDicomImportFolder.m) | Function to scan a folder for dicom data.