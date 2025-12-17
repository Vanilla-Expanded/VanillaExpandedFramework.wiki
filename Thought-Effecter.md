[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompThoughtEffecter is a comp class that causes nearby pawns to get a given Thought
```c#
        //A comp class that makes an animal produce a certain Thought in nearby pawns

        public int radius = 1;
        public int tickInterval = 1000;
        public string thoughtDef = "AteWithoutTable";
        public bool showEffect = false;
        public bool needsToBeTamed = false;
        public bool conditionalOnWellBeing = false;
        public string thoughtDefWhenSuffering = "AteWithoutTable";
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this allows the Helixien Slug in Alpha Animals cause a "disgusted" thought in nearby pawns.

**Note:** Thoughts are not applied if the pawn is downed, or has a psychic sensitivity of 0.

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_ThoughtEffecter">
		<radius>10</radius>
		<tickInterval>500</tickInterval>
		<thoughtDef>AA_Disgust</thoughtDef>
	</li>
</comps>
```