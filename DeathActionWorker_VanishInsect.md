[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Death-Action-Classes)

DeathActionWorker_VanishInsect is the same as the Anomaly code that make Fingerspikes vanish when destroyed, only used for insects instead of fleshbeasts:
```c#
        public FleckDef fleck;
        public ThingDef filth;
        public IntRange filthCountRange = IntRange.One;
```
# How do I use this code?

Under the race tag of the ThingDef of an animal, you add:

```xml
<deathAction Class="VEF.AnimalBehaviours.DeathActionProperties_VanishInsect">
	<filth>Filth_BloodInsect</filth>
	<filthCountRange>1~3</filthCountRange>
</deathAction>
```


