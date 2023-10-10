After downloading and adding the plugin to the desired project, the first step will be to create a ConveyorManager blueprint class.

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/81e4f698-5c19-4ed2-bbea-cb8051d3ed17)

Inside, there will be two functions which are to override:
* Handle Dropped Items
* getItemMesh

Below is an example implementation of Get Item Mesh:

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/82a3ba5b-b3b0-4546-96c7-99f0f625b188)

The function should return the desired static mesh which will be used as a visual for a specific item while on conveyors. The "Transformation" return value is the added local transform of each instance (for example to scale down the mesh).

Handle Dropped Items is an event (no return values) which will run every time one or mode items are dropped from conveyors, which can happen when a conveyor is removed while it has items on it, or (togglable) when an item has reached the end of a conveyor. 
The event will input an array of dropped items, which include the item struct, and the location where they were dropped.

There are also 2 variables which can be changed:

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/0042ba12-5999-4eea-b9d3-8215eb812dd0)

Draw Debug Shapes can be used for debugging the conveyor network (careful: not async and it will slow down the game a lot on large networks).
Max Cycle Steps is the maximum number of steps per frame which an item can take. (Suggested to be left to default) 

Once these steps are done, just place the actor anywhere in the world and you should be good to go!
