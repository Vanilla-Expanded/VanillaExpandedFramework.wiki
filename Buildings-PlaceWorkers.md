[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Basics)

The Buildings module of the Framework adds several PlaceWorker classes:

- [Attach to Wall Multicell](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Attach-to-Wall-Multicell): to add buildings that need all their cells attached to the wall
- [Custom Cause Hediff AoE](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Custom-Cause-Hediff-AoE): used by CompProperties_CustomCauseHediff_AoE 
- [On Wall](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Mountable-on-Wall): used by CompProperties_MountableOnWall
- [On Water](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/On-Water): allows you to make buildings that need to be placed entirely on water

# How do I use this code?

PlaceWorkers need to be linked through the `<placeWorkers>` tag of the building, like so:

```xml
<placeWorkers>   
      <li>VEF.Buildings.PlaceWorker_Whatever</li>
</placeWorkers>
```

They might have additional needs, check examples of each