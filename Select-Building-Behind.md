CompProperties_SelectBuildingBehind adds a command button to the Building that allows the player to deselect it and select another building that is in the same tile. This is also done in the game by clicking in the same spot several times, so this class is mostly cosmetic. You can set via XML the button's graphic, text and description. 

```c#
        public string buildingToSelect;
        public string commandButtonImage = "";
        public string commandButtonText = "";
        public string commandButtonDesc = "";
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, we use it with Vanilla Furniture Expanded - Art's holograms, where a button appears on hologram to select the underneath hologram base. [You can check an example here](https://github.com/juanosarg/VanillaFurnitureExpanded-Art/blob/0b22717329c2f261945d7568613970c68f28140b/1.2/Defs/ThingDefs_Buildings/Buildings_Holograms.xml#L133)

```xml
<comps>
	<li Class="VEF.Buildings.CompProperties_SelectBuildingBehind">
		<buildingToSelect>HologramBase</buildingToSelect>
		<commandButtonImage>Buildings/Art/Hologram_Off</commandButtonImage>
		<commandButtonText>VFEArt_SelectHologramText</commandButtonText>
		<commandButtonDesc>VFEArt_SelectHologramDesc</commandButtonDesc>

	</li>
</comps>
```