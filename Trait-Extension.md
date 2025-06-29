[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Pawn-Mod-Extensions)

TraitExtension adds a couple fields to add pain factor to traits, and traits that are linked to apparel:

```c#
public float painFactor;
public bool apparelExclusiveTrait;
```

# How to use this code?

Here is an example of the Warcasket trait in VFE - Pirates:

```xml
<modExtensions>
        <li Class="VEF.Pawns.TraitExtension">
                <painFactor>0</painFactor>
                <apparelExclusiveTrait>true</apparelExclusiveTrait>
        </li>
</modExtensions>
```
