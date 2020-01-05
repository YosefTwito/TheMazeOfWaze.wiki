 * This class makes a gui window to represent a graph and use the Algorithms from class Graph_Algo on live.
 * (use the methods and represent it on the gui window while it is still up).
* @authors _YosefTwito_ and _EldarTakach_
***

## _The GraphGui:_
### GraphGui's parameters:
* graph gr - is the graph we draw on a JFrame - might change during the program.
* graph original - is the original graph we init when starting the program - can't be changed during the program.

### _GraphGui's Methods:_
* File - A menu bar with some functions:
1. Init Original Graph - to init back the graph we started the program with.
2. Init from File - to init a new graph from file.
3. Save as File - to save the current graph to a file.
4. Save as png - to save an image of our current graph.
5. Draw new-Added Nodes - to repaint the graph and add new-added nodes or edges to the gui. 

* Algo - A menu bar with some Graph_Algo's functions:
1. Is it Connected ? - send a little gui window to tell you if the graph is connected or not.
2. Shortest path Distance - send a little gui window to ask you for nodes to check the distance between, then Print it.
3. Show Shortest Path - send a little gui window to ask for nodes, then compute the shortest path, and draw it.
4. The SalesMan Problem - send a little gui window to ask for the nodes you want to visit, then draw a path accordingly.
