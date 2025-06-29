[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Pawns)

The Pawns module of the framework has a few def mod extensions:

* [PawnKindDef Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/PawnKindDef-Extension): A couple fields to modify some PawnKindDef stuff
* [Thought Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Thought-Extension): An extension modifying the way a Thought works
* [Trait Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Trait-Extension): An extension modifying the way Traits work

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the ThingDef of the building you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.