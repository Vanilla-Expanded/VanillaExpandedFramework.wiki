The `ThingDefExtension` of Vanilla Expanded Framework provides additional configurable features to weapons, apparel (including shields) and various other ThingDefs.

```csharp
public class ThingDefExtension : DefModExtension
{
	// For weapons
	public bool usableWithShields = false;
	public DraftedDrawOffsets draftedDrawOffsets = null;

	// For shields and apparel
	public List<PawnKindDef> useFactionColourForPawnKinds;

	// For artillery
	public float siegeBlueprintPoints = SiegeBlueprintPlacer.ArtyCost;

	// For thing that can be discovered by deep scanner
	public Color deepColor = Color.white;
	public float transparencyMultiplier = 0.5f;

	// For skyfallers that can fall into shield fields
	public int shieldDamageIntercepted = -1;

	public bool destroyCorpse;
}
```

# How do I use this code?

Add the `VFECore.ThingDefExtension` Def Extension to the `ThingDef` you want to customize, and specify optional parameters as desired:

```xml
<modExtensions>
	<li Class="VFECore.ThingDefExtension">			
		<!-- Specify optional parameters here -->				
	</li>
</modExtensions>
```

# Specifying draw offsets for weapons when the pawn is drafted

*coming soon*

# Customizing the color of a deep lump for a minable resource/item

You can add this to ThingDef, with it, you can customize the colour of deep lump discovered.
```xml
<modExtensions>
  <li Class="VFECore.ThingDefExtension">
    <deepColor>(0.72, 0.29, 0.29)</deepColor>
    <transparencyMultiplier>0.5</transparencyMultiplier>
  </li>
</modExtensions>
```