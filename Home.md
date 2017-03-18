# Assembly 

+ An Assembly object is a Graph. (It should derive from a Graph class) 
+ The nodes of an Assembly contains :
    + A name (human readable, can be ambiguous) 
    + A reference either to (this refernce should be unambiguous) 
       + a reference to a Part (refering to a python file for generating the part ) 
       + a reference to a step file describing the geometrical entities embedded in the node
       + a reference to an other Assembly
    + A rotation quaternion 
    + A translation quaternion

  

>>> A = Assembly(name='TechnicalProject')
>>> A.add_node
