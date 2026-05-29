[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Maps-Basics)

The Maps module adds several def mod extensions:

* [Map Condition Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/MapConditionExtension): Provides new functionality for map conditions
* [Roof Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/RoofExtension): Provides new roof functionality
* [Tile Mutator Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/TileMutatorExtension): Provides new functionality for Odyssey's tile mutators. **IMPORTANT**: This requires a feature to be toggled, learn how here: [OptionalFeatures](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/OptionalFeatures)
* [World Object Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/WorldObjectExtension): Provides new functionality for world objects

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the def you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.