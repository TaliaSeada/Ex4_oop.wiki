We took the graph implementation from our previous assignment, so you can read about it [here](https://github.com/TaliaSeada/Ex3_OOP/wiki/Classes-and-implementation)

**The structure of our projects:** 

`Client` - the directory of our new classes and files. 
1. pictures - the directory of the pictures we used for this project.  
2. tests - the directory of the project's tests. 
3. Project's files:
> Algorithm 

> client

> Game

> GUI

> Pokemon

> StraghtLineFormula

`data` - the graphs json files. 

`implementation` - the directory of our last assignment implementation.
1. tests - the directory of the previous project's tests. 
2. rest of the previous project's files. 

`Ex4_Server_v0.0.jar` - jar file of the server (received as part of the project's files).

`results.csv` - CSV file we created for the results of our project for each level. 

***
**Classes and files we added for this particular assignment:**

### Pokemon 
This class represents a pokemon that we get from the server 

It has the following fields:
* id - to know which number of pokemon it is
* value - to know the value of the pokemon
* type - to know on which kind of edge the pokemon is on (-1 if src < dest, 1 if src > dest)
* pos - the geometric location of the pokemon
* on - the edge that the pokemon is on
* agentAssigned - which agent got assigned to this pokemon (only relevant for more than one agent)

We also implemented our own __eq__ to compare between pokemon

----------------
### StraightLineFormula
We use this class to represent the straight line of each edge </br>.
The class has the following fields:
* slope - the slope of the formula
* b_of_formula - the b in the equation y = mx + b 

It starts as an empty class and then when we call the function StraightLineFormula() with two points it changes to represent the straight line between those two points. </br>
It also has another function called onEdge() that gets a point and checks if the point is on this straight line, with an accuracy of 10 digits after the decimal point. We use this function to see on which edge every pokemon is. </br>

------------------
### Algorithm
This file is our Controller file as part of the MVC design pattern. </br>
In this file, we only get data from the client and return the right output so we can continue with our game. </br>
The functions in this file are:
* getGraphFromClient - get the info string from the client and return the graph that we need to load
* getNumOfAgents - get the info string from the client and return the number of agents in the current level
* oneAgent - the sorting algorithm with which we organize the path when we have one agent
* allocate - in this function, we get the game, number of pokemon and agents, and return the updated agent's path's for the next iteration of the game
* chooseNextEdge - this function gets the agent's path's and sends to the client the next edge that the agent needs to go to
* addNewPokemons - in this function we get the current pokemon in the game from the client and update our list of pokemon, and set each ones edge that it sits on.

---------------
### Game 
This class is our main class for the game, and it operates as our Model part of the MVC design pattern. </br>
In this class, we hold the graph that we do all the calculations on and also the list of pokemon currently in the game. </br>

It has one main function - setPokemonsEdges(), this function goes on every pokemon in the list we have and sets each edge from None to the correct one in the graph, using the StraightLineFormula class.

----------------
### GUI
This file is our View file as part of the MVC design pattern. </br>
In this file, we display the game. </br> 
The function in this file are:
* scale - this function defines the scale of the screen.
* my_scale - this function decorates the scale with the values it gets.

In the rest of the file, we build the display screen and use the algorithm we built to display the game. 

### client
This class is the class we use to communicate with the server.

We received this class as part of the project's files, you can read more about it [here](https://github.com/LiorBreitman8234/Ex4_oop/blob/master/Client/client.py).
