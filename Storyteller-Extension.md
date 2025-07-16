[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Storyteller-Def-Extensions)

StorytellerDefExtension adds a few fields to customize storytellers:

```c#
public RaidRestlessness raidRestlessness;
public StorytellerThreat storytellerThreat;
public IncidentSpawnOptions incidentSpawnOptions;
```

Each one of these is a container class:

- RaidRestlessness:

```c#
public int startAfterTicks;
public ThoughtDef thoughtDef;
```

Note that the raid restlessness mechanic will need a ThoughtDef with a worker, [like this](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/blob/5530eb73d15bf9b6bbaa70a57be62e26311e390d/Source/VEF/Storyteller/ThoughtWorkers/ThoughtWorker_RaidRestlessness.cs#L4)

- StorytellerThreat:

```c#
public IntRange naturallGoodwillForAllFactions;
public int disableThreatsAtPopulationCount;
public float allDamagesMultiplier;
public List<string> goodIncidents = new List<string>();
public IntRange? raidWarningRange;
```

- IncidentSpawnOptions:

```c#
public bool alliesReduceThreats;
public bool alliesIncreaseGoodIncidents;

public bool enemiesReduceThreats;
public bool enemiesIncreaseGoodIncidents;

public List<string> goodIncidents = new List<string>();
public List<string> negativeIncidents = new List<string>();
public List<string> neutralIncidents = new List<string>();
```

# How do I use this code?

For example, this was the mod extension in Igor Invader in VFE - Mechanoids:

```xml
<modExtensions>
	<li Class="VEF.Storyteller.StorytellerDefExtension">
		<storytellerThreat>
			<naturallGoodwillForAllFactions>-100~-100</naturallGoodwillForAllFactions>
			<disableThreatsAtPopulationCount>1</disableThreatsAtPopulationCount>
			<allDamagesMultiplier>2</allDamagesMultiplier>
			<raidWarningRange>30000</raidWarningRange>
			<goodIncidents>
				<li>ResourcePodCrash</li>
				<li>PsychicSoothe</li>
				<li>SelfTame</li>
				<li>AmbrosiaSprout</li>
				<li>FarmAnimalsWanderIn</li>
				<li>WandererJoin</li>
				<li>RefugeePodCrash</li>
				<li>ThrumboPasses</li>
				<li>MeteoriteImpact</li>
				<li>WildManWandersIn</li>
			</goodIncidents>
		</storytellerThreat>
	</li>
</modExtensions>
```

Similarly, this was Freya Fierce in VFE Vikings:

```xml
<modExtensions>
	<li Class="VEF.Storyteller.StorytellerDefExtension">
		<raidRestlessness>
			<startAfterTicks>3600000</startAfterTicks> <!-- 1 year -->
			<thoughtDef>VFEV_RaidRestlessness</thoughtDef>
		</raidRestlessness>
	</li>
</modExtensions>
```