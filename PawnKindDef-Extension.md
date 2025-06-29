[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Pawn-Mod-Extensions)

PawnKindDefExtension has a bunch of fields related to faction colors and shields:

```c#
public List<BodyPartGroupDef> factionColourApparelPartList;
public List<ApparelLayerDef> factionColourApparelLayerList;
public List<string> shieldTags;
public FloatRange shieldMoney;
```

# How to use this code?

Here is an example of the Praetorian PawnKindDef in VFE - Classical:

```xml
<modExtensions Inherit="False">
      <li Class="VEF.Pawns.PawnKindDefExtension">
            <factionColourApparelPartList>
                  <li>Torso</li>
                  <li>Torso</li>
                  <li>Torso</li>
                  <li>Torso</li>
                  <li>Legs</li>
            </factionColourApparelPartList>
            <factionColourApparelLayerList>
                  <li>OnSkin</li>
                  <li>Middle</li>
                  <li>Shell</li>
                  <li>VFEC_OuterShell</li>
                  <li>OnSkin</li>
            </factionColourApparelLayerList>
            <shieldMoney>
                  <min>100</min>
                  <max>1000</max>
            </shieldMoney>
            <shieldTags>
                  <li>Classical</li>
            </shieldTags>
      </li>
</modExtensions>
```
