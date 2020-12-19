**

# Class objects

private directed_weighted_graph myGraph;

**

# function's class

**

 - **Rgular constrctur**
 - **init-** to initialize the graph with a given graph.
 - **getGraph-** returns the graph.
 - **copy-** copies the graph to a new graph by number of nodes, number of edges.
 - **isConnected-**  I used Bfs algorithm, which is an efficient algorithm in which all the vertices of the graph pass laterally. His method starts at the graph node and goes through the collection with all of its neighbor nodes, marks that we visited them, and adds them to the list. After finishing with the current node continue to the next node in the list and repeat the same operation. Finally we check whether the size of the list of nodes we visited is equal to the size of all the vertices in the graph. After we run the algorithm on a specific vertex we change the direction of all the sides in the graph and check the connection again (run the algorithm again) .
 
 - **buildReverseGraph-** this method update the tag of this graph's nodes to be Double.MAX_VALUE ,as in the beginning
 - **dfs-** Adds to the given list all the node are connect to him and indicates it.
 - **upDateInfo -** this method update the info of this graph's nodes to be "White" ,as in the beginning.
 - **upDateWeight-** this method update the tag of this graph's nodes to be Double.MAX_VALUE ,as in the beginning
 - **dijkstra-** is an algorithm for finding the shortest paths between  nodes in a graph
 - **shortestPathDist & shortestPath-** I used  **Dijkstra algorithm**, which solves the problem of finding the easiest route from a point on the graph to a destination in a weighted graph. I choosed to use this algorithm because using this algorithm we can find, at the same time, the fast paths to all the points in the graph. His method works as follows: we are create priority queue of size = nomber of vertices, then we will create HashMap to save the pred nodes, and HashSet Spt to keep track of the vertices which are currently in Shortest Path Tree, and also we will Override the Comparator of priority queue to sort them based on the tag. At the beginning for each vertex is marked what is its distance from the vertex of the source and indicate with HashSet whether we visited it or not. At first all the vertices are marked as not visited, and their distance is defined as infinit except the first vertex for which distance will 0.  **The algorithm loop:**  while priority queue is not empty we will extract the min node from the priority queue, say it vertex u and add it to the SPT. For adjacent vertex v, if v is not in SPT and v.tag>u.tag + edge(u,v) weight, then v is updated so that v.tag = u.tag + edge(u,v) weight and will be added to the priority queue, and after that we will add the current vertex and its neighbor to the "pred" hashMap for save the path. The algorithm ends when the new vertex v is the destination or when we have visited all the vertices.

 - **save-** to save the current graph into a Json format.
 - **load-**  to load a given Json format graph into a DWGraph_Algo object.
 - **equals-** compare between 2 graphs by string.
 - **toString.**


# Internal Class

## 1. CreateJsonGraph-Serialize

### function's class-
 - **graphToJson-** return JsonWriter ,  passing the graph's edges and save the data.



## 2. CreateGraph-Deserialize

### function's class-
 - **deserialize-** Returns a graph by reading a Jason file.
 