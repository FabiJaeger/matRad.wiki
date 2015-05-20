Goal of the fluence optimization is to find a set of bixel/spot weights which fit best to the prescribed treatment plan constraints and criteria. This can be seen as delivering the prescribed dose to the target and sparing healthy tissue as much as possible. Obviously, constraints and criteria have to be determined before a optimization is carried out as they represent the input of the optimization algorithm. For now, matRad offers 5 different treatment plan constraints:

* square underdosing 
* square overdosing
* square deviation
* mean dose
* equivalent uniform dose

Please note that multiple constraints can be assigned to a structure set, whereat the importance of each constraint can be regulated by a penalty. In order to change the default constraints start matRadGUI and edit the table according to your needs and hit the save button.
In case of an biological optimization with carbon ions, the user can choose between a biological effect based or a biological dose based optimization. However, each objective function calculates the current objective function value and gradient based on the actual weights.   
The heart of the fluence optimization is represented by the projected L-BFGS optimzer, which doesn't utilize any build-in functions. Convergence criteria as the maximum number of iterations or the precision can be set in GUI. 