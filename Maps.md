![](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/blob/main/About/WikiMaps.png?raw=true)

The Maps module includes code that modifies the way maps and biomes work

* [Active Terrains](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrains), by default, terrains in RimWorld don't tick, this system changes that
* [Maps Def Classes](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Maps-Def-Classes), new defs for maps
* [Maps Def Mod Extensions](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Maps-Def-Mod-Extensions), new extensions providing new functionality for maps
* [Tile mutator workers](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Tile-mutator-workers), workers for the tile mutators added by Odyssey

# How do I use this code?

Most of the code in this module is structured in comp classes, so you just add them in XML in the <comps> tag. Examples are provided in each section.

Inside the framework, the namespace to access all the Buildings classes is "**VEF.Maps**"