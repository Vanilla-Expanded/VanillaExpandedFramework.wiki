[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weapon-Comps)

CompProperties_WeaponHediffs is a comp that allows you to add hediffs to the pawn that wields a weapon

```c#
         public List<HediffDef> hediffs;
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example:

```xml
<comps>
	<li Class="VEF.Weapons.CompProperties_WeaponHediffs">	
		<hediffs>
			<li>VFEU_SmartTargeting</li>
		</hediffs>
	</li>
</comps>
```
