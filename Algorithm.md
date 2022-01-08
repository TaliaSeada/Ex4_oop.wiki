# Main Algorithm
We took inspiration from our [first elevator assignment](https://github.com/TaliaSeada/Ex0_OOP) and [second elevator assignment](https://github.com/TaliaSeada/Ex1_OOP), 
and used the algorithms we build in our [first graph assignment](https://github.com/LiorBreitman8234/Ex2_oop) and [second graph assignment](https://github.com/TaliaSeada/Ex3_OOP).

First we seperated our algorithm into two cases, when we have one agent and when we have more than one agent.  </br>
In the first case, when we have only one agent, the algorithm is as follows: </br>
1. Create an empty list that will hold the nodes that the agent has to go through </br>
2. Iterate over all the pokemons and find the shortest path and distance from each one to the agent </br>
3. Sort all the pokemons according to their distance from the agent divided by the value </br>
4. 
   1. Insert the paths in a sorted way to the agent's list </br>
   2. If needed, insert the path between the destination of one pokemon to the source of the next one so we dont get stuck </br>


In the second case, when we have more than one agent, the algorithm is as follows: </br>
1. Create an empty list of lists, each one will hold the nodes that the corresponding agent need to go through </br>
2. Set a limit which will be the number of pokemons diveded by the number of agents rouneded down </br>
3. 
   1. Iterate over all the agents and for each one: </br>
   2. Iterate over all the pokemons and find the shortest path and distance from each one to the agent </br>
   3. Sort all the pokemons according to their distance from the agent divided by the value </br>
   4. While we are under the limit we set in step two we will pop from the start of the list of the pokemons </br>
   5. Insert the paths of the pokemons we popped in a sorted way to the agent's list </br>
   6. Mark the pokemons so that the next agents won't be assigned to them as well </br>