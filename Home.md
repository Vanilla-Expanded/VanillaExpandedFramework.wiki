Welcome to the Vanilla Expanded Framework wiki!

![](https://raw.githubusercontent.com/Vanilla-Expanded/VanillaExpandedFramework/main/About/Preview.png)

The Vanilla Expanded Framework is a code library that adds some shared behaviours for several of the Vanilla Expanded series of mods. We have tried to document everything and to make it as modular as possible, so you can use it as a dependency in your own mods and access all these extra behaviours.

1.6 has brought a plethora of exciting changes for the Framework, making it more performant, more accessible and overall better than it ever was. We have created a [short list of the changes here](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/16Changes), so previous users can properly update their mods.

Right now, the Vanilla Expanded Framework has all these sub-libraries, which will be explained in detail in this Wiki:

- VFE Core: defines code shared by the Vanilla Factions Expanded series of mods
- [Item Processor](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Item-Processor-Basics): defines code for buildings that take 1 to 3 items as input and produce an output
- [Multi Verb Combat Framework](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Multi-Verb-Combat-Framework) - MVCF: allows use of attack verbs on races, hediffs, equipment and more
- [Animal Behaviours](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Basics): defines code to add new behaviours to animals
- [Genes](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Genes): defines code to add new behaviours to the genetics system added by the Biotech DLC
- [Apparel](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Apparel): defines code handling apparel
- [Cuisine](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Cuisine-Basics): defines code for cooking, brewing, plants and fishing mods
- [Furniture](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Furniture-Basics): defines code shared by the Vanilla Furniture Expanded series of mods
- [Plants](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Plants): defines code shared by the Vanilla Plants Expanded series of mods
- [Custom Structure Generation](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Exporting-buildings) - KCSG: defines code used to generate custom structures. Can be used to generate quest sites, faction bases, biomes specific structures and world objects.
- [PipeSystem](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/PipeSystem-basics): defines code used to create custom pipes net

# How do I use the framework itself?

First of all, you'll need to add the framework as a dependency. You do this by adding this to your mod's about.xml file:

```xml
<modDependencies>
  <li>
    <packageId>OskarPotocki.VanillaFactionsExpanded.Core</packageId>
    <displayName>Vanilla Expanded Framework</displayName>
    <steamWorkshopUrl>https://steamcommunity.com/workshop/filedetails/?id=2023507013</steamWorkshopUrl>
    <downloadUrl>https://github.com/Vanilla-Expanded/VanillaExpandedFramework</downloadUrl>
  </li>
</modDependencies>
```

It is also recommended that you add in Steam this framework mod to your list of Required Items.

Then, you'll need to link the classes you want to use from your mod's XML code. Each class has a different way to use them, so we have divided this wiki into different pages explaining how to use most of them.
