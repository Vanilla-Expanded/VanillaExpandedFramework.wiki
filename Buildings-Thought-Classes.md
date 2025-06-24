[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Basics)

The Furniture module of the framework includes a special ThoughtWorker that creates a Thought if a pawn is nearby a given Building

- ThoughtWorker_ThoughtFromNearbyThingDef: this class also works in tandem with a mod extension, ThoughtGiverByProximityDefExtension, to feed fields to the thoughtworker class. Example can be found [here](https://github.com/juanosarg/VanillaFurnitureExpanded-Art/blob/v1.0/1.2/Defs/ThoughtDefs/Thoughts_Memory_Special.xml)

# How do I use this code?

First of all, you'll need to add `<workerClass>VanillaFurnitureExpanded.ThoughtWorker_ThoughtFromNearbyThingDef</workerClass>` to your Thought. Then , you'll need to add a mod extension VanillaFurnitureExpanded.ThoughtGiverByProximityDefExtension, and feed it the Building that you want to be the focal point of this Thought, and the radius.