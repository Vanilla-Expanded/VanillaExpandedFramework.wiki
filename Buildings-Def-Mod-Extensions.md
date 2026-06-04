[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Basics)

The Buildings module adds several def mod extensions:

* [Affected By Facilities Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/AffectedByFacilitiesExtension): extends the way buildings are affected by linkables
* [Facility Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Facility-Extension): Adds ways to tweak the way some linkables link to each other
* [Lootable Building Details](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/LootableBuilding): Used by LootableBuilding
* [Recipe Inheritance](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Recipes-Inheritance): Allows a building to inherit recipes from another building
* [Ghost Graphic Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Ghost-Graphic-Extension): change what graphic is shown for a building's ghost (it's a continuation of the now obsolete [Show Blueprint Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Show-Blueprint-Extension))
* [Gravship Launch Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/GravshipLaunchExtension): extends some behaviours related to gravship launches
* [Research Building Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/ResearchBuildingExtension): extends the behaviour of a research building
* [Studiable Building Details](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/StudiableBuilding): Used by StudiableBuilding
* [Swappable Building Details](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/SwappableBuilding): Used by SwappableBuilding

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the ThingDef of the building you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.