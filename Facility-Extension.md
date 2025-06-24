[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Def-Mod-Extensions)

FacilityExtension allows you to tweak the way some linkables link with their "parent" building

```c#
 public bool linkOnInteractionSpots = false;
```

# How to use this code?

Here is an example of the school chair linking to the school desk, ignoring interaction spots
```xml
<modExtensions>
      <li Class="VEF.Buildings.FacilityExtension">
        <linkOnInteractionSpots>true</linkOnInteractionSpots>
      </li>
</modExtensions>
```
