[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompFixedGender makes an animal always spawn with a given gender, either Male or Female
```c#
        //This comp class makes an animal always spawn with a given gender

        public Gender gender = Gender.Female;
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this allows Insectoid Queens in Vanilla Factions Expanded - Insectoids to always spawn as Female

```xml
<comps>		
	<li Class="VEF.AnimalBehaviours.CompProperties_FixedGender">
		<gender>Female</gender>
	</li>
</comps>
```