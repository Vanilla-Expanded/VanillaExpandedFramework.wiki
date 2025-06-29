[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Pawns)

The framework has a few StatDefs that can be used like the base game StatDefs. For example, you can make hediffs that modify these, add it as statFactors or statOffsets to apparel, genes, etc:

* Stat - weapon range factor (**VEF_VerbRangeFactor**): The range on weapons is multiplied by this value.
* Stat - ranged weapon cooldown factor (**VEF_VerbCooldownFactor**): The cooldown on weapons is multiplied by this value.
* Stat - ranged weapon cooldown factor (**VEF_VerbCooldownFactor**): The cooldown on weapons is multiplied by this value.
* Stat - ranged weapon cooldown factor (**VEF_VerbCooldownFactor**): The cooldown on weapons is multiplied by this value.
* Stat - ranged weapon cooldown factor (**VEF_VerbCooldownFactor**): The cooldown on weapons is multiplied by this value.
* Stat - ranged weapon cooldown factor (**VEF_VerbCooldownFactor**): The cooldown on weapons is multiplied by this value.

# How do I use this code?

For example, here are the stat modifiers of Wake-up:

```xml
<statOffsets>
            <WorkSpeedGlobal>0.5</WorkSpeedGlobal>
            <MeditationFocusGain MayRequire="Ludeon.RimWorld.Royalty">0.2</MeditationFocusGain>
</statOffsets>
<statFactors>
            <RestFallRateFactor>0.8</RestFallRateFactor>
</statFactors>
```

You can do a drug that does this:

```xml
<statOffsets>
            <VEF_FoodCapacityMultiplier>0.2</VEF_FoodCapacityMultiplier>
            <VEF_BodySize_Offset>0.2</VEF_BodySize_Offset>
</statOffsets>
<statFactors>
            <VEF_MassCarryCapacity>1.2</VEF_MassCarryCapacity>
</statFactors>
```