Goal of the fluence optimization is to find a set of bixel/spot weights which fit best to prescribed treatment plan constraints and criteria. So to say - delivering the prescribed dose to the target and sparing healthy tissue as much as possible. The constraints and criteria have to be determined before a optimization is carried out as they represent the input of the optimization algorithm. For now, matRad offers 5 different treatment plan constraints:

* square underdosing 
* square overdosing
* square deviation
* mean dose
* equivalent uniform dose

Please note that multiple constraints can be assigned to a structure set, whereat the importance of each constraint can be regulated by a penalty.   