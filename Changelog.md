# v2.0.0

* Rewritten most of the plugin.
* Improved compatibility with Unreal Insights.
* Added STATGROUP_Conveyors to profile in-editor.
* Completely reworked the way items' movement is rendered. Now using material world position offset.
* Changed LOD calculations.
* Added distance and frustum culling optimizations.
* Changed where custom item data is stored.
* Changed colors in debug mode.
* Added debug strings to debug mode.
* Drastically decreased the impact on fps of the plugin.
* GetItemMesh function has been renamed to GetItemVisualInfo.
* Updated demo project.
* Improved stability.
* Unreal Engine 5.1 and 5.2 are now unsupported.

# v1.3.5

* Crash fix when calling async tasks.
* Added option to use Instanced Static Meshes rather than Hierarchical Instanced Static Meshes.

# v1.3.4

* Performance improvement by disabling conveyor item meshes affecting distance field lighting.
* Added basic support for profiling with Unreal Insights. (Disabled by default)
* Renamed FItem to FConveyorItem.
* Minor tweaks to code.

# v1.3.3

* Fixed a crash when connecting non-thread safe functions to "On Finished" on async nodes.
* Added the ability to make material overrides for items. This affects the [GetItemMesh](https://github.com/Theuntextured/AsyncConveyorPlugin/wiki/1.-First-Steps#get-item-mesh) function.

# v1.3.2

* Made Conveyor component's properties expose on spawn, making it possible to add it via blueprint. This will make it possible to have conveyors with custom shapes which are defined during runtime. Similar to how Satisfactory's conveyors work.

# v1.3.1

* Added control over whether the rotation of the items follow the direction of motion or if it is constant.
* Added new Showcase

# v1.3.0

* Added the ability to make connections between nodes follow a spline causing items move along a spline. ([Documentation](https://github.com/Theuntextured/AsyncConveyorPlugin/wiki/3.-Conveyor-Component#splines-from-version-v130))
* Added a [VectorTolerance](https://github.com/Theuntextured/AsyncConveyorPlugin/wiki/1.-First-Steps#variables) float property to the Conveyor Manager.

# v1.2.0

* Fixed AsyncGetItemAtLocation transform output always being a zero Transform
* Improved mergers, making them round-robin where possible
* Improved stability
* Minor bug fixes

# v1.1.0

* Fixed bug where splitters would jam the system if one output was full.
* Fixed bug where multiple items would try to merge at once, causing strange teleporting effects.
* Removed GetNodeAtLocation blueprint function (and its async variant).
* Optimized finding nodes by providing a conveyor component as a parameter.
* Fixed AsyncGetItemAtLocation

# v1.0.1

* Released publicly.