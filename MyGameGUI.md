this class is responsible for the manuel game, it has one constructor and 4 main functions:

* **startGameManual** - Starts the game according to the selected level, and updates the fruits, robots and graph accordingly. The user has to enter the level he wants to play, and then the nodes he wants to put the robots into.
If there are several robots on the user enter the numbers of the nodes in this way- **number, number.."**

To move the robot to the next node, the user must click one of the nodes adjacent to it. Only so the robot can move.

If the user entered 2 or more numbers the same, we will get an error. 

* **moveRobotsByClick** - this function move robots manuaaly.

* **run**- Thread that update the graph, the fruits and the robots while the game is running.

* **DrawGraph** - draw the graph that the server give.

