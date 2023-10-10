# Conveyor Manager Functions

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/6ab57039-eca0-4e88-9d79-cceb7604a92f)

## Async vs non-async
As you may notice above, most nodes have their async counter-part. It is suggested that the async nodes are used, in order to avoid crashes. Only use the normal nodes if you know what you are doing.
The "Completed" execute will run after the return values are ready to be used. **NOTE: May not be on the same frame.**

## Extract Item

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/5c3a5efa-c99f-47ec-bb7f-e8dabb3585fd)

* Location: the location where the item should be extracted from.
* Tolerance: search radius for the nearest node/item (set to a negative number for unbound)
* Force Closest: disabling it will return the first item found, while enabling it will return the closest one. Set to false for better performance, but to true for more precision.
* Node Extract: will find a node to extract from before searching for items. Can sometimes improve speed.
* Success: was an item found?
* Return Value/Item: The item which was extracted

## Get Node At Location

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/9ddd5e1a-074d-448d-aea5-3d8ff9e8579f)

Mostly for internal use. Is used within other nodes. Returns the node index.

## Insert Item

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/9895879d-bdb9-4e23-8e59-4954e82a28c2)

Insert a specified item into the conveyor system.

* Item: The item to add
* Location: the location where the item should be
* Tolerance: search radius for the nearest node/item (set to a negative number for unbound)
* Force Closest: disabling it will return the first item found, while enabling it will return the closest one. Set to false for better performance, but to true for more precision.
* Return Value: Was the item successfully added? Can return false if no node was added or if the spot is currently occupied.


## Get Item At Location

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/2f1e6a56-e10d-4d67-886f-d917563e937a)

* Location: the location where the item should be
* Tolerance: search radius for the nearest node/item (set to a negative number for unbound)
* Force Closest: disabling it will return the first item found, while enabling it will return the closest one. Set to false for better performance, but to true for more precision.
* Node Extract: will find a node to check from before searching for items. Can sometimes improve speed.
*Include Added Offset: Should the transform be global space or should it exclude the added transform specified in the getItemMesh function?
* Found/Item: The item which was found
* Item Transform: the transform of the instance on the conveyor.

## Get Save Data

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/c16dd5c4-7613-4b17-b889-76f99eae6eaf)

Returns an array of item save data which can be stored in a SaveGame object.

## Load Item Data

![image](https://github.com/Theuntextured/AsynConveyorPlugin/assets/69459631/a0621a7f-ae96-42c4-823a-90b2a04f2d63)

Loads in Items from an array of item save data structures.