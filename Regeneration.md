[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompRegeneration is a comp class that allows an animal to regenerate wounds
```c#
         //A very simple class that regenerates wounds

          public int rateInTicks = 1000;
          public float healAmount = 0.1f;
          public bool healAll = true;
          public bool needsSun = false;
          public bool needsWater = false;
          public bool onlyBleeding = false;
          public bool onlyTendButNotHeal = false;
          public bool healOneTendOne = false;
          public float tendMin = 0.7f;
          public float tendMax = 1f;

          //If not null, regeneration will only affect this BodyPartDef
          public BodyPartDef bodypart =null;
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this allows Raptor Shrimp in Alpha Animals to regenerate

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_Regeneration">
		<rateInTicks>20</rateInTicks>
	</li>
</comps>
```