[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Def-Extensions)

ExtendedRaceProperties makes animals Diurnal (default), Nocturnal or Crepuscular.

```c#
        public BodyClock bodyClock; //(values can be Diurnal (default), Nocturnal or Crepuscular 
```

**Diurnal** animals (default ingame): active from 7 AM to 21 PM

**Nocturnal** animals: active from 19 PM to 9 AM

**Crepuscular** animals: active from 3 AM to 16 PM

# How to use this code?

As an example, this patch makes the Nightram in Alpha Animals nocturnal

```xml
    <Operation Class="PatchOperationAddModExtension">
        <xpath>/Defs/ThingDef[defName="AA_NightRam"]</xpath>
        <value>
            <li Class="VEF.AnimalBehaviours.ExtendedRaceProperties">
                <bodyClock>Nocturnal</bodyClock>
            </li>
        </value>
    </Operation>
```