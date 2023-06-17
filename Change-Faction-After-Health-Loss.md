Comp_FactionAfterHealthLoss changes the faction of an animal after it loses a percentage of its health

        //A comp class that changes the faction of the pawn after losing a precent of it health
        public int healthPercent = 50;
        public int tickInterval = 1000;
        public string factionToReturnTo = "";

        //If true  and factionToReturnTo not set, their faction will be set to a random non hostile faction
        //If false or factionToReturnTo not set, their faction will be set to a random enemy faction

        public bool nonHostileFaction = false;

        //If true they will attack the colony

        public bool attackColony = false;

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag.

```
<comps>
	<li Class="AnimalBehaviours.CompProperties_FactionAfterHealthLoss ">
		<healthPercent>25</healthPercent>
		<tickInterval>2500</tickInterval>
		<factionToReturnTo>Mechanoid</factionToReturnTo>
	</li>
</comps>
```