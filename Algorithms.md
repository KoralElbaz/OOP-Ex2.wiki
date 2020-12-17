# # Algorithms

The object  DWGraph_Algo  is holding a DWGraph_DS object, save/init to/from a file and responible of doing some algoritms on it as described below.

## The Algorithms methods

### isConnected()
returns true if and only if there is a valid path from each node to each other node.
### shortestPathDist(int src, int dest)
returns the length of the shortest path between src to dest, if no such path returns -1.
### shortestPath(int src, int dest)
returns the the shortest path between src to dest - as an ordered List of nodes.