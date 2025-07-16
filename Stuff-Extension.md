[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Things-Def-Extensions)

VEF Framework provides you with a way to manage commonality of stuff materials as you want for structure, weapon and apparel generations currently. It's done via a mod extension, StuffExtension:

```c#
public float? structureGenerationCommonalityFactor;
public float? weaponGenerationCommonalityFactor;
public float? apparelGenerationCommonalityFactor;

public float? structureGenerationCommonalityOffset;
public float? weaponGenerationCommonalityOffset;
public float? apparelGenerationCommonalityOffset;
```

Offset values allow you to offset the default commonality value that the game has for the given material. Factor fields are used to multiply on the default commonality value. You can combine both fields and offset values will be calculated first and then factor values.

All the provided fields are optional. You can omit any fields that you do not want to set.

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