CompDigWhenHungry allows an animal to dig in the ground for a given resource, but only when hungry. A list of accepted terrain defNames can be specified

        //Similar to CompProperties_DigPeriodically, but only when hungry

        public string customThingToDig = "";
        public int customAmountToDig = 1;
        public int timeToDig = 40000;
        public List<string> acceptedTerrains = null;
        public bool spawnForbidden = false;


# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this allows Penguins in Vanilla Animals Expanded - Ice Sheet to dig for fish:

```
<comps>
	<li Class="AnimalBehaviours.CompProperties_DigWhenHungry">
		<customThingToDig>AEXP_RawFish</customThingToDig>
		<customAmountToDig>10</customAmountToDig>
	</li>
</comps>
```