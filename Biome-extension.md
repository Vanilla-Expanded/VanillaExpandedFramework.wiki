Vanilla Expanded Framework has this following mod extension to manipulate biome generations. Currently it contains only terrain swap feature which used if you want to replace some terrains, like gravel or sand, during the generation. Example of usage:
```xml
<modExtensions>
	<li Class="VFECore.BiomeExtension">
		<terrainsToSwap>
			<li>
				<from>Gravel</from>
				<to>RG_AnimaSoilCracked</to>
			</li>
		</terrainsToSwap>
	</li>
</modExtensions>
```