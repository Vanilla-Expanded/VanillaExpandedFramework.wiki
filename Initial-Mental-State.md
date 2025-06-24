[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Comp-Classes)

CompInitialMentalState makes an animal spawn with a defined mental state
```c#
        //A comp class that makes animals always spawn with a mental state

        public MentalStateDef mentalstate;
```
# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, this makes the skeletons in Vanilla Psycasts Expanded start enraged (like manhunter but only against colony enemies)

```xml
<comps>
	<li Class="VEF.AnimalBehaviours.CompProperties_InitialMentalState">
		<mentalstate>VPE_Manhunter</mentalstate>
	</li>
</comps>
```