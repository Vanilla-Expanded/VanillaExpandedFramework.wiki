[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

This class is **OBSOLETE**, use [DeathActionWorker_SpawnItemsAndFilth](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DeathActionWorker_SpawnItemsAndFilth) instead. We keep it for compatibility reasons, but there is no need to use it now that we have DeathActionProperties

CompDropOnDeath is a comp class that makes an animal drop a resource on death, with a configurable drop chance. It is also customizable to produce a random item.
```c#
        //CompDropOnDeath makes an animal drop a resource when killed

        public int resourceAmount = 1;
        public string resourceDef = null;
        public float dropChance = 1f;

        //CompProperties_DropOnDeath allows an animal to produce random items

        public bool isRandom = false;
        public List<string> randomItems = null;
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag.

You will ALSO need to add a DeathActionWorker, or the comp class by itself won't do anything at all. The comp class is merely used to pass parameters.

For example, this allows an Agaripawn to sometimes drop agarilux mushrooms on death

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_DropOnDeath">
		<resourceDef>AA_AgariluxRawFungus</resourceDef>
		<resourceAmount>1</resourceAmount>
		<dropChance>0.5</dropChance>			
	</li>
</comps>
```

It also needs 
```xml
<deathAction>
	<workerClass>VEF.AnimalBehaviours.DeathActionWorker_DropOnDeath</workerClass>
</deathAction>
```
 on its race tag