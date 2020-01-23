this class is responsible for the automatic game, it has one constructor and 4 main functions:

* **startGameAutomatic-** Starts the game according to the selected level, and updates the fruits, robots and graph accordingly.
* **addRobots-** Gets from the server how many robots it has in this level and adds the robots to the game on a strategic nodes start.
* **moveRobots-** Gets from the server the id, the src and the dest of the robot and set the next dest.
The robot find for the edges with which the fruit is closest, with the help of shortestPathDist. 

* **run-** Thread that update the graph, the fruits and the robots while the game is running.

The best scores we got with the algorithm:

![best grade](https://user-images.githubusercontent.com/58184656/73014369-b1bd3a00-3e22-11ea-904f-5a4b259f1bcc.png)