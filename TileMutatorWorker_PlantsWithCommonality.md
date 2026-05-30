[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Tile-mutator-workers)

TileMutatorWorker_PlantsWithCommonality allows you to add a worker to a tile mutator that spawns plants weighted by a commonality value

If you don't also define a TileMutatorExtension this worker does nothing and probably spews errors. TileMutatorExtension requires an optional feature to be toggled, learn how here: [OptionalFeatures](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/OptionalFeatures)

# How do I use this code?

Tile mutator workers are added to the `<workerClass>` tag of the TileMutatorDef you want to add them to.

For example, on Vanilla Landmarks Expanded's "wild cereals" tile mutator:

```xml
<workerClass>VEF.Maps.TileMutatorWorker_PlantsWithCommonality</workerClass>
```

And then:

```xml
<modExtensions>
	<li Class="VEF.Maps.TileMutatorExtension">
		<plantDefsWithCommonality>
			<li>
				<plantDef>VCE_Buckwheat</plantDef>
				<commonality>0.25</commonality>
			</li>
			<li MayRequire="VanillaExpanded.VCookE">
				<plantDef>VCE_Barley</plantDef>
				<commonality>0.25</commonality>
			</li>
			<li MayRequire="VanillaExpanded.VCookE">
				<plantDef>VCE_Sorghum</plantDef>
				<commonality>0.25</commonality>
			</li>					
			<li MayRequire="VanillaExpanded.VCookE">
				<plantDef>VCE_Oats</plantDef>
				<commonality>0.25</commonality>
			</li>		
		</plantDefsWithCommonality>
	</li>
</modExtensions>
```
