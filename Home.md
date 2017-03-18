# Assembly 

+ An Assembly object is a Graph. (It should derive from a Graph class) 
+ The nodes of an Assembly contains : 
    + A reference either to 
       + a reference to a Part (refering to a python file for generating the part ) 
       + a reference to a step file describing the geometrical entities embedded in the node
       + a reference to an other Assembly
    + A rotation quaternion 
    + A translation quaternion

  

