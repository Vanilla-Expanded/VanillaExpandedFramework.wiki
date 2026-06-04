![](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/blob/main/About/WikiApparel.png?raw=true)

# Comp classes

The Apparel module of the framework has several comp classes that can be added to any apparel item to provide special behaviours:

* [Apparel hediffs](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CompApparelHediffs): A list of hediffs that will be applied to a wearer and will be vanish as soon as the apparel with this comp is removed from the wearer.
* [Camouflage](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Camouflage): Hostile pawns that wear this apparel will have their name hidden from the player, and they cannot be manually selected while on the map.
* [Shield apparel](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Shield-apparel): Allows you to make defensive shields. Not in the sci-fi sense, but in the classical plank-of-wood defense sense
* [Shield bubble](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Shield-bubble): Allows you to make sci-fi shields on apparel that protect against damage
* [Switch Apparel](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Switch-Apparel): New Comp that allows switching between different apparels, but only if they have the same layers and bodypartgroups.

# Def Extensions

The Apparel module of the framework has a single def extension that can be added to any apparel item to provide special behaviours:

* [ApparelExtension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/ApparelExtension): Lots of smaller additions for apparel

# How do I use this code?

Comp classes are added in XML in the `<comps>` tag of an appropriate item. Check any of the examples to see.

Def extensions need to be added to the `<modExtensions>` tag of an appropriate item. Check any of the examples to see.

Inside the framework, the namespace to access all the Apparels classes is "**VEF.Apparels**"

