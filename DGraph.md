 * This interface represents a directional weighted graph.
 * The interface has a road-system or communication network in mind - and should support a large number of nodes (over 100,000).
 * The implementation is based on an efficient compact representation (fast run-time).
* @author: _YosefTwito_

***

## _The DGraph:_
### DGraph's parameters:

1. HashMap<Integer, node_data> nodeMap - contain all the nodes in the graph.
2. ArrayList<edge> edges - contain all the edges in the graph.

### The functions of the DGraph are:

Constructor:
* DGraph(HashMap<Integer, node_data> nodeMap, ArrayList<edge> edges).

Methods:
1. getNode(int key) - get a key and return the node with the given key.
2. getEdge(int src, int dest) - get src and dst, return the edge from src-node to dest-node.
3. addNode(node_data n) - add the given node to my nodeMap.
4. connect(int src, int dest, double w) - create new edge from the given src-node to the given dest-node with weight=w.
5. getV() - return a pointer (shallow copy) for the collection representing all the nodes in the graph.
6. getE(int node_id) - return a pointer (shallow copy) for the collection representing all the edges getting out of the given node.
7. getEFrom(int node_id) - return a pointer (shallow copy) for the collection representing all the edges coming into the given node.
8. removeNode(int key) - remove the node with the given id and all the edges related to it from the graph.
9. removeEdge(int src, int dest) - remove the edge with the given parameters from the graph.
10. nodeSize() - return the amount of nodes in the graph.
11. edgeSize() - return the amount of edges in the graph.
12. getMC() - ????
