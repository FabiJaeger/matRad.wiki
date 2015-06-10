The GUI is used for the treatment plan visualization and the adjustment of the plan and optimization parameters. It is possible to execute the matRad script using only the GUI (see [matRad-GUI guide](How-to-execute-matRadGUI)).

<a name="overview" /a>
# Overview of the GUI
The matRad GUI consist of 6 main sections:

| Section	| Content  	|
|---	|---	|
| [Workflow](#workflow)  | These are the main steps that need to be executed for treatment planning. |
| [Plan Parameters](#planParameters)  | Here the plan parameters like beam direction and radiation mode can be selected. |
| Command Window  	| Here the output of the Command Window is displayed inside the GUI. |
| [Optimization Parameters](#optParameters) | Using the optimization parameters the constraints of the VOIs can be adjusted. |
| [Visualization Parameter](#visualization)  | Here the visualization can be adjusted to show different planes/slices of plot types. |
| Visualization  | The information specified in the Visualization Parameters is displayed in this section. |

[[/images/GUI-Guide_optimizedGUIScreenshot.png | width=650px]]

<a name="workflow" /a>
# Workflow
The Workflow is initially used to load the patient data. After the adjustment of all parameters the dose calculation and the fluence optimization can be started from here:

[[/images/GUI-Guide_workflowGUIScreenshot.png ]]

<a name="planParameters" /a>
# Adjustment of the plan parameters
In this section the plan parameters are adjusted before calculating the dose-influence-matrix.  

| Parameter  	| Description  	|
|---	|---	|
| SAD 	| Source-axis distance (SAD), default value: 10000 mm 	|
| bixel width 	| _Photons:_ width of a photon bixel. _Particles:_ lateral spot distance. Default value: 5 mm|
| Gantry angle  	| Here the set of desired gantry angles (in degree) can be specified. For the seperation of the values you can either use ',' or a space ' '.  	|
| Couch angle  	| Here the set of desired couch angles (in degree) can be specified. For the seperation of the values you can either use ',' or a space ' '. Make sure that you always have the same amount of couch and gantry angles.	|
| Radiation mode  	| You can choose between photons, protons and carbon ions.|
| # Fractions  	| Here the desired number of fractions can be specified.|
| Biological optimization  	| For carbon ions you can apply a biological optimization. You can choose between an optimization of the biological effect ('_effect_') or the RBE-weighted dose ('_RBExD_').  	|

[[/images/GUI-Guide_planParametersGUIScreenshot.png ]]

<a name="optParameters" /a>
# Adjustment of the optimization parameters
To be written...

[[/images/GUI-Guide_optimizationParametersGUIScreenshot.png ]]

<a name="visualization" /a>
# Visualizing treatment plans
To be written...