## Documentation
* [ ] All the things

## Features
* [ ] Create some sort of on_generated() implementation that picks locations and will queue a build invocation once the aera is emerged. (or perhaps even one that adds structures to maps which are already emerged? e.g. maintain some metadata about which positions have been built, and queue builds in areas even if they are emerged - could be dangerous though)
* [ ] remove singular registered_prefabs list, so a single lua file can build more than one type of structure.
* [ ] Add optional generation limit to prefabs, allowing rooms which can only appear once per structure.
* [x] support specifying a probability of 0 in validPrefabs, so you can go `{ [prefabType.all] = 1, [deadend] = 0 }`
* [x] Make sure prefabs don't need to contain a schematic (see [[Documentation#hacking-at-the-edges]] for why that's useful)
* [ ] Add callbacks
  * on_before_place() -- returning false cancels the place. Perhaps able to specify alternative prefab.
  * on_after_place()
  * on_before_build() -- returning false cancels the entire build
  * on_after_build()
  * on_get_validPrefabs() -- pass the recursion number / percentage, so corridor chances can be lowered near the end of the limit
* [ ] Restructure to allow full blueprints to be calculated before any schematic is placed
  * allows place_schematic()s to be staggered over many game ticks to avoid lag
  * allows a callback to evaluate if the blueprint is good, like how Minecraft villages won't spawn if the terrain causes them to be too small.
  * allows the callback to request a new blueprint
  * Does breadth-first vs depth-first generation make any meaningful difference? Depth first probably means more variance in path length, as the first path can only collide with itself.
* [ ] Implement optional Foundation Layer which can be extruded to the ground. Blocked on [PR 11534](https://github.com/minetest/minetest/pull/11534)
* [x] ~~Vertically oriented connection points, allows spiral staircases, laddershafts etc.~~ Marked off as probably not needed any more as tags mean it can be bodged with existing connection point functionality and each prefab having a tag to say whether it's the top prefab or bottom prefab (each connection point only allows the appropriate tag). For multi-level towers you'd need to alternate between 2 connection point types.
* [ ] Symmetry value for connection points. Only needed for vertically oriented connection points, or if reflecting schematics is possible. I guess decorations could benefit.
* [ ] Is it possible to specify which blocks should NOT have their facedir rotated when a schematic rotates - it can mess up the tessellation of textures when a rotated prefab sits next to one of another orientation.
* [x] Add a tags field to Prefabs, and have validPrefabs check for tags as well. Replace prefabType?
* [ ] Find a way for people to not have to duplicate the same validPrefabs list for every doorway in a prefab?
* [ ] Optional boundary, so generation could be limited to the size of a chunk?
* [ ] Integrate with treasure mods for populating treasure chests
* [ ] Support a node-replacements table when loading a schematic
* [ ] Mirror-x and Mirror-z marker nodes, to add support for mirrored schematics in the export routine, since place_schematic doesn't support it and the cache would break the feature unless mirrors have a different filename.

## Bugs
* [ ] markers placed inside prefabs are exported as replaceable air. Find a way to export them as normal air, or as whatever type of air is next to them.
* [x] recursion limit can prevent rooms being decorated