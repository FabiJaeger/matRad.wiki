The optimization output is declared as _resultGUI_ and contains at least two fields.The first field _w_ contains the optimized weights and the second field _physicalDose_ holds the physical dose cube in ct dimensions .
Each field in the _resultGUI_ struct can easily accessed via the matlab's dot-operator. For instance _resul tGUI.w_ outputs the optimized weight vector. 
In case of performing an biological optimization using carbon ions, the _resultGUI_ struct holds several additional cubes:
* _effect_ 
* _RBEWeightedDose_
* _RBE_
* _alpha_
* _beta_


