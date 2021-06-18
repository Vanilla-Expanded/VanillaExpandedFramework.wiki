HediffComp_ThoughtEffecter is basically a copy of [CompThoughtEffecter](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Thought-Effecter) that works through the pawn that is causing the effect having a hediff.

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag of the hediff. For example, this allows the Animusmorphs in Alpha Animals to cause a nuzzling thought in nearby pawns. This is applied to their "jaw" part hediff.

```
<comps>
	<li Class="AnimalBehaviours.HediffCompProperties_ThoughtEffecter">
		<radius>10</radius>
		<tickInterval>2000</tickInterval>
		<thoughtDef>AA_BeenPsionicallyNuzzled</thoughtDef>
	</li>
</comps>
```