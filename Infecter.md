[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompInfecter allows an animal's attack to produce extra infections. This is mostly an empty class only used to pass parameters to the Damage Worker
```c#
        //A comp class to make attacks from this animal produce additional infections

        //Note that it won't do anything on its own, it also needs a damage type with
        //damage class DamageWorker_ExtraInfecter

        public int infectionChance = 10;
        public bool worsenExistingInfection = false;
        public float severityToAdd = 0.15f;
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. You will also need to add the Damage Worker to the DamageDef used by the creature. For example, this allows Ghouls in RimWorld - Witcher Monster Hunt to cause additional infections with their attacks

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_Infecter">
		<infectionChance>30</infectionChance>		
	</li>
</comps>
```