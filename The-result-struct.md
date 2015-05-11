The optimization output is declared as _resultGUI_ and contains at least two fields.The first field _w_ contains the optimized weights and the second field _physicalDose_ holds the physical dose cube in ct dimensions N<sub>x</sub> &times; N<sub>y</sub> &times; N<sub>z</sub> (_N<sub>x,y,z</sub> = number of voxels in x-,y-,z-direction_).
Each field in the _resultGUI_ struct can easily accessed via the matlab's dot-operator. For instance _resultGUI.w_ outputs the optimized weight vector.

In case of performing an biological optimization using carbon ions, the _resultGUI_ struct holds several additional cubes:
* _effect_ represents the biological effect cube
* _RBEWeightedDose_ contains the biological effective dose = RBE x physical dose
* _RBE_ holds the relative biological effectiveness cube
* _alpha_ represents the alpha<sub>Carbon</sub> cube stemming from the linear quadratic model 
* _beta_  represents the beta<sub>Carbon</sub> cube stemming from the linear quadratic model


