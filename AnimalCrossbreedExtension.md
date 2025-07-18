[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Def-Extensions)

AnimalCrossbreedExtension lets you modify the way animal crossbreed. By default, crossbreeding ALWAYS produces offspring of the same PawnKindDef as the mother. With this extension you can make the offspring be always the father's PawnKindDef, random, or even another different PawnKindDef than both prgenitors

```c#
    public class AnimalCrossbreedExtension : DefModExtension
    {        
        public FatherOrMother crossBreedKindDef;
        //If crossBreedKindDef is set to OtherPawnKind, this needs to be set too, or it will default to mother
        public PawnKindDef otherPawnKind;       
    }

    public enum FatherOrMother
    {
        AlwaysMother,  //The default, vanilla behaviour
        AlwaysFather,
        Random,
        OtherPawnKind
    }
```

# How to use this code?

As an example, cats and dogs in VE Animals now have:

```xml
<modExtensions>
	<li Class="VEF.AnimalBehaviours.AnimalCrossbreedExtension">
		<crossBreedKindDef>Random</crossBreedKindDef>
	</li>
</modExtensions>
```

Bear in mind you will still have to a ```<canCrossBreedWith>``` tag in the animals ```<race>``` or the whole thing will do nothing at all.