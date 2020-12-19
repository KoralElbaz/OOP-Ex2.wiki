# Class objects

private edge_data _edge;  
private double _value;  
private int _type;  
private Point3D _pos;  
private double min_dist;  
private int min_ro;  
private  boolean isVisit=false;

**

# function's class

1. **constructor-** initilizes the type , value,edge,pos..
2. **getIsVisit-** Returns if Is the Pokemon marked by an agent.

3. **setIsVisit-** Signifies that Pokemon is a target.

4. **init_from_json-** Build a pokemon.
5. **toString** 
6. **setter&getter edge** -Allows changing the pokemon edge. 
7. **getLocation-** Returns the pokemon position.
8. **getType-** Returns the pokemon type, 1 if he is on up edge, -1 if on down edge.
9. **getValue-** Returns the pokemon value.
10. **getSrc-** Returns the key of the src_Node of the Pokemon edge.
11.  **getDest-** Returns the key of the dest_Node of the Pokemon edge.
12.  **getValue**
