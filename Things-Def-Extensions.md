[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Things-Basics)

The Things module adds a couple def mod extensions:

* [Recipe Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Recipe-Extension): Allows you to make recipes detailing a list of ingredients with categories, and items chosen in those categories need to be distinct, as well as a way to craft with stone chunks
* [Stuff Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Stuff-Extension): tweaks the way a ThingDef is used as a stuff
* [ThingDef Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/ThingDef-Extension): a catch-all extension that covers a lot of tweaks

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the ThingDef you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.