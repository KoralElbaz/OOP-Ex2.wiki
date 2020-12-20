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
 - **isConnected-**  we used dfs algoritm. We ran the dfs algorithm on one specific vertex and checked if it is linked to all the vertices in the graph, then we reversed the direction of all the sides in the graph and checked again on the same vertex whether it is linked to all the vertices.

`dfs algorithm- The DFS algorithm is a recursive algorithm that uses the idea of backtracking. It involves exhaustive searches of all the nodes by going ahead, if possible, else by backtracking.`
`Here, the word backtrack means that when you are moving forward and there are no more nodes along the current path, you move backwards on the same path to find nodes to traverse. All the nodes will be visited on the current path till all the unvisited nodes have been traversed after which the next path will be selected.`
`This recursive nature of DFS can be implemented using lists. The basic idea is as follows:`
`Pick a starting node and push all its adjacent nodes into a list.`
`Choose a node from list to select the next node to visit and push all its adjacent nodes into a list.`
`Repeat this process until the list is empty. However, ensure that the nodes that are visited are marked. This will prevent you from visiting the same node more than once. If you do not mark the nodes that are visited and you visit the same node more than once, you may end up in an infinite loop.`

 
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
 