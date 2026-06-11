[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Plants)

The Plants module adds two def mod extensions:

<!--* [Blooming Plant Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Blooming-plants): This is a pretty complex system that we have used for Vanilla Plants Expanded - Flowers, it allows you to create plants that enter a blooming stage during a given period, affecting their beauty.-->
* [Dual Crop Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Dual-Crop-Extension): Allows dual crops, ie crops that harvest into two different ingredients.
* [Winter Blooming Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Winter-Blooming-Extension): Configurable graphics for plants during the winter period (for example, cherry trees)
* [Sower Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/SowerExtension): Allows you to assign extra sow tags to a sower building

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the ThingDef of the plant you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.