These are HediffComp classes that copy the functionality of one of our Animal Behaviours comp classes. This makes all the effects of the comp work through a hediff, so they can be added via diseases, implants, etc

# First of all, how do I use this code?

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
# What hediff comps of this kind are implemented?

* HediffCompProperties_ThoughtEffecter, a copy of [CompProperties_ThoughtEffecter](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Thought-Effecter)
* HediffCompProperties_Electrified, a copy of [CompProperties_Electrified](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Electrified)
* HediffCompProperties_LightSustenance, a copy of [CompProperties_LightSustenance](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Light-Sustenance)
* HediffCompProperties_Regeneration, a copy of [CompProperties_Regeneration](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Regeneration)
* HediffCompProperties_Floating, a copy of [CompProperties_Floating](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Floating)