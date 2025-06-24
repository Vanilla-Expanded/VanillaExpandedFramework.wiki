[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Basics)

The Buildings module of the Framework adds several PlaceWorker classes:

- [Attach to Wall Multicell](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Attach-to-Wall-Multicell): To add buildings that need all their cells attached to the wall

# How do I use this code?

PlaceWorkers need to be linked through the `<placeWorkers>` tag of the building, like so:

```xml
<placeWorkers>   
      <li>VEF.Buildings.PlaceWorker_Whatever</li>
</placeWorkers>
```

They might have additional needs, check examples of each