[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Things-Def-Extensions)

ThingDefExtension has a lot of fields to tweak behaviours of ThingDefs:

```c#
// For weapons
public bool? usableWithShields = false;
public WeaponDrawOffsets weaponCarryDrawOffsets = null;     // Offsets carried weapon regardless of stance
public WeaponDrawOffsets weaponDraftedDrawOffsets = null;   // Only when drafted but not actively attacking/aiming

// For shields and apparel
public List<PawnKindDef> useFactionColourForPawnKinds;

// For artillery
public float siegeBlueprintPoints = SiegeBlueprintPlacer.ArtyCost;

// For thing that can be discovered by deep scanner
public Color deepColor = Color.white;
public float transparencyMultiplier = 0.5f;
public bool allowDeepDrill = true;
// For buildings that need to render deep resources mouse attachments
public bool deepResourcesOnGUI = false;
public bool deepResourcesOnGUIRequireScanner = true;

// For skyfallers that can fall into shield fields
public int shieldDamageIntercepted = -1;

public bool destroyCorpse;

public ConstructionSkillRequirement constructionSkillRequirement;

// Different graphics/styles if crafted by the player. As opposed to random styles, this only ever applies to player-crafted items.
// List of all possible styles.
public List<ThingStyleChance> playerCraftedStyles;
// Determines if the style for player crafted items can override other styles (like random style or ideo styles)
public bool playerCraftedStylesOverrideOtherStyles = false;
// Chance for the player crafted style to be applied.
public float playerCraftedStyleChance = 1f;

// For CompAssignableToPawn
// Always hide the overlay showing the assigned pawn
public bool hideAssignedPawnOverlay = false;
// Hide the overlay if there's no assigned pawn
public bool hideUnownedAssignedPawnOverlay = false;
```

WeaponDrawOffsets is a container class:

```c#
 public class WeaponDrawOffsets
 {
     public Offset north = null;
     public Offset east = null;
     public Offset south = null;
     public Offset west = null;
 }

 public class Offset
 {
     public Vector3 drawOffset;
     public Vector3? drawOffsetWhileMoving;
     public float angleOffset;
     public float? angleOffsetWhileMoving;
 }
```

So is ConstructionSkillRequirement:

```c#
public class ConstructionSkillRequirement
{
    public WorkTypeDef workType;
    public SkillDef skill;
    public int level;
    public string reportStringOverride;
}
```

# Specifying draw offsets and angles for equipped weapons

## Offsetting weapons regardless of stance

For oversized weapons such as the Warcasket lasers and wardrone mini-blasters from Vanilla Factions Expanded - Pirates, you can use `weaponCarryDrawOffsets` to specify draw offsets and angles. These apply at all times, whenever the pawn is drafted, carrying weapons openly, watching for targets or actively aiming/attacking a target.
```xml
<!-- Example: VFEP_WarcasketGun_LaserBlaster from Vanilla Factions Expanded - Pirates -->
<modExtensions>
	<li Class="VEF.Things.ThingDefExtension">
		<weaponCarryDrawOffsets>
			<north>
				<drawOffset>(0,0,-0.18)</drawOffset>
			</north>
			<east>
				<drawOffset>(0,0,-0.18)</drawOffset>
			</east>
			<south>
				<drawOffset>(0,0,-0.18)</drawOffset>
			</south>
			<west>
				<drawOffset>(0,0,-0.18)</drawOffset>
			</west>
		</weaponCarryDrawOffsets>
	</li>
</modExtensions>
```
![Vanilla Factions Expanded - Pirate Warcasket armed with an oversized laser weapon from Vanilla Weapons Expanded - Laser (regular pawn with Charge Rifle for scale)](https://user-images.githubusercontent.com/4993380/197375956-4bf5cc16-be52-4dbc-b05e-6314cdd64c9d.png)

## Offsetting weapons only when drafted but not attacking

For long polearm weapons such as pikes and halberds, you can use `weaponDraftedDrawOffsets` to specify draw offsets and angles that *only* apply when the pawn is drafted, carrying weapons openly, watching for targets - aiming is not affected.
```xml
<!-- Example: Mousekin Pike from Mousekin Race -->
<modExtensions>
	<li Class="VEF.Things.ThingDefExtension">
		<weaponDraftedDrawOffsets>
			<north>
				<drawOffset>(0.25, 0, 0.36)</drawOffset>
				<angleOffset>-143</angleOffset>
			</north>
			<east>
				<drawOffset>(0.1, 0, 0.42)</drawOffset>
				<angleOffset>-122</angleOffset>
			</east>
			<south>
				<drawOffset>(-0.25, 0, 0.47)</drawOffset>
				<angleOffset>-143</angleOffset>
			</south>
			<west>
				<drawOffset>(-0.1, 0, 0.42)</drawOffset>
				<angleOffset>122</angleOffset>
			</west>
		</weaponDraftedDrawOffsets>
	</li>
</modExtensions>
```
![Mousekin marching with Pike](https://user-images.githubusercontent.com/4993380/161544731-7054fac6-5d21-40b7-8012-cd0c6ea09335.gif)
![Mousekin attacking rock wall with Pike](https://user-images.githubusercontent.com/4993380/161544943-911bcefc-1a4e-45f8-9cbb-ccbcca095fad.gif)

## General notes:

- All orientations (north/south/east/west), position and angular offsets are optional, and default to 0,0,0 and 0 degrees respectively
- Both `weaponCarryDrawOffsets` and `weaponDraftedDrawOffsets` can be used simultaneously
- The offsets apply cumulatively over the base game's existing `equippedAngleOffset` parameter

# Customizing the color of a deep lump for a minable resource/item

For items or resources that can be mined using Deep drills, you can customize the color and transparency of their associated underground deposits detected by the Long-range mineral scanners:

```xml
<modExtensions>
	<li Class="VEF.Things.ThingDefExtension">
		<deepColor>(0.72, 0.29, 0.29)</deepColor> <!-- defaults to white if unspecified -->
		<transparencyMultiplier>0.75</transparencyMultiplier> <!-- defaults to 0.5 if unspecified -->
	</li>
</modExtensions>
```

# More examples

For example, this is the offset of warcasket weapons:

```xml
<li Class="VEF.Things.ThingDefExtension">
	<weaponCarryDrawOffsets>
	<north>
		<drawOffset>(0,0,-0.18)</drawOffset>
	</north>
	<east>
		<drawOffset>(0,0,-0.18)</drawOffset>
	</east>
	<south>
		<drawOffset>(0,0,-0.18)</drawOffset>
	</south>
	<west>
		<drawOffset>(0,0,-0.18)</drawOffset>
	</west>
	</weaponCarryDrawOffsets>
</li>
```

Here are shields in VFE Medieval 2:

```c#
<li Class="VEF.Things.ThingDefExtension">
        <useFactionColourForPawnKinds>
               <li>VFEM2_ManAtArms</li>
               <li>VFEM2_Raider</li>
               <li>VFEM2_Spearman</li>
	       <li>VFEM2_Jarl</li>
        </useFactionColourForPawnKinds>
</li>
```

And the javelin in VFE Classical

```c#
<li Class="VEF.Things.ThingDefExtension">
            <usableWithShields>true</usableWithShields>
</li>
```