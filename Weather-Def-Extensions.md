[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weathers-Basics)

The Weathers module of Vanilla Expanded Framework adds several Def Extensions:

* [Weather Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/WeatherExtension): simple extension that disables a weather from ever popping up randomly
* [Weather Effects Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/WeatherEffectsExtension): allows you to add new effects to weathers
* [Weather Letter Extensions](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/WeatherLetterExtensions): modifies the way letters are produced for weathers
* [Weather Overlay Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/WeatherOverlayExtension): extends behaviour of weather overlays

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the WeatherDef of the weather you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.