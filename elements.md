**robot**

robot class implements Robot_I- (interface of robot).

 **The class have:**
1.features:
   game_service game - scenario of the game from the server.

   src - the location of the node on which the robot.

   dest - where the robot goes to node.

   id - key of the robot.

   value - how many points he has.

   speed - speed of robot variable within the game.

   Point3D pos - place robot in play.
 
2. Getters and setters.

3. function:

   init - init a robot from Jasonfile.

   drawRobots - drawing the robot on screen with a picture.

   update - updates the robots from the list of string that have been sent from the server.

![robot png](https://user-images.githubusercontent.com/57597109/72612789-68f31600-3936-11ea-95fe-e7d494b9e0d1.jpeg)

**fruit**

fruit class implements Fruits_I.

**The class have:**

1. features:

    value - the points that fruit has.

    type - (1, -1) shows if it is a banana or an apple, a banana can be eaten if I go from the node to the low.

    pos - loction of fruit in play; 

2. Getters and setters. 

3. Function:

   init- init a robot from Jasonfile.

   drawFruits - Get a list of fruits and prints them on the graph.

   update- updates the fruits from the list of string that have been sent from the server.

   fruitEdge- Checking on which edges are the fruits in graph.

![apple](https://user-images.githubusercontent.com/57597109/72613284-c6d42d80-3937-11ea-8875-b1c7ea3fc55d.png)

![banana](https://user-images.githubusercontent.com/57597109/72613286-c76cc400-3937-11ea-83df-982acd19aa88.png)