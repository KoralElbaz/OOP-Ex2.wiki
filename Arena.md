# Class objects

private directed_weighted_graph _gg;  
private List<CL_Agent> _agents;  
private List<CL_Pokemon> _pokemons;  
private List<String> _info;  
private String time;  
private static Point3D MIN = new Point3D(0, 100,0);  
private static Point3D MAX = new Point3D(0, 100,0);
public static final double EPS1 = 0.001, EPS2=EPS1*EPS1, EPS=EPS2;  

**

# function's class

1. **constructor-** initilizes the info and time.
2. **setter&getter Pokemons , Agents , Info , Time ,Graph** 

3. **json2Pokemons-** read the data (status and number) of pokemons from the server in the format of Json and return list of pokemons .

4. **w2f-** Change the "world" of the graph to the actual visualization that can be read in the user interface.
5. **updateEdge-**  used after json2Pokemon which updates each pokemon's edge.* 
