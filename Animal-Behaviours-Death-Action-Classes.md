[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Basics)

The AnimalBehaviours module of Vanilla Expanded Framework adds two death action classes:

* DeathActionWorker_DropOnDeath: used by [CompDropOnDeath](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Drop-on-Death), explained there
* [DeathActionWorker_ConfigurableExplosion](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DeathActionWorker_ConfigurableExplosion), like the base game class, only allows you to configure explosion parameters

# How do I use this code?

Under the race tag of the ThingDef of an animal, you add:

```xml
<deathAction>
	<workerClass>ClassGoesHere</workerClass>
</deathAction>
```