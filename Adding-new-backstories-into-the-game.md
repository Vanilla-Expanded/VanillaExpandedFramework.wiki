With VEF you can now add new backstories in the game via XML. Example of usage:
```xml
<VFECore.BackstoryDef>
  <defName>UT_SlumDweller</defName>
  <title>Slum Dweller</title>
  <titleShort>Favelado</titleShort>
  <baseDescription>[PAWN_nameDef] was raised in one of the many shanty towns on a highly populated industrial world in a local community. Food was hard to come by and had to be scavenged, [PAWN_pronoun] used numerous methods to survive without drawing too much attention from law enforcement.</baseDescription>
  <slot>Childhood</slot>  <!-- accepts Childhood and Adulthood values -->
  <spawnCategories>       <!-- spawnCategories work as filters, usually to match faction backstoryFilters or PawnKindDef spawn categories overrides -->
    <li>Offworld</li>
    <li>Outlander</li>
    <li>ImperialCommon</li>
  </spawnCategories>
  <skillGains>            <!-- A list of skill gains. Determines skill gains that the backstory provides to the pawn with it. -->
    <Social>1</Social>
    <Crafting>2</Crafting>
    <Melee>2</Melee>
  </skillGains>
  <workDisables> <!-- A list of work tags to disable. Determines if the backstory will disable work types for the pawn.
		      Accepts following WorkTags values:
			None
			ManualDumb
			ManualSkilled
			Violent
			Caring
			Social
			Commoner
			Intellectual
			Animals
			Artistic
			Crafting
			Cooking
			Firefighting
			Cleaning
			Hauling
			PlantWork
			Mining
			Hunting
			Constructing
			Shooting
			AllWork
		-->
    <li>Intellectual</li>
  </workDisables>
  <disallowedTraits> <!-- A list of disallowed traits that won't appear in the backstory. You can specify defName, chance (optional) and degree (optional) values. -->
    <li>
      <defName>Gourmand</defName>
    </li>
  </disallowedTraits>
  <forcedTraits> <!-- A list of forced traits that will appear in the backstory. You can specify defName, chance (optional) and degree (optional) values. -->
    <li>
      <defName>Neurotic</defName>
      <degree>1</degree>
      <chance>0.5</chance>
    </li>
  </forcedTraits>
  <shuffleable>true</shuffleable> <!-- Determines if the backstories will be choosen randomly in the backstory pool. Otherwise it's meant to be used for specific pawns and be loaded in a specific C# code -->
  <saveKeyIdentifier>UT_AC103</saveKeyIdentifier> <!-- it's needed so the game will remember it. Make sure that the value will be unique. -->
</VFECore.BackstoryDef>
```