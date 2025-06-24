[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Cooking-Basics)

The Cooking module of the framework has a single mod extension:

* [Recipe Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Recipe-Extension): Allows you to make recipes detailing a list of ingredients with categories, and items chosen in those categories need to be distinct

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the ThingDef of the building you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.