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

Add the `VFECore.FactionDefExtension` Def Extension to the `FactionDef` you want to customize, and specify the optional parameters as desired:

```xml
<modExtensions>
	<li Class="VFECore.FactionDefExtension">			
		<!-- Specify optional parameters here -->				
	</li>
</modExtensions>
```