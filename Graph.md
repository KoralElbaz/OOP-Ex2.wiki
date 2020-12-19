The object DWGraph_DS object is responsible for creating, modifying and maintaining a graph.
It uses Node and Edge objects to create vertices and edges, and keeps the Node in HashMap with the node key as the HashMap key.
[more info](https://github.com/KoralElbaz/OOP-Ex2)

**

# Class objects

 1. HashMap nodes- which represents all the nodes of the graph and their keys.
 2. HashMap neighbors- which represents all the nodes keys of the graph and all the nodes connected to it.
 3. HashMap connectToMe- which represents a list of vertices connected to the vertex.
 4. int mc- which represents all the number of changes made to the graph.
 5. int countEdge- which represents all the number of edges in the graph being.


**

# function's class

**

 - Rgular constrctur
 - Get node-To get a specific node from the graph by key.
 - Get Edge-to get a specific edge between 2 nodes's keys.
 -  Add node-to add a node to the graph by given a node.
 - Connect-to connect between 2 nodes and given weight of the edge.
 - get V- return a pointer for a  collection representing all the nodes in the graph.
 - Get E-returns a pointer for the collection representing all the edges starting at the given node
 - Remove Node-delete the node (with the given ID) from the graph  and removes all edges which starts or ends at this node.
 - Remove Edge-this function delete the edge from the graph,  if the edge doesnt exist there is no action.
 - equals-compare between 2 graphs by string.
 - toString.


# Internal Class

## 1. Node
### Class objects-
private int _key;  
private int _tag;  
private geo_location _location;  
private String _info;  
private double _weight;

### function's class-
 - Rgular constrctur
 - getter/setter- key , location , weight ,info ,tag 
 - toString
 - equals

## 2. Edge
### Class objects-
private int _src;  
private int _dest;  
private double _weight;  
private String _info;  
private int _tag;

### function's class-
 - Rgular constrctur
 - getter/setter- src , dest, weight ,info ,tag 
 - toString
 - equals

