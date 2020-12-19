# Class objects

public static final double EPS = 0.0001;  
private static int _count = 0;  
private static int _seed = 3331;  
private int _id;  
private geo_location _pos;  
private double _speed;  
private edge_data _curr_edge;  
private node_data _curr_node;  
private directed_weighted_graph _gg;  
private CL_Pokemon _curr_fruit;  
private long _sg_dt;  
private double _value;
**

# function's class

1. **constructor-** initilizes the graph, money,curr node ,pos , id ,speed.
2. **update-** update the current agent in refrence to the status of the server in JSON format and translate it to an agent object.

3. **getters & setters-**  for money , curr edge, curr node, value , speed, id and geolocation.

4. **toJSON-** agent's status and values to JSON. 
10. **isMoving-** return true /false if the agent is moving
11. **toString** 


**