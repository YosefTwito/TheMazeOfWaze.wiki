* This class represents the "regular" Graph Theory algorithms.
* @author: _YosefTwito_

***

## _The Graph_Algo:_

### Graph_Algo's parameters:
1. HashMap<Integer, node_data> nodeMap - contain all the nodes in the graph.
2. ArrayList<edge> edges - contain all the edges in the graph.

### The functions of the Graph_Algo are:
Constructor:
* Graph_Algo(HashMap<Integer, node_data> nodeMap, ArrayList<edge> edges).

Methods:
1. init(graph g) - Init this set of algorithms on the parameter - g (kind of constructor).
2. copy() - Compute a deep copy of this graph.
3. init(String file_name) - Init a graph from file.
4. save(String file_name) - Saves the graph to a file.
5. isConnected() - Returns true if and only if there is a valid path from EVERY node to each other node.
6. double shortestPathDist(int src, int dest) - Return the length of the shortest path between src to dest.
7. List<node_data> shortestPath(int src, int dest) - Return the shortest path between src to dest - as an ordered List of nodes.
8. List<node_data> TSP(List<Integer> targets) - Computes and return a relatively short path which visits each node in the targets List.
