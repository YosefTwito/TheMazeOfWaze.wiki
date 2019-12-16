* This interface represents the set of operations applicable on a 
* node (vertex) in a (directional) weighted graph.
* @author: _YosefTwito_

***

## _The node:_
### node's parameters:
1. 
2. 
3. 
4. 
5. 
6. 
7. 
8. 
9. 

### The functions of the node are:

Getters/Setters :
1. to adjust an existing Monom.

Constructors:
1. Monom(double a, int b): Set a new Monom with coefficient=a and power=b.
2. Monom(Monom ot): Set a new Monom equal to the ot Monom.
3. Monom(String s): Set a new Monom with values converted of the String.

Functions:
1. add(Monom m): add m to our Monom.
2. subtract(Monom m): to subtract m from our Monom.
3. multiply(Monom m): to multiply to our Monom.
4. equals (Object ot): check and return if ot function equals to ours.
5. makeZero(): to make our Monom's value equal 0.
6. IsZero(): to check and return if Monom equal 0.
7. derivative(): returns new Monom which is the derivative of our Monom.
8. f(double x): to compute the value of the Monom at point x.
9. toString(): prints the Monom in the form of ax^b.
