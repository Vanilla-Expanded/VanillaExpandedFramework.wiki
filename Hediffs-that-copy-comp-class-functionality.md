[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Hediff-Comp-Classes)

These are HediffComp classes that copy the functionality of one of our Animal Behaviours comp classes. This makes all the effects of the comp work through a hediff, so they can be added via diseases, implants, etc

# First of all, how do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag of the hediff. For example, this allows the Animusmorphs in Alpha Animals to cause a nuzzling thought in nearby pawns. This is applied to their "jaw" part hediff.

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.HediffCompProperties_ThoughtEffecter">
		<radius>10</radius>
		<tickInterval>2000</tickInterval>
		<thoughtDef>AA_BeenPsionicallyNuzzled</thoughtDef>
	</li>
</comps>
```
# What hediff comps of this kind are implemented?

* HediffCompProperties_AsexualReproduction, a copy of [CompProperties_AsexualReproduction](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Asexual-Reproduction)
* HediffCompProperties_CauseIncident, a copy of [CompProperties_CauseIncident](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Cause-Incident)
* HediffCompProperties_ChangeWeather, a copy of [CompProperties_ChangeWeather](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Change-Weather)
* HediffCompProperties_CorpseDecayer, a copy of [CompProperties_CorpseDecayer](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Corpse-Decayer)
* HediffCompProperties_DieAfterPeriod, a copy of [CompProperties_DieAfterPeriod](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Die-After-Period)
* HediffCompProperties_Draftable, a copy of [CompProperties_Draftable](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Draftability)
* HediffCompProperties_Electrified, a copy of [CompProperties_Electrified](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Electrified)
* HediffCompProperties_FilthProducer, a copy of [CompProperties_FilthProducer](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Filth-Producer)
* HediffCompProperties_Floating, a copy of [CompProperties_Floating](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Floating)
* HediffCompProperties_GasProducer, a copy of [CompProperties_GasProducer](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Gas-Producer)
* HediffCompProperties_HighlyFlammable, a copy of [CompProperties_HighlyFlammable](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Highly-Flammable)
* HediffCompProperties_LastStand, a copy of [CompProperties_LastStand](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Last-Stand)
* HediffCompProperties_LightSustenance, a copy of [CompProperties_LightSustenance](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Light-Sustenance)
* HediffCompProperties_NearbyEffecter, a copy of [CompProperties_NearbyEffecter](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Nearby-Effecter)
* HediffCompProperties_PassiveRegenerator, a copy of [CompProperties_PassiveRegenerator](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Passive-Regenerator)
* HediffCompProperties_Regeneration, a copy of [CompProperties_Regeneration](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Regeneration)
* HediffCompProperties_LightSustenance, a copy of [CompProperties_LightSustenance](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Light-Sustenance)
* HediffCompProperties_ThoughtEffecter, a copy of [CompProperties_ThoughtEffecter](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Thought-Effecter)



