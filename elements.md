**robot**  ![רובוט](https://user-images.githubusercontent.com/58184656/72669418-2155b280-3a3a-11ea-9dca-3fff7f176acc.png)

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



**fruit**  ![תפוח](https://user-images.githubusercontent.com/58184656/72669469-9cb76400-3a3a-11ea-927f-8c3c7a2f4a70.png)   ![בננה](https://user-images.githubusercontent.com/58184656/72669476-b5c01500-3a3a-11ea-9083-30c5d7283d11.png)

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