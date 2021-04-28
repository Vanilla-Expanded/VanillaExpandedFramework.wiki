CompGasProducer makes an animal change graphic when it steps on some terrains

        //CompGraphicByTerrain changes a creature's graphic depending on the terrain it is positioned at

        public string suffix = "_Hidden";
        public List<string> terrains = null;
        public int changeGraphicsInterval = 240;
        public string dessicatedTxt = "";
        public string hediffToApply = "";

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this allows the Sand Prowler in Alpha Animals to look like it's submerged in sand

```
<comps>
	<li Class="AnimalBehaviours.CompProperties_GraphicByTerrain">
		<suffix>_Hidden</suffix>
		<changeGraphicsInterval>240</changeGraphicsInterval>
		<dessicatedTxt>Things/Pawn/Animal/AA_SandProwler/AA_Dessicated_SandProwler</dessicatedTxt>
		<terrains>
			<li>Sand</li>
			<li>SoftSand</li>
			<li>AA_FertilizedSand</li>
			<li>AA_SuperiorFertilizedSand</li>
			<li>AB_ForsakenSand</li>
			<li>AB_FineForsakenSand</li>
			<li>AB_FineSand</li>
			<li>GU_AlienSandFine</li>
			<li>AB_GrassySand</li>
		</terrains>
		<hediffToApply>AA_BurrowingUnderSand</hediffToApply>
	</li>
</comps>
```