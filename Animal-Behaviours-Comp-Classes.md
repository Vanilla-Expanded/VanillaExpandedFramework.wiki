The AnimalBehaviours module of the framework has A LOT of comp classes that can be added to any animal to provide special behaviours:

<!--* CompProperties_MaturingAlcohol: copied from CompProperties_Rotable, with a few tweaks. Instead of destroying an item when it rots, this code will swap the item for a different one. For example, it is used with Vanilla Brewing Expanded Ambrosia mush to turn it into Ambrandy must. [You can check an example here](https://github.com/juanosarg/VanillaBrewingExpanded/blob/6d4844d8e7990b2e804aba78a287dbc2a499adc7/1.2/Defs/ThingDefs_Items/Items_Musts.xml#L58).-->


# How do I use this code?

They are all comp classes, so you just add them in XML in the `<comps>` tag. Check any of the examples to see.