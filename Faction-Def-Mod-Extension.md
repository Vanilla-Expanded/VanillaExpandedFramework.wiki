[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Factions-Basics)

FactionDefExtension includes a lot of fields that you can add to tweak game factions

```c#
public bool hasCities = true;
public string settlementGenerationSymbol;
public string packAnimalTexNameSuffix;
public PawnKindDef strangerInBlackReplacement;
private string siegeParameterSet ="";
public SiegeParameterSetDef siegeParameterSetDef;
public List<StartingGoodwillByFaction> startingGoodwillByFactionDefs = new List<StartingGoodwillByFaction>();

public List<BiomeDef> allowedBiomes = new List<BiomeDef>();
public List<BiomeDef> disallowedBiomes = new List<BiomeDef>();
public List<Hilliness> requiredHillLevels;
public bool spawnOnCoastalTilesOnly;
public bool neverConnectToRoads;
public float minDistanceToOtherSettlements;
public bool excludeFromCommConsole;
public bool excludeFromQuests;

public List<RaidStrategyDef> allowedStrategies = new List<RaidStrategyDef>();

public ForcedFactionData forcedFactionData = new ForcedFactionData();
```

StartingGoodwillByFaction is a container class:

```c#
public FactionDef factionDef;
public IntRange startingGoodwill;
public int Min => startingGoodwill.min;
public int Max => startingGoodwill.max;
```

ForcedFactionData is also another container class:

```c#
 // World generation
 public int requiredFactionCountAtWorldGeneration = 0;
 public bool preventRemovalAtWorldGeneration = false;
 public bool displayMissingWarningIfNoFactionPresent = false;
 public string factionDisabledAtWorldGenerationMessage = null;

 // Existing games/faction discovery
 public int requiredFactionCountDuringGameplay = 0;
 public bool forceAddFactionIfMissing = false;
 public bool forcePlayerToAddFactionIfMissing = false;
 public string factionDiscoverySpecialMessage = null;
 public string factionDiscoveryFailedMessage = null;
 public float factionDiscoveryFactionCountFactor = 1f;
 // 0 or negative values will force faction discovery to use the default value.
 public int factionDiscoveryMinimumDistanceFromPlayer = -1;
```

# How to use this code?

It is a def extension, so you just add it in XML of the FactionDef in the `<modExtensions>` tag. For example, here is the extension for VFE Deserters

```xml
<modExtensions>
      <li Class="VEF.Factions.FactionDefExtension">
        <startingGoodwillByFactionDefs>
          <VFEE_Deserters>100~-100</VFEE_Deserters>
        </startingGoodwillByFactionDefs>
      </li>
</modExtensions>
```
This is the extension for the Empire in VFE Empire
```xml
<modExtensions>
      <li Class="VEF.Factions.FactionDefExtension">
            <forcedFactionData>
                <!-- World gen -->
                <requiredFactionCountAtWorldGeneration>1</requiredFactionCountAtWorldGeneration>
                <preventRemovalAtWorldGeneration>true</preventRemovalAtWorldGeneration>
                <factionDisabledAtWorldGenerationMessage>VFEE.ForcedFaction.Empire.CannotDisable</factionDisabledAtWorldGenerationMessage>

                <!-- Gameplay -->
                <requiredFactionCountDuringGameplay>1</requiredFactionCountDuringGameplay>
                <forcePlayerToAddFactionIfMissing>true</forcePlayerToAddFactionIfMissing>
                <factionDiscoverySpecialMessage>VFEE.ForcedFaction.Empire.FactionDiscoveryMessage</factionDiscoverySpecialMessage>
            </forcedFactionData>
      </li>
</modExtensions>
```

Here is the hostile hybrids in VE genetics:

```xml
<modExtensions>
	<li Class="VEF.Factions.FactionDefExtension">
		<excludeFromQuests>true</excludeFromQuests>
	</li>
</modExtensions>
```

And finally the Insect faction in VFE Insectoids 2

```xml
<modExtensions>
	<li Class="VEF.Factions.FactionDefExtension">
		<neverConnectToRoads>true</neverConnectToRoads>
		<excludeFromCommConsole>true</excludeFromCommConsole>
        </li>
</modExtensions>
```
