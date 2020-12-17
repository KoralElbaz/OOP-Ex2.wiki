# # Algorithms

The object  DWGraph_Algo  is holding a DWGraph_DS object, save/init to/from a file and responible of doing some algoritms on it as described below.

## What Is Pokemon-Game?

The object  [Ex2](https://github.com/KoralElbaz/OOP-Ex2/blob/master/src/gameClient/EX2.java)  is getting a graph ans server objects, an do all the calculation to finde the fastest way of earning much points as it can.
In our game there are 24 scenarios each of them has a different starting point.
Every scenario has its own conditions including the duration of the scenario, number of agents, number of pokimons and a graph representing the arena the game is at.


## The Algorithms methods

### isConnected()
returns true if and only if there is a valid path from each node to each other node.
### shortestPathDist(int src, int dest)
returns the length of the shortest path between src to dest, if no such path returns -1.
### shortestPath(int src, int dest)
returns the the shortest path between src to dest - as an ordered List of nodes.