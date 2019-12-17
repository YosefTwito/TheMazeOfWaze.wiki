* This class represents the set of operations applicable on a 
* node (vertex) in a (directional) weighted graph.
* @author: _YosefTwito_

***

## _The node:_
### node's parameters:
1. int key - the number of the node (not necessarily sequential, **final**).
2. int tag - assistant tag for functions.
3. double weight - to save the weight of the node.
4. String info - save extra info (might be empty).
5. Point3D location - to present the node on the graph.
6. HashMap  toN  - contain the directed - to neighbors. 
7. HashMap fromN - contain the directed-from neighbors. 
8. HashMap  edgeTo - contain the edges going out of the node.
9. HashMap edgeFrom - contain the edges coming into the node.

### The methods of the node are:

Getters/Setters :
* To adjust the basic parameters (note that key cannot be change !).

Constructors:
1. node() - empty constructor.
2. node(Point3D location, double weight).
