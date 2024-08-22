Top Tips to keep SE performant:

1.  **Skip the air vent!**  Airtightness checks can be extremely expensive, and start happening as soon as a grid has an air vent on it (regardless if on or off).  On small or combat ships airtightness is typically unnecessary, so save quite a few cycles and directly plumb O2 to your cockpit and skip the vent.

2.  **Conveyor junctions are bad.**  Use as few as possible and use tees, elbows, or crosses where possible.  Each "face" of a conveyor junction (or any conveyor part that isn't a plain tube) has a cost associated since SE checks all of those when refreshing and updating certain aspects of the grid.  Capping those open faces doesn't alter the fact they would be checked.

3.  **Use long conveyors.**  Although straight conveyors (or corners) are decently performant, a 50 block string of them eats a lot more resources than say 2 conveyors that are 25 blocks long each.

4.  **Minimize programmable blocks.**  Sure it's extra work to put all of your scripts into one, but for _each_ PB there are a significant amount of preparatory actions SE will take before and after the PB runs Main() stuff.  These costs are outside the internal run profiler and are not captured with PBLimiter, and will stack with each additional PB on a grid.

5.  **Limit "fake" fatblocks.**  SE and many mods look at the fatblocks list on a grid, and some silly things will end up on that list like beams or panels.  This is because Keen treats slim-only blocks (vanilla armor, with bones) differently and uses a non-null fatblock attached to those slims to differentiate them.  Sadly this means a lot of cool decor stuff without functional bits (like lights or emissives) are also actually fat blocks and increase the load of any updates/iterations done by SE or mods.

6.  **Hold the door!**  Doors, hangar doors, and gates can really drag down performance for two reasons.  First is the checks for a character to prevent being squished have an overly large radius and can trigger if you are even near a grid with a door.  They also check constantly- not just when a door is closing.  Secondly they have subparts with collisions (the door leaves themselves).  Each one of those comes with a cost to update them.  For example a single gate has 2 subparts.  3 hangar door blocks provide about the same clear space as a gate, but have 3 subparts each for a total of 9.  So a single gate has significantly less impact than 3 hangar door blocks.

7.  **Wrangle your own ore**  Refineries will pull from the first stack of the closest cargo.  Use this to set up how you want ore to be processed and there's practically zero need for any management stuff to babysit it.

8.  **Aggregate cargo/functional blocks**  Every functional block has some cost attached to running it.  For example a small or large reactor are the same under the hood, but having 9 small reactors is 9x the cost for the single large reactor that could be doing the same job.  The same logic applies across the board for any blocks with smaller or larger options, like tanks or cargo.

9.  **Go green, nuclear green** Wind turbines do 9 raycasts to check for nearby obstructions, and solar panelss constantly have to figure sun angle for output power %.  You'd think these would be fairly infrequent checks... but they're not.  There's significantly more processing cost for solar panels and wind turbines compared to an equivalent output of reactors.  Understandably this might be scenario driven, but if you _need_ a farm with a hundred or more turbines it might be time to look for mod options for larger/more expensive turbines.

10.  **Love it or hate it, but use WeaponCore** Vanilla turret aiming is... abysmal.  Each turret checks in a sphere around it for potential targets, and the performance cost of the way Keen does it means the cost is directly tied to the volume checked.  This is actually why Keen chose not to bump up turret ranges- their own testing showed it to be unsatisfactory.  Vanilla idle movement is synchronized, adding a significant network and processing load per turret in play.

11.  **Use Automation blocks sparingly** The automation flight control block can only turn or thrust per tick, leading to a lot of jamming throttles on/off or gyro changes.  Each of those significant changes is a synchronized event, so the bang-bang nature of the flight control block can generate a lot of network traffic as it bumbles through flying.
