[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompPassiveRegenerator is a comp class that makes an animal regenerate the wounds of nearby pawns, but not their own
```c#
        //A comp class that makes an animal regenerate other's wounds

        public int radius = 1;
        public int tickInterval = 1000;
        public float healAmount = 0.1f;
        public bool healAll = true;
        public bool showEffect = false;
        public bool needsToBeTamed = false;
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this allows Kitsune in Magical Menagerie to heal the wounds of nearby pawns, as long as it is tamed

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_PassiveRegenerator">
		<radius>5</radius>
		<needsToBeTamed>true</needsToBeTamed>
		<tickInterval>300</tickInterval>	
	</li>
</comps>
```