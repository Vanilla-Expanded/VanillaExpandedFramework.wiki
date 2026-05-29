[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Basics)

The AnimalBehaviours module of the framework has some comp classes that can be added to hediffs to provide special behaviours:

* [Hediffs that copy comp class functionality](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Hediffs-that-copy-comp-class-functionality): These hediffs apply the same functionality as one of our comp classes, so you can add animal behaviours to ANY pawn (colonists included) through implants, diseases, etc

## Other HediffComps

* [Animation](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Hediff-Animation): Makes the hediff carrier have a given animation
* [Explode On X](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Explode-on-x): Makes the hediff carrier explode under certain conditions
* [Heat Pusher](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Hediff-heat-pusher): Makes the hediff carrier push positive or negative heat
* [Passive research](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Passive-research): Makes the hediff carrier passively add research points to the currently selected research project
* [Polluter](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Hediff-Polluter): Makes the hediff carrier cause pollution on a timer
* [Psyfocus regeneration](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Psyfocus-regeneration): Makes the hediff carrier restore psyfocus without meditation over time
* [Turn When Dead](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Turn-When-Dead): When this hediff carrier dies, it will turn into another
* [Reduce prisoner certainty](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Reduce-prisoner-certainty): This hediff will reduce prisoner certainty periodically
* [Reduce prisoner resistance](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Reduce-prisoner-resistance): This hediff will reduce prisoner resistance periodically
* [Resurrect](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Resurrect): When this hediff carrier dies, it will resurrect a configurable amount of times
* [Spawner](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Hediff-Spawner): The carrier of this hediff periodically spawns items nearby
* [Spawn pawn on max severity](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Spawn-pawn-on-max-severity): A new pawn will be spawned when the hediff reaches 1 severity
* [Stage by X](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Stage-By-X): This hediff will change its stage based on a given factor

# How do I use this code?

They are all comp classes, so you just add them in XML in the `<comps>` tag of an appropiate hediff. Check any of the examples to see.