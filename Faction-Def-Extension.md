The `FactionDefExtension` of Vanilla Expanded Framework provides additional configurable features to faction definitions.

```csharp
public class FactionDefExtension : DefModExtension
    {
        public bool hasCities = true;
        public string settlementGenerationSymbol;
        public string packAnimalTexNameSuffix;
        public PawnKindDef strangerInBlackReplacement;
        private string siegeParameterSet;
        public SiegeParameterSetDef siegeParameterSetDef;
        public List<StartingGoodwillByFaction> startingGoodwillByFactionDefs = new List<StartingGoodwillByFaction>();

        public List<BiomeDef> allowedBiomes = new List<BiomeDef>();
        public List<BiomeDef> disallowedBiomes = new List<BiomeDef>();
    }
```

# How do I use this code?

Add the `VFECore.FactionDefExtension` Def Extension to the `FactionDef` you want to customize, and specify optional parameters as desired:

```xml
<modExtensions>
	<li Class="VFECore.FactionDefExtension">			
		<!-- Specify optional parameters here -->				
	</li>
</modExtensions>
```

# Setting initial relations between factions

This allows you to set initial goodwill values and relations between your faction and any number of `FactionDef`s. 

Possible use cases include:
* `Faction_Kingdom` and `Faction_Rebels` are mutual enemies, so even if both factions are friendly with the player, they should attack each other if their caravans happen to meet on the player colony map
* Multiple factions of the same `Faction_Republic` type are mutual rivals
* Different starting goodwill for different starting player factions/scenarios; for instance, `Faction_CatEmpire` is initially friendly with `PlayerColony`, `PlayerTribe` and `Faction_CatPlayerColony`, but extremely hostile towards `Faction_MousePlayerColony` from another mod

Details on how to specify these initial relations will be described shortly.