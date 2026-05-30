[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Maps)

The Maps module adds several tile mutator workers that interface with our def extension, [TileMutatorExtension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/TileMutatorExtension).

If you don't also define a TileMutatorExtension these workers do nothing and probably spew errors. TileMutatorExtension requires an optional feature to be toggled, learn how here: [OptionalFeatures](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/OptionalFeatures)

* [TileMutatorWorker_ExtraAnimal](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/TileMutatorWorker_ExtraAnimal): Adds a worker for mutators that add new animals to maps
* [TileMutatorWorker_GenericKCSGSpawner](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/TileMutatorWorker_GenericKCSGSpawner): Adds a worker for mutators that spawn structures created through our [KCSG](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Exporting-buildings) system
* [TileMutatorWorker_GenericPrefabSpawner](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/TileMutatorWorker_GenericPrefabSpawner): Adds a worker for mutators that spawn structures created through Odyssey's prefab system
* [TileMutatorWorker_GenericSpawner](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/TileMutatorWorker_GenericSpawner): Adds a worker for mutators that spawn individual scattered items
* [TileMutatorWorker_PlantsWithCommonality](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/TileMutatorWorker_PlantsWithCommonality): Adds a worker for mutators that spawn plants weighted by a commonality index
* [TileMutatorWorker_TerrainSwapper](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/TileMutatorWorker_TerrainSwapper): Adds a worker for mutators that swap an existing map terrain with a different one

# How do I use this code?

Tile mutator workers are added to the `<workerClass>` tag of the TileMutatorDef you want to add them to.