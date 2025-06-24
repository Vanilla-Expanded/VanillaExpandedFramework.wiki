[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompNoFilth makes an animal both produce no filth (base filth rate in vanilla RW is 1) and not spread around any previously existing filth.
```c#
        //This comp class adds and removes animal to a static class, so it can be easily (and laglessly) accessed by a Harmony patch 
        //to make animals not drop (or carry) any filth around. Effectively, FilthRate 0
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. 

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_NoFilth">
		
	</li>
</comps>
```