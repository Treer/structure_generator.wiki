## Concepts
### Prefabs vs Decorations
Prefabs and Decorations are almost the same thing - most code doesn't care whether something is a prefab or a decoration. The difference is that prefabs can't overlap with other prefabs, whereas no collision detection is run with decorations.

### Connection points

## Scaffolding

## Procedural generation

## Integrating these structures into mapgen
I haven't got this far yet, but be my guest and show us your solutions. (I'm still working on improving the procedural generation)

## Hacking at the edges

I don't know what an ideal size for schematics is, it might be one per room like in the demo, or perhaps each room is built out of 8 corner prefabs, entranceway prefabs, and wall and floor prefabs (I think the infinite-[roomgen](https://forum.minetest.net/viewtopic.php?t=13952) mod is like this).

A room could specify the position and rotation of each of these pieces in its list of decorations, perhaps the room doesn't even have its own  schematic - note that the prefab definitions specify the size, independently of containing a schematic.

