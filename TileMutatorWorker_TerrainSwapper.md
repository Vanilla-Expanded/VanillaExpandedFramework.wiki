[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Tile-mutator-workers)

TileMutatorWorker_TerrainSwapper allows you to add a worker to a tile mutator that swaps an existing terrain in the map for a different one

If you don't also define a TileMutatorExtension this worker does nothing and probably spews errors. TileMutatorExtension requires an optional feature to be toggled, learn how here: [OptionalFeatures](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/OptionalFeatures)

# How do I use this code?

Tile mutator workers are added to the `<workerClass>` tag of the TileMutatorDef you want to add them to.

For example, on Alpha Biomes' "oversaturated soil" tile mutator:

```xml
<workerClass>VEF.Maps.TileMutatorWorker_TerrainSwapper</workerClass>
```

And then:

```xml
<modExtensions>
	<li Class="VEF.Maps.TileMutatorExtension">
		<terrainToSwap>AB_FertileGrassyFlowerySoil</terrainToSwap>
		<terrainToSwapTo>AB_FertileGrassyFlowerySoil_Oversaturated</terrainToSwapTo>
	</li>
</modExtensions>
```
