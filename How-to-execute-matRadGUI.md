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
[[/images/GUI-Guide_loadDataGUIScreenshot.png]]

[[/images/GUI-Guide_loadedGUIScreenshot.png | width=650px]]

### Set plan parameters
[[/images/GUI-Guide_planParametersGUIScreenshot.png]]

### Set optimization parameters
[[/images/GUI-Guide_optimizationParametersGUIScreenshot.png]]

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