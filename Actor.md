## Actor
Each Actor object has the following components:

* position - Tuple of 2 floats describing the x and y coordinates of the actor
* size - Tuple of 2 floats describing the x and y scale of the actor. Only affects some actor types
* type - Type of actor as a string. The full list of types can be found [here], though many types can crash the game
* properties - An array of Property objects that store any values the actor contains