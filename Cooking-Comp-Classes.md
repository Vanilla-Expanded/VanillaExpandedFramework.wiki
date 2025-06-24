[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Cooking-Basics)

The Cooking module of the framework has four comp classes that can be added to any item to provide special behaviours:

* [Ingested Thought From Quality](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Ingested-Thought-From-Quality): Allows you to specify different ingested thoughts depending on the quality of the ingested item
* [Maturing Alcohol](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Maturing-Alcohol): copied from CompProperties_Rotable, with a few tweaks. Instead of destroying an item when it rots, this code will swap the item for a different one.
* [Stack By Quality](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Stack-By-Quality): A comp class to make items only stack if their qualities are the same. Used for example in Vanilla Cooking Expanded to avoid cheese of different qualities stacking, and thus "ruining" the higher quality. [You can check an example here](https://github.com/juanosarg/VanillaCookingExpanded/blob/8703c73ad585166a79f9e1a1f54be216a914691c/1.2/Defs/ThingDefs_Items/Items_Cheese.xml#L42)
* CompProperties_TempTransforms: A comp class to make an item transform into a different one if a certain temperature is reached. It is used for example in Vanilla Cooking Expanded's grills, that turn into "ruined" versions of themselves if frozen, or in vanilla Brewing Expanded's Hot coffee, that turns into Iced coffee when frozen. [You can check an example here](https://github.com/juanosarg/VanillaCookingExpanded/blob/8703c73ad585166a79f9e1a1f54be216a914691c/1.2/Defs/ThingDefs_Items/Items_Grills.xml#L29)

# How do I use this code?

They are all comp classes, so you just add them in XML in the `<comps>` tag. Check any of the examples to see.