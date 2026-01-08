[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Maps)

Active terrains allows you to make terrains that tick, which provides a LOT of extra functionality, such as terrains that heal pawns, terrains that set them on fire, terrains that spawn motes, terrains that push heat, etc.

Some of these were implemented on base game, but they are not very versatile.

We provide a few comps to add to terrains. They go in the `<terrainComps>` tag on an ActiveTerrain:

* [Fire Spreader](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Fire-Spreader)
* [Give Hediffs](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Give-Hediffs)
* [Glower](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Glower)
* [Healer](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Healer)
* [Heat Push](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Heat-Push)
* [Mote Spawner](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Mote-Spawner)
* [Power Trader](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Power-Trader)
* [Self Clean](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Self-Clean)
* [Temp Control](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Active-Terrain-Temp-Control)

# How do I use this code?

As an example here is the chemdrench terrain in VFE Medieval 2:

```xml
<VEF.Maps.ActiveTerrainDef ParentName="FloorBase">
    <defName>VFEM2_Chemdrench</defName>
    <label>chemdrench</label>
    <description>Rough straw matting drenched heavily in chemfuel. Ignites very easily and spreads rapidly between all connected areas.</description>
    <texturePath>Terrains/Chemdrench</texturePath>
    <pollutedTexturePath>Terrain/Surfaces/StrawMattingPolluted</pollutedTexturePath>
    <pollutionOverlayTexturePath></pollutionOverlayTexturePath>
    <pollutionColor>(1, 1, 1, 1)</pollutionColor>
    <pollutionTintColor>(1, 1, 1, 1)</pollutionTintColor>
    <edgeType>FadeRough</edgeType>
    <renderPrecedence>240</renderPrecedence>
    <burnedDef>BurnedStrawMatting</burnedDef>
    <tickerType>Normal</tickerType>
    <pathCost>3</pathCost>
    <statBases>
      <Beauty>-2</Beauty>
      <Cleanliness>-0.1</Cleanliness>
      <WorkToBuild>120</WorkToBuild>
      <FilthMultiplier>0.05</FilthMultiplier>
      <Flammability>1.5</Flammability>
    </statBases>
    <costList>
	<Hay>2</Hay>
	<Chemfuel>1</Chemfuel>
    </costList>
    <designationHotKey>Misc6</designationHotKey>
    <uiOrder>2011</uiOrder>
	<terrainComps>
		<li Class="VEF.Maps.TerrainCompProperties_FireSpreader">
			<spreadTimer>8</spreadTimer>		
		</li>		
	</terrainComps>
</VEF.Maps.ActiveTerrainDef>
```