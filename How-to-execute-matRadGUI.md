To execute the matRad GUI using MATLAB you need to:

1. [Open matRad folder in MATLAB](#step1)
2. [Start the matRad GUI](#step2)
3. [Execute treatment planning](#step3)
4. [Visualize resulting treatment plan](#step4)

If you prefer to use the _matRad.m_ script to execute matRad, check out the [matRad script tutorial](How-to-execute-matRad).  
For more detailed information about the different features of the GUI you can take a look at the [matRad GUI overview.](The-matRad-GUI)

<a name="step1" /a>
## Open matRad folder in MATLAB

To use matRad you need to open the matRad folder in MATLAB.
Open MATLAB and navigate to the location of the files, if you have cloned the repository it is most likely located in your local Github folder (e.g._"C:\Users\username\Documents\GitHub\matRad"_).

Inside the matRad folder there are several MATLAB-functions used to run matRad, named "_matRad__ _*.m_", and *.mat files containing base data and exemplary patient data sets.
The function to run the matRad GUI is called "_matRadGUI.m_".

<a name="step2" /a>
## Start the matRad GUI
To start the GUI select _matRadGUI.m_ from your current folder and run it (_right-click &#8594; run_ or _F9_) or simply type "_matRadGUI_" in your command window.  
Now the empty GUI should be opened:

[[/images/GUI-Guide_emptyGUIScreenshot.png | width=650px]]

If the GUI is not empty, then there is a patient already loaded in your workspace. To get an empty GUI you can clear your workspace and restart the GUI. However this is not necessary as you can simply load a new patient.

<a name="step3" /a>
## Execute treatment planning

### Load patient data
First you need to load the patient data. To do this click the **Load Data**-Button in the **Workflow**-section.  
The following window should open:  
[[/images/GUI-Guide_loadDataGUIScreenshot.png]]  

Here you can select which patient file (*.mat) you want to load. Upon opening the *.mat file the patient data is loaded into the GUI:  
On the right side of the GUI you should see the patient-CT with the defined VOIs. On the left side the optimization parameter table should now be filled.  
[[/images/GUI-Guide_loadedGUIScreenshot.png | width=650px]]

### Set plan parameters
Now you can start to adjust the plan parameters:  

| 	|
|---	|
| The SAD and bixel width can be adjusted but should already be set to reasonable values.  |
| To set the beam directions you have to select the according gantry and couch angles.  |
| For the radiation mode you can choose photons, protons or carbon. |
| If you set carbon as radiation mode you can activate the biological optimization. You can choose between an effect based optimization (_effect_) or the optimization of the RBE-weighted dose (_RBExD_). |  

[[/images/GUI-Guide_planParametersGUIScreenshot.png]]

### Set optimization parameters
The optimization parameters are used to influence the outcome of the fluence optimization. Here you can set the parameters of the VOIs (e.g. min/max dose, penalty, overlap priority,etc). For more information take a look at the [cst-cell documentation.](The-cst-cell). Using the '**+**' and '**-**' buttons you can add and remove VOIs. When you are finished with your adjustments you can save them using the **Save**-button.  
_Note: Changing the VOI Type from OAR to target will lead to additional dose spots that need to be considered for the dose-influence-matrix. As a result these changes have to be done before the Dij-calculation._  
[[/images/GUI-Guide_optimizationParametersGUIScreenshot.png]]  
You can also adjust the Maximum number of iterations and the convergence precision to increase the speed or improve the result of the fluence optimization.

### Calculate Dose influence matrix
[[/images/GUI-Guide_workflowGUIScreenshot.png]]

[[/images/GUI-Guide_dijProgressBarScreenshot.png]]

[[/images/GUI-Guide_dijOutputScreenshot.png]]

### Execute fluence optimization
[[/images/GUI-Guide_fluenceOptOutputScreenshot.png]]

<a name="step3" /a>
## Visualize resulting treatment plan

[[/images/GUI-Guide_optimizedGUIScreenshot.png | width=650px]]

[[/images/GUI-Guide_DVHOutputScreenshot.png]]

[[/images/GUI-Guide_DVHScreenshot.png]]