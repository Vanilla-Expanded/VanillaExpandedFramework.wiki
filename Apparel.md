The Apparel module of the framework has two comp classes that can be added to any apparel item to provide special behaviours:

* [Apparel hediffs](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CompApparelHediffs): A list of hediffs that will be applied to a wearer and will be vanish as soon as the apparel with this comp is removed from the wearer.
* [Camouflage](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Camouflage): Hostile pawns that wear this apparel will have their name hidden from the player, and they cannot be manually selected while on the map.
* [Shield apparel](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Shield-apparel): Allows you to make defensive shields. Not in the sci-fi sense, but in the classical plank-of-wood defense sense
* [Switch Apparel](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Switch-Apparel): New Comp that allows switching between different apparels, but only if they have the same layers and bodypartgroups.

# How do I use this code?

They are all comp classes, so you just add them in XML in the `<comps>` tag of an appropiate hediff. Check any of the examples to see.

Inside the framework, the namespace to access all the Apparels classes is "**VEF.Apparels**"

