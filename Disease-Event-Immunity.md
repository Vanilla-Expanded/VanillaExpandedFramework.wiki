[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompDiseaseEventImmunity is a comp class that allows an animal to not be affected by the animal disease event. If they get animal flu or animal plague through a different means, this will NOT heal them, though, for that use [CompDiseaseImmunity](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Disease-Immunity)

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this allows the constructs in Vanilla Psycasts Expanded to avoid animal diseases

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_DiseaseEventImmunity">			
	</li>
</comps>
```