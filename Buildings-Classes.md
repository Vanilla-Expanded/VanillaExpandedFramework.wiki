[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Basics)

The Buildings module of Vanilla Expanded Framework adds several classes inheriting from the base game Building class:

* [LootableBuilding](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/LootableBuilding): creates lootable buildings that use base game IOpenable interface, which automatically handles the gizmo, the workgivers, the jobdrivers, etc 
* [LootableBuilding_Custom](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/LootableBuilding_Custom): creates lootable buildings that don't use base game IOpenable interface
* [StudiableBuilding](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/StudiableBuilding): creates buildings that colonists can investigate and study
* [SwappableBuilding](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/SwappableBuilding): creates buildings that can be swapped via code into another building

# How do I use this code?

Classes can just be specified by placing it in the `<thingClass>` tag of the ThingDef:

```xml
<thingClass>VEF.Buildings.LootableBuilding</thingClass>
```