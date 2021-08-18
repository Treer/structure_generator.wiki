## Concepts
I'm trying to use similar language to [this video](https://www.youtube.com/watch?v=rfKcpp8UDQ0), since I'll never make a video that detailed myself.

### Prefabs
### Connection Points
### Prefabs vs Decorations
Prefabs and Decorations are almost the same thing and most code doesn't differentiate. The difference is that prefabs can't overlap with other prefabs, whereas no collision detection is run with decorations.

Call `structGenLib.register_prefabType_as_decoration(<prefabType>)` to tell the generator that a type of prefab is a decoration.

The `decorationPoints` list in a prefab definition lets you keep decorations listed seperately from the `connectionPoints` list.

Other minor differences:
* A decoration doesn't have to specify any connection points, in which case its center-bottom coordinate will be considered its connection point and it is compatible with any connectionType.
* `validPrefabs = prefabType.all` will contextualize "all" to mean "all prefabs" or "all decorations", depending on whether the connection point is a decoration point

### Connection points

## Scaffolding

## Procedural generation

## Integrating these structures into mapgen
I haven't got this far yet, but be my guest and show us your solutions. (I'm still working on improving the procedural generation)

## Hacking at the edges

### Schematics everywhere
I don't know what an ideal size for schematics is, it might be one per room like in the demo, but perhaps each room is better built out of 8 corner prefabs, entranceway prefabs, and wall and floor prefabs (I think the infinite-[roomgen](https://forum.minetest.net/viewtopic.php?t=13952) mod works like this).

A room could specify the position and rotation of each of these pieces in its decorationList, perhaps the room doesn't even have its own  schematic - note that the prefab definitions specify their size, independently of containing a schematic.

### Schematics nowhere
By not having a schematic and hooking the `on_after_place()` callback instead (once it's implemented), a room could be constructed fully procedurally from Lua code - Schematics optional. This would allow dynamic rooms and some fancy tricks for integrating with the surrounding landscape. Dungeon entranceway prefabs positioned intelligently at the base of cliffs for example.

