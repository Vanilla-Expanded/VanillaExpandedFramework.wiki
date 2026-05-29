[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Basics)

The AnimalBehaviours module of Vanilla Expanded Framework adds several death action classes:

* DeathActionWorker_DropOnDeath: used by [CompDropOnDeath](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Drop-on-Death), explained there. This class is **OBSOLETE**, use [DeathActionWorker_SpawnItemsAndFilth](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DeathActionWorker_SpawnItemsAndFilth) instead.
* [DeathActionWorker_ConfigurableExplosion](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DeathActionWorker_ConfigurableExplosion), like the base game class, only allows you to configure explosion parameters
* [DeathActionWorker_DivideAndCreateFilth](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DeathActionWorker_DivideAndCreateFilth), animal will divide after death spawning other pawns, and optionally create filth and sound in the process
* [DeathActionWorker_SpawnItemsAndFilth](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DeathActionWorker_SpawnItemsAndFilth), animal will spawn items and filth once dead
* [DeathActionWorker_VanishInsect](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DeathActionWorker_VanishInsect), animal will vanish when dead, not leaving a corpse, and spawn some insect blood

# How do I use this code?

Under the race tag of the ThingDef of an animal, you add:

```xml
<deathAction>
	<workerClass>ClassGoesHere</workerClass>
</deathAction>
```