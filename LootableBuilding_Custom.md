LootableBuilding_Custom creates lootable buildings that don't use base game IOpenable interface, so you can specify gizmos, descriptions for such, etc

# How do I use this code?

First of all, the thingClass of the building needs to be: 

```
       <thingClass>VEF.Buildings.LootableBuilding_Custom</thingClass>
```

Secondly, you need a mod extension that tells the main class what to pop up when the building is opened. This mod extension is **LootableBuildingDetails**, which is the same as VEF.Buildings.LootableBuilding

```
    public bool randomFromContents = false;
    public IntRange totalRandomLoops = new IntRange(1, 1);
    public List<ThingAndCount> contents = null;
    public ThingDef buildingLeft = null;
    public SoundDef deconstructSound = null;
    public string gizmoTexture;
    public string gizmoText;
    public string gizmoDesc;
    public string requiredMod = "";
    public string overlayTexture;
```

ThingAndCount is a container class:

```
public class ThingAndCount
{
    public ThingDef thing;
    public int count = 1;
}
```

# Please, I beg you, a crumb of example

These are the lootable crates from our Quests mods:
```
<modExtensions>
	<li Class="VEF.Buildings.LootableBuildingDetails">
		<contents>
			<li Name="BasicCarParts">
				<thing>ComponentIndustrial</thing>
				<count>8</count>
			</li>
		</contents>
		<buildingLeft>VQED_EmptyMilitaryPallet</buildingLeft>
	</li>
</modExtensions>
```

Here is a more complex one with random contents:

```
<modExtensions>
	<li Class="VEF.Buildings.LootableBuildingDetails">
		<contents>
			<li>
				<thing>VQED_Gun_Autopistol_Ancient</thing>
				<count>1</count>
			</li>
			<li>
				<thing>VQED_Gun_MachinePistol_Ancient</thing>
				<count>1</count>
			</li>
			<li>
				<thing>VQED_Gun_PumpShotgun_Ancient</thing>
				<count>1</count>
			</li>
			<li>
				<thing>VQED_Gun_LMG_Ancient</thing>
				<count>1</count>
			</li>
		</contents>
		<randomFromContents>true</randomFromContents>
		<totalRandomLoops>1~1</totalRandomLoops>
		<buildingLeft>VQED_EmptyAncientWeaponBox</buildingLeft>
	</li>
</modExtensions>
```