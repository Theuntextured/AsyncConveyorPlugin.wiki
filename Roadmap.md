I currently have plans to expand and improve the system as much as I can. These plans are stated below in order of importance.

# The Roadmap

## General code optimizations

While the code runs decently due to it being run off the game thread, having a very large number of items, can cause visual lag on the items on conveyors. This can be improved and I am always trying to find ways of optimizing the code, even in the smallest ways.

## Updating meshes according to visibility and distance

This change is to avoid the system from updating item instances which are not visible by the player, or which are being distance culled. At the moment, updating Hierarchical Instanced Static Mesh Components has a relatively big impact on performance, and this should reduce it significantly.

## Experiment with Niagara

Niagara particles are much faster to move around, update, add and remove, so if I could use Niagara Particles to represent items, the system would be much faster.

## Material based movement

Rather than having to update the Hierarchical Instanced Static Mesh, why not use materials to fake the movement? This obviously does not apply if the Niagara method is proven to be effective.