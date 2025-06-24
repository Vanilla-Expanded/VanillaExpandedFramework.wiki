[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrains)

TerrainCompProperties_FireSpreader allows the terrain to spread fire super fast

```c#
        public int spreadTimer;
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<terrainComps>` tag of the ActiveTerrain. 

```xml
<terrainComps>
	<li Class="VEF.Maps.TerrainCompProperties_FireSpreader">
		<spreadTimer>8</spreadTimer>
	</li>		
</terrainComps>
```