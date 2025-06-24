[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Genes)

HediffCompProperties_CustomBlood is a comp class that copies the custom blood properties of [Gene Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Gene-Extension) so they can be used through a hediff

```c#
        public ThingDef customBloodThingDef = null;
        public string customBloodIcon = "";
        public EffecterDef customBloodEffect = null;
        public FleshTypeDef customWoundsFromFleshtype = null;
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag of the hediff you want to have this behaviour. For example:

```xml
<comps>
	<li Class="VEF.Genes.HediffCompProperties_CustomBlood ">
		<customBloodThingDef>Filth_GreenBlood</customBloodThingDef>
		<customBloodIcon>UI/Icons/Medical/GreenBlood_BleedingIcon</customBloodIcon>
		<customBloodEffect>Damage_HitGreenFlesh</customBloodEffect>
		<customWoundsFromFleshtype>GreenWoundsFlesh</customWoundsFromFleshtype>
	</li>
</comps>
```