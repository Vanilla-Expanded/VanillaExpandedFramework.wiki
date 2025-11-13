[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Things-Basics)

The Things module adds a couple def mod extensions:

* [Stuff Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Stuff-Extension): tweaks the way a ThingDef is used as a stuff
* [ThingDef Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/ThingDef-Extension): a catch-all extension that covers a lot of tweaks

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the ThingDef you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.