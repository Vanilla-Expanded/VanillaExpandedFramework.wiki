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

# How do I use this code?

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