[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompLastStand makes an animal increase its attack speed as it loses health, with a configurable upper limit because we don't want a divide by zero error when it dies ;)
```c#
        //A comp class that makes animals scale their melee cooldowns the more damaged they are

        public float finalCoolDownMultiplier = 2f;
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this allows the Muffalochicken in Vanilla Genetics Expanded to increase their attack speed as they are damaged:

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_LastStand">
		<finalCoolDownMultiplier>6</finalCoolDownMultiplier>
	</li>
</comps>
```