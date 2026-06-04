Welcome to the Vanilla Expanded Framework wiki!

![](https://raw.githubusercontent.com/Vanilla-Expanded/VanillaExpandedFramework/main/About/Preview.png)

## REWORKING THIS AT THE MOMENT!

The Vanilla Expanded Framework is a code library that adds some shared behaviours for several of the Vanilla Expanded series of mods. We have tried to document everything and to make it as modular as possible, so you can use it as a dependency in your own mods and access all these extra behaviours.

1.6 has brought a plethora of exciting changes for the Framework, making it more performant, more accessible and overall better than it ever was. We have created a [short list of the changes here](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/16Changes), so previous users can properly update their mods.

Right now, the Vanilla Expanded Framework has all these sub-libraries, which will be explained in detail in this Wiki:

## Framework Core:

- Abilities
- Aesthetic scaling
- [Animal Behaviours](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Basics): defines code to add new behaviours to animals
- [Apparels](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Apparel): defines code handling apparel
- [Buildings](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Basics): defines code to modify the behaviour of buildings
- [Cooking](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Cooking-Basics): defines code for cooking, brewing, plants and fishing mods
- [Factions](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Factions-Basics): defines code to tweak factions present in the world
- [Genes](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Genes): defines code to add new behaviours to the genetics system added by the Biotech DLC
- [Global](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Global): code that is global or generic to the Framework, such as Toggleable patches
- [Graphics](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Graphics): defines code to modify the graphics of things in the game
- [Hediffs](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Hediffs): defines code to modify Hediffs
- [Maps](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Maps): defines code to modify the way maps work
- [Memes](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Memes): defines code to add new behaviours to the ideoligion system added by the Ideology DLC
- [OptionalFeatures](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/OptionalFeatures): a system that allows us to have parts of the Vanilla Expanded Framework that don't load unless a mod requests to load them
- [Pawns](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Pawns): defines code that modified traits, thoughts and other pawn-related stuff
- [Planet](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Planet-Basics): defines code modifying the behaviour of the world
- [Plants](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Plants): defines code modifying the behaviour of plants
- [Storyteller](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Storyteller-Basics): a bunch of classes modifying storytellers and incidents
- [Things](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Things-Basics): classes that modify things in the game
- [Weapons](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weapons-Basics): code to modify the way weapons and projectiles work in RimWorld
- [Weathers](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weathers-Basics): code related to weather

## Multi Verb Combat Framework

- [Multi Verb Combat Framework](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Multi-Verb-Combat-Framework) - MVCF: allows use of attack verbs on races, hediffs, equipment and more

## Custom Structure Generation

- [Custom Structure Generation](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Exporting-buildings) - KCSG: defines code used to generate custom structures. Can be used to generate quest sites, faction bases, biomes specific structures and world objects.

## Pipe System

- [PipeSystem](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/PipeSystem-basics): defines code used to create custom pipes net

# Legacy, removed systems, and how to swap from them:

- [Item Processor](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Item-Processor-Basics): defined code for buildings that took 1 to 3 items as input and produced an output. Obsoleted by the PipeSystem's [Advanced Resource Processors](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Advanced-Resource-Processor)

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
