[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrains)

TerrainCompProperties_PowerTrader allows the terrain to produce or consume power

```c#
        public float basePowerConsumption;
        public bool ignoreNeedsPower;
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<terrainComps>` tag of the ActiveTerrain. 

```xml
<terrainComps>
	<li Class="VEF.Maps.TerrainCompProperties_PowerTrader">
		<ignoreNeedsPower>true</ignoreNeedsPower>
		<basePowerConsumption>-100</basePowerConsumption>
	</li>		
</terrainComps>
```