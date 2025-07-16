[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Storyteller-Basics)

The Storyteller module adds several def mod extensions:

* [Incident Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Incident-Extension): tweaks incidents
* [Storyteller Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Storyteller-Extension): tweaks storytellers
* [Unique Character Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Unique-Character-Extension): Used to create unique characters

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the incident or storyteller you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.