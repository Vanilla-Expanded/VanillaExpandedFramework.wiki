Welcome to the Vanilla Expanded Framework wiki!

![](https://i.imgur.com/bVf30tE.jpg)

The Vanilla Expanded Framework is a code library that adds some shared behaviours for several of the Vanilla Expanded series of mods. We have tried to document everything and to make it as modular as possible, so you can use it as a dependancy in your own mods and access all this extra behaviours.

Right now, the Vanilla Expanded Framework has all these sub-libraries, which will be explained in detail in this Wiki:

- [Item Processor](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Item-Processor-Basics): defines code for buildings that take 1 to 3 items as input and produce an output
- [Cuisine](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Cuisine-Basics): defines code for cooking, brewing, plants and fishing mods

# How do I use the framework?

First of all, you'll need to add the framework as a dependancy. You do this by adding this to your mod's about.xml file:

`<modDependencies>`
		`<li>`
			`<packageId>brrainz.harmony</packageId>`
			`<displayName>Harmony</displayName>`
			`<steamWorkshopUrl>steam://url/CommunityFilePage/2009463077</steamWorkshopUrl>`
			`<downloadUrl>https://github.com/pardeike/HarmonyRimWorld/releases/latest</downloadUrl>`
		`</li>`
		`<li>`
			`<packageId>OskarPotocki.VanillaFactionsExpanded.Core</packageId>`
			`<displayName>Vanilla Expanded Framework</displayName>`
			`<steamWorkshopUrl>https://steamcommunity.com/workshop/filedetails/?id=2023507013</steamWorkshopUrl>`
			`<downloadUrl>https://github.com/AndroidQuazar/VanillaExpandedFramework</downloadUrl>`
		`</li>`
	`</modDependencies>`
