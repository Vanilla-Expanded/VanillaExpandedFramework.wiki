CompNoFilth makes it so an animal doesn't produce any filth at all

       //This comp class adds and removes animal to a static class, so it can be easily (and laglessly) accessed by a Harmony patch 
       //to make animals not drop (or carry) any filth around. Effectively, FilthRate 0


# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. 

```
<comps>
	<li Class="AnimalBehaviours.CompProperties_NoFilth">
		
	</li>
</comps>
```