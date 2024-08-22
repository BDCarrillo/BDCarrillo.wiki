Top Tips to keep SE performant:

1.  **Skip the air vent!**  Airtightness checks can be extremely expensive, and start happening as soon as a grid has an air vent on it (regardless if on/off).  On small or combat ships airtightness is typically unnecessary, so save a few cycles and directly plumb O2 to your cockpit and skip the vent.

2.  **Conveyor junctions are bad.**  Use as few as possible and use tees, elbows, or crosses where possible.  Each "face" of a conveyor junction (or any conveyor part that isn't a plain tube) has a cost associated since SE checks all of those when refreshing and updating certain aspects of the grid.

3.  **Use long conveyors.**  Although straight conveyors (or corners) are decently performant, a 50 block string of them eats a lot more resources than say 2 conveyors that are 25 blocks long each.

4.  **Minimize programmable blocks.**  Sure it's extra work to put all of your scripts into one, but for _each_ PB there are a significant amount of preparatory actions SE will take before and after the PB runs Main() stuff.  These costs are outside the internal run profiler and are not captured with PBLimiter, and will stack with each additional PB on a grid.

5.  **Limit "fake" fatblocks.**  SE and many mods look at the fatblocks list on a grid, and some silly things will end up on that list like beams or panels.  This is because Keen treats slim-only blocks differently (vanilla armor, with bones) and uses a non-null fatblock attached to those slims.  Sadly this means a lot of cool decor stuff without functional bits (like lights or emissives) are actually fat blocks and increase the load of any updates/iterations done by SE or mods.

6.  
