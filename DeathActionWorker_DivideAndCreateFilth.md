[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Death-Action-Classes)

DeathActionWorker_DivideAndCreateFilth is like Anomaly's class that causes a Trispike to divide into 3 Fingerspikes when defeated, only configurable:
```c#
        public List<PawnKindDef> dividePawnKindOptions = new List<PawnKindDef>();
        public ThingDef filthCreated;
        public IntRange filthCountRange;
        public SoundDef sound;
```
# How do I use this code?

Under the race tag of the ThingDef of an animal, you add:

```xml
<deathAction Class="VEF.AnimalBehaviours.DeathActionProperties_DivideAndCreateFilth">
	<dividePawnKindOptions>
		<li>VGE_Exoworm</li>
		<li>VGE_Exoworm</li>
		<li>VGE_Exoworm</li>
	</dividePawnKindOptions>
	<filthCreated>Filth_BloodInsect</filthCreated>
	<filthCountRange>5~10</filthCountRange>
	<sound>Hive_Spawn</sound>
</deathAction>
```


