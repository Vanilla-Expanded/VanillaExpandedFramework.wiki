[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Things-Def-Extensions)

StuffExtension modifies the way a ThingDef is used by the game as a stuff ThingDef (for example, WoodLog is used as a Woody stuff to make Wood Table, and Wood Chairs, and etc):

```c#
public float? structureGenerationCommonalityFactor;
public float? weaponGenerationCommonalityFactor;
public float? apparelGenerationCommonalityFactor;

public float? structureGenerationCommonalityOffset;
public float? weaponGenerationCommonalityOffset;
public float? apparelGenerationCommonalityOffset;
```

# How do I use this code?

For example, this removes some of the VE Genetics animal resources from being used in generation completely:

```xml
<modExtensions>
	<li Class="VEF.Things.StuffExtension">	
		<structureGenerationCommonalityFactor>0</structureGenerationCommonalityFactor>
		<weaponGenerationCommonalityFactor>0</weaponGenerationCommonalityFactor>
		<apparelGenerationCommonalityFactor>0</apparelGenerationCommonalityFactor>
	</li>
</modExtensions>
```