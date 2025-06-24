[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrains)

TerrainCompProperties_HeatPush allows the terrain to push heat (can be negative)

```c#
        public float pushAmount;
        public int targetTemp = 5000;
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<terrainComps>` tag of the ActiveTerrain. 

```xml
<terrainComps>
	<li Class="VEF.Maps.TerrainCompProperties_HeatPush">
		<pushAmount>25</pushAmount>
	</li>		
</terrainComps>
```