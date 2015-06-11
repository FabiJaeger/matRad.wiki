The goal of the fluence optimization is to find a set of bixel/spot weights which yield the best possible dose distribution according to the clinical objectives underlying the radiation treatment.

For mathematical optimization, these clinical objectives have to be translated into mathematical objectives. matRad supports the mathematical optimization of a weighted sum of objetives to help finding an optimal trade-off between adequate target coverage and normal tissue sparing for an individual patent. The inidivdual objectives are defined per structure and can be chosen by the user to be penalizing

* squared overdosage
* squared underdosage
* squared dose deviation
* mean dose
* equivalent uniform dose

The objetcives are stored as an [dose objetive struct](https://github.com/e0404/matRad/wiki/The-cst-cell#DoseParam) within the [cst cell array](https://github.com/e0404/matRad/wiki/The-cst-cell). The objetives can be set inclduing all necessary parameters via the [matRad GUI](https://github.com/e0404/matRad/wiki/How-to-execute-matRadGUI#set-optimization-parameters). The objective function and gradient computations are performed in the matRad functions [matRad_objFunc.m](https://github.com/e0404/matRad/blob/master/matRad_objFunc.m) for physical optimization and [matRad_bioObjFunc.m](https://github.com/e0404/matRad/blob/master/matRad_bioObjFunc.m) for biological optimization (for carbon ions), respectively.

The objective function is minimized using a custom projected Quasi-Newton algorithm for convex optimization. It applies an L-BFGS update to directly approximate the product of the inverse Hessian with the gradient; a backtracking Armijo line search guarantees sufficient decrease of the objective function value in each iteration. Details about the implementation can be found in [Bangert 2011](http://archiv.ub.uni-heidelberg.de/volltextserver/12272/) as well as [Bangert 2014](http://iopscience.iop.org/1742-6596/489/1/012044) and the references therein. The convergence criteria, i.e. the maximum number of iterations and the precision, can be set via the [matRad GUI](https://github.com/e0404/matRad/wiki/How-to-execute-matRadGUI).