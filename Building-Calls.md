[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Comp-Classes)

CompBuildingCalls makes a building produce periodic noises, like some animals do in base game. Sounds from soundDefs are randomly chosen each interval.

Interval is specified in long ticks (2000 regular ticks per long tick), same as plants operate.

```c#
        public IntRange interval;
        public List<SoundDef> soundDefs;
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag.

```xml
<comps>
	<li Class="VEF.Buildings.CompProperties_BuildingCalls">
		<soundDefs>
			<li>Pawn_BigInsect_Call</li>
		</soundDefs>
		<interval>6~12</interval>
	</li>
</comps>
```