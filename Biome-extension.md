Vanilla Expanded Framework has this following mod extension to manipulate biome generations. Currently it contains a terrain swap feature which used if you want to replace some terrains, like gravel or sand, during the generation and an option to skip certan gen steps like ancient debris. Example of usage:
```xml
<modExtensions>
	<li Class="VFECore.BiomeExtension">
		<terrainsToSwap>
			<li>
				<from>Gravel</from>
				<to>RG_AnimaSoilCracked</to>
			</li>
		</terrainsToSwap>
		<skipGenSteps>
			<li>ScatterRoadDebris</li>
			<li>ScatterCaveDebris</li>
			<li>AncientUtilityBuilding</li>
			<li>MechanoidRemains</li>
			<li>AncientTurret</li>
			<li>AncientMechs</li>
			<li>AncientLandingPad</li>
			<li>AncientFences</li>
			<li>AncientPipelineSection</li>
			<li>AncientJunkClusters</li>
			<li>AnimaTrees</li>
		</skipGenSteps>
	</li>
</modExtensions>
```