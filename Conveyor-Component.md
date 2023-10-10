![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/ffd57d57-afee-40f4-baca-335bd945d322)

## What is it?

The conveyor component can be added to any actor and it allows it to have conveyor belt functionality.

## Setting It Up

After adding the component to an actor, it is suggested that in the construction script of the actor you add the following piece of blueprint:

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/8b631fca-eb73-4b05-aea3-67990b4ab428)

Where "Debug" is a new boolean. This will allow for the visualization of the nodes which you are to add.

In the Details panel, you can find the following section:

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/42774115-64c9-4c61-a63a-b90c7d5b43d8)

* Speed: the speed of the items on the belt (measured in Unreal units / second) - can be negative.
* Item spacing: The minimum spacing between items on a belt.
* Drop Items at End of Belt: Should items get dropped if they reach the end of a conveyor line? (Implementation of dropping in the conveyor manager)

Finally, Nodes is a bit more complex:

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/d96bf451-af32-413a-9203-be98cd54a33f)

In the image, you can see an example for a simple flat conveyor, which can then be visualized as follows:

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/18ae1e43-85f0-44b8-85d8-210874353e42)

Each item in the Nodes array represents the location of each node (blue sphere) and the indices of the connections it leads to. The index refers to the array you are currently modifying.

# Functions & Properties

## Functions

### Set Speed & Set Spacing

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/a80b9645-cca4-4815-88ff-e2b80266bd27)

These nodes allow you to change the speed of the conveyor during runtime after the belt has been placed.

### Draw Debug Shapes

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/772c5856-9281-4336-b807-bff9dc84205f)

Allows you to visualize the nodes in the conveyor.

## Properties

### Manager

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/1590d58b-b1b0-44f8-b633-d525f7663004)

The conveyor manager it is linked to.