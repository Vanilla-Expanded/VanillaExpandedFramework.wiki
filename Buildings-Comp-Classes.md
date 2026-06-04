[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Basics)

The Furniture module of the framework has several comp classes that can be added to any Building to provide special behaviours:

- [Bouncing Arrow](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Bouncing-Arrow): Displays a bouncing arrow over the building
- [Building Calls](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Building-Calls): Makes a building produce periodic noises, like some animals do in base game
- [Configurable Spawner](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Configurable-Spawner): A slightly more configurable version of the base game spawner
- [Custom Cause Hediff AoE](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Custom-Cause-Hediff-AoE): Roughly based off of CompCauseHediff_AoE, however it's changed to fit our needs, as well as making it possible to modify if further with subclasses
- [Customizable Graphic](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Customizable-Graphic): Allows the building graphic to be customizable via menu
- [Dual refuelable](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Dual-refuelable): Allows the building to have a secondary fuel that it needs to function
- [Extended Biosculpter Pod](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Extended-Biosculpter-Pod): extends behaviour of the biosculpter pod
- [Extended Schedule](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Extended-Schedule): A more configurable version of base game's CompSchedule
- [Jammed Airlock](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Jammed-Airlock): Adds doors that need to be unjammed by colonists to be opened
- [Mountable on Wall](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Mountable-on-Wall): Adds buildings that need to be over a wall, without them needing to be wall attachments like wall lights
- [Random Building Graphic](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Random-Building-Graphic): Allows random building graphics, even for Graphic_Multi. 
- [Rock Spawner](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Rock-Spawner): Simple code for an auto-drill that just selects rocks from the biome it is in.
- [Select Building Behind](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Select-Building-Behind): Adds a command button (called gizmos in the code) to the Building that allows the player to deselect it and select another building that is in the same tile. 
- [Spawn Other Building When Powered](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Spawn-Other-Building-When-Powered): A comp class to detect whether this Building is powered (and flicked ON) and then spawn a different Building on top of it.
- [Stats When Powered](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Stats-When-Powered): A comp class to have a building change stats when powered
- [Throw Mote](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Throw-Mote): A comp class to make the building throw motes

# How do I use this code?

They are all comp classes, so you just add them in XML in the `<comps>` tag. Check any of the examples to see.