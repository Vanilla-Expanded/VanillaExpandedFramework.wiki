[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Hediff-Comp-Classes)

HediffComp_ReducePrisonerCertainty is a comp class that can be applied to a hediff so that this hediff reduces a pawn's certainty periodically. Will actually NOT only affect prisoners.
```c#
        public float certaintyPerTick;
        public int checkingInterval = 250;
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag of the hediff you want to have this behaviour. 

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.HediffCompProperties_ReducePrisonerCertainty">
		<certaintyPerTick>0.00003333</certaintyPerTick>
		<checkingInterval>2500</checkingInterval>
	</li>
</comps>
```