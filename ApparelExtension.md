[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Apparel)

ApparelExtension adds a few new behaviours to apparel:

```c#
       public float skillGainModifier = 1f;
       public WorkTags workDisables;
       public List<SkillDef> skillDisables;

       public List<StatModifier> equippedStatFactors;
       public List<TraitDef> traitsOnEquip;
       public List<TraitDef> traitsOnUnequip;
       public List<PawnCapacityMinLevel> pawnCapacityMinLevels;
       public bool preventDowning;
       public bool preventKilling;
       public float preventKillingUntilHealthHPPercentage = 1f;
       public bool preventKillingUntilBrainMissing;
       public bool preventBleeding;

       public List<ThingDef> secondaryApparelGraphics;
       public bool isUnifiedApparel;
       public bool hideHead;
       public bool showBodyInBedAlways;
```

PawnCapacityMinLevel is a container class:

```c#
       public class PawnCapacityMinLevel
       {
           public PawnCapacityDef capacity;
           public float minLevel;
       }
```

# How do I use this code?

Def extensions are added to the `<modExtensions>` tag of a ThingDef. For example, this is added to the jester outfit in VFE Medieval 2

```xml
<modExtensions>
    <li Class="VEF.Apparels.ApparelExtension">
        <skillGainModifier>0</skillGainModifier>
    </li>
</modExtensions>
```

And this is the dame dress in the same mod:

```xml
<modExtensions>
    <li Class="VEF.Apparels.ApparelExtension">
        <workDisables>
            <li>ManualDumb</li>
        </workDisables>
    </li>
</modExtensions>
```

ApparelExtensions supports inheritance/merging - if a def has several of this extension present, they'll be merged into a single one:


```xml
<Def Name="MyParentDef">
    <modExtensions>
        <li Class="VEF.Apparels.ApparelExtension">
            <workDisables>
                <li>ManualDumb</li>
            </workDisables>
            <skillGainModifier>1.5</skillGainModifier>
        </li>
    </modExtensions>
</Def>

<Def ParentName="MyParentDef">
    <modExtensions>
        <li Class="VEF.Apparels.ApparelExtension">
            <!-- The work disables will be taken from parent def's extension, and combined with the ones in here. -->
            <workDisables>
                <li>Intellectual</li>
                <li>Artistic</li>
                <!-- This will inherit ManualDumb from parent. -->
            </workDisables>
            <!-- Works with all properties. A value that does something (like true in here) will take precedence over one that does nothing. -->
            <preventDowning>true</preventDowning>
            <!-- skillGainModifier, preventKillingUntilHealthHPPercentage, and equippedStatFactors will be multiplied together. -->
            <!-- In this example, 1.5 from parent and 0.75 from here would result in 1.125 total skillGainModifier. -->
            <skillGainModifier>0.75</skillGainModifier>
        </li>
        <!-- The merging also works if there's multiple extensions in a single def directly, not only if it's inherited from a parent. -->
        <!-- This means that, for example, multiple mods can safely add this extension to the same def using XML patches. -->
    </modExtensions>
</Def>
```