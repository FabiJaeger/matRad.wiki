The goal of the fluence optimization is to find a set of bixel/spot weights which yield the best possible dose distribution according to the clinical objectives underlying the radiation treatment.

For mathematical optimization, these clinical objectives have to be translated into mathematical objectives. matRad supports the mathematical optimization of a weighted sum of objetives to help finding an optimal trade-off between adequate target coverage and normal tissue sparing for an individual patent. The inidivdual objectives are defined per structure and can be chosen by the user to be penalizing

* squared overdosage
* squared underdosage
* squared dose deviation
* mean dose
* equivalent uniform dose

Additional information about these objetive can be found within the documentation of the (the cst-struct)[https://github.com/e0404/matRad/wiki/The-cst-cell#DoseParam].





 best to the prescribed treatment plan constraints and criteria. This can be seen as delivering the prescribed dose to the target and sparing healthy tissue as much as possible. Obviously, constraints and criteria have to be determined before a optimization is carried out as they represent the input of the optimization algorithm. For now, matRad offers 5 different treatment plan constraints:


Please note that multiple constraints can be assigned to a structure set, whereat the importance of each constraint can be regulated by a penalty. In order to change the default constraints start matRadGUI and edit the table according to your needs and hit the save button.
In case of an biological optimization with carbon ions, the user can choose between a biological effect based or a biological dose based optimization. However, each objective function calculates the current objective function value and gradient based on the actual weights.   
The heart of the fluence optimization is represented by the projected L-BFGS optimzer, which doesn't utilize any build-in functions. Convergence criteria as the maximum number of iterations or the precision can be set in GUI. 