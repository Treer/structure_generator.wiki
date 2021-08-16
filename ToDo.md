## Documentation
* All the things

## Features
* callbacks
  * on_before_place() -- returning false cancels the place. Perhaps able to request alternative prefab.
  * on_after_place()
  * on_before_build() -- returning false cancels the entire build
  * on_after_build()
* Vertically oriented connection points, allows spiral staircases, mineshafts etc.
* Restructure to allow full blueprints to be calculated before any schematic is placed
  * allows a callback to evaluate if the blueprint is good, like how Minecraft villages won't spawn if the terrain causes them to be too small.
  * allows the callback to request a new blueprint
  * Does breadth-first vs depth-first generation make any meaningful difference?
* Implement optional Foundation Layer which can be extruded to the ground. Blocked on [PR 11534](https://github.com/minetest/minetest/pull/11534)

## Bugs
* markers placed inside prefabs are exported as replaceable air. Find a way to export them as normal air