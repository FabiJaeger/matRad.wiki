matRad's dose calculation algoithms are split into two parts: First we determine the irradiation geometry by generating the steering information for the desired beam setup. In a second step, we generate dosimetric information by pre-computing dose influence matrices for inveres planning.

#Steering information

The steering information holds all geometric information about the irradiation within the [stf struct](../The-stf-struct).

The [stf struct](../The-stf-struct) uses both the LPS coordinate system and a beam's eye view coordinate system in [mm]. Corrdinates in beam's eye view coordinate system are labeled accordingly; corrdinates in LPS corrdinate system do not have an extra label.

##Ray and bixel concept

#Dose influence data

##Photons

###Base data

###Dose calculation algorithm

**Approximations**

**Computational bottlenecks**

##Particles

###Base data

###Dose calculation algorithm

###&#945;- and &#946;-matrix pre-computations

**Approximations**

**Computational bottlenecks**
