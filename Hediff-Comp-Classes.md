[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Hediffs)

The Hediffs module of the framework has several comp classes that can be added to any HediffWithComps to provide special behaviours:

- [Damage Aura](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Damage-Aura): Makes the carrier of the hediff have a damaging aura around them
- [Hediff Shield](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Hediff-Shield): Gives a shield (in the sci-fi, force field sense) to the carrier of the hediff
- [Phasing](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Phasing): Makes the carrier of the hediff able to phase through solid structures


# How do I use this code?

They are all hediff comp classes, so you just add them in XML in the `<comps>` tag of the hediff you want. Note that the hediff needs to have `<hediffClass>`HediffWithComps`</hediffClass>` or the game will complain. Check any of the examples to see.