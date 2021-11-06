First, you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

# Prerequisites

First create a new `SitePartDef`, here is an example (from Vanilla Faction Expanded Mechanoid):

```xml
  <SitePartDef>
    <defName>VFEV_AbandonedFactory</defName>
    <label>abandoned factory</label>
    <description>An abandoned factory.</description>
    <siteTexture>World/WorldObjects/Sites/GenericSite</siteTexture>
    <expandingIconTexture>World/QuestIcons/AbandonedFactory</expandingIconTexture>
    <handlesWorldObjectTimeoutInspectString>true</handlesWorldObjectTimeoutInspectString>
    <tags>
      <li>VFEV_AbandonedFactory</li>
    </tags>
  </SitePartDef>
```

Then create a new `GenStepDef`.
* ⚠️ You **need** to add `<linkWithSite>` with the defName of the SitePartDef you created before, or it won't work (see example below).
* Use `KCSG.GenStep_CustomStructureGen` as the `<genStep>` Class.
* There are no limits in the number of `structureLayoutDefs` `<structureLayoutDefs>` can accept.

Example:
```xml
  <GenStepDef>
    <defName>VFEV_AbandonedFactory</defName>
    <linkWithSite>VFEV_AbandonedFactory</linkWithSite>
    <order>460</order>
    <genStep Class="KCSG.GenStep_CustomStructureGen">
      <structureLayoutDefs>
        <li>VFEM_Factory1</li>
        <li>VFEM_Factory2</li>
        <li>VFEM_Factory3</li>
        <li>VFEM_Factory4</li>
        <li>VFEM_Factory5</li>
        <li>VFEM_Factory6</li>
        <li>VFEM_Factory7</li>
        <li>VFEM_Factory8</li>
      </structureLayoutDefs>
    </genStep>
  </GenStepDef>
```

There is a "Ruin" option available. It can be customized, and will ruin your structure randomly (at generation). This is usually better than making ruins yourself, because it means fewer structures to export, and more ruins variety. To enable the option, follow the example below (from Vanilla Faction Expanded Medieval):

```xml
<GenStepDef>
  <defName>VFEM_CastleRuins</defName>
  <linkWithSite>VFEM_CastleRuins</linkWithSite>
  <order>450</order>
  <genStep Class="KCSG.GenStep_CustomStructureGen">
    <structureLayoutDefs>
      <li>VFEM_Castle1</li>
      <li>VFEM_Castle2</li>
      <li>VFEM_Castle3</li>
      <li>VFEM_Castle4</li>
      <li>VFEM_Castle5</li>
      <li>VFEM_Castle6</li>
    </structureLayoutDefs>
    <shouldRuin>true</shouldRuin>
    <!-- Premade options, you can add or remove any of them, and also add custom ones -->
    <ruinSymbolResolvers>
      <li>kcsg_randomdamage</li>
      <li>kcsg_randomfilth</li>
      <li>kcsg_randomterrainremoval</li>
      <li>kcsg_randomroofremoval</li>
      <li>kcsg_randomitemremoval</li>
      <li>kcsg_removeperishable</li>
      <li>kcsg_destroyrefuelablelightsource</li>
      <li>kcsg_scatterstuffaround</li>
    </ruinSymbolResolvers>
    <!-- Only if tou use kcsg_randomfilth -->
    <filthTypes>
      <li>Filth_Dirt</li>
      <li>Filth_Trash</li>
      <li>Filth_RubbleBuilding</li>
    </filthTypes>
    <!-- Only if tou use kcsg_scatterstuffaround-->
    <scatterThings>
      <li>Gold</li>
      <li>Silver</li>
    </scatterThings>
    <scatterChance>0.02</scatterChance>
  </genStep>
</GenStepDef>
```

# Editing the `QuestScriptDef`

Most of the quests use the `QuestNode_GetSitePartDefsByTagsAndFaction` node. If yours don't, add it in `QuestScriptDef/root[Class="QuestNode_Sequence"]/nodes`.
You can now add the defName of the `SitePartDef` you created earlier to `<sitePartsTags>`.

Example (abandoned factory quest from Vanilla Faction Expanded Mechanoid):
```xml
<li Class="QuestNode_GetSitePartDefsByTagsAndFaction">
  <storeAs>sitePartDefs</storeAs>
  <storeFactionAs>siteFaction</storeFactionAs>
  <sitePartsTags>
     <li><tag>VFEV_AbandonedFactory</tag></li>
  </sitePartsTags>
  <mustBeHostileToFactionOf>$asker</mustBeHostileToFactionOf>
</li>
```

# Utilities

## Add enemies to quest map

The `SitePartDef` we created earlier won't spawn enemies. That's why this framework also contain the premade `KCSG_EnnemiesPresence` `SitePartDef`.
If you add it to the `QuestNode_GetSitePartDefsByTagsAndFaction` node, it will spawn enemies on the quest map. It generates a combat group of pawns using the current player wealth.

Example (abandoned factory quest from Vanilla Faction Expanded Mechanoid):
```xml
<li Class="QuestNode_GetSitePartDefsByTagsAndFaction">
  <storeAs>sitePartDefs</storeAs>
  <storeFactionAs>siteFaction</storeFactionAs>
  <sitePartsTags>
     <li><tag>KCSG_EnnemiesPresence</tag></li>
     <li><tag>VFEV_AbandonedFactory</tag></li>
  </sitePartsTags>
  <mustBeHostileToFactionOf>$asker</mustBeHostileToFactionOf>
</li>
```

### Want to customize the enemy group?

Create a new `SitePartDef`, a new `GenStepDef` with `KCSG.GenStep_EnnemiesPresence` as a class and add it to the node instead of `KCSG_EnnemiesPresence`.
Options available:
* `forcedfaction` to force enemies to spawn part of this faction (map faction owner will also be changed to this faction).
* `spawnOnEdge` if you want enemies to come from the edge of the map.
* `defaultPointsRange` if you want to specify the number of point used for hostile pawns (1150,1600 is settlement default).
* `pointMultiplier` to multiply point used for pawns.

Example:
```xml
  <SitePartDef>
    <defName>Custom_EnnemiesPresence</defName>
    <label>ennemies presence</label>
    <description>Ennemies are present in this place.</description>
    <workerClass>SitePartWorker_Ambush</workerClass>
    <siteTexture>World/WorldObjects/Sites/GenericSite</siteTexture>
    <expandingIconTexture>World/WorldObjects/Expanding/Sites/Ambush</expandingIconTexture>
    <handlesWorldObjectTimeoutInspectString>true</handlesWorldObjectTimeoutInspectString>
    <wantsThreatPoints>true</wantsThreatPoints>
    <tags>
      <li>Custom_EnnemiesPresence</li>
    </tags>
  </SitePartDef>

  <GenStepDef>
    <defName>Custom_EnnemiesPresence</defName>
    <linkWithSite>Custom_EnnemiesPresence</linkWithSite>
    <order>460</order>
    <genStep Class="KCSG.GenStep_EnnemiesPresence">
      <forcedfaction>_FactionDefNameHere_</forcedfaction>
      <spawnOnEdge>true</spawnOnEdge>
      <defaultPointsRange>1150,1600</defaultPointsRange> <!-- Settlement alike -->
      <pointMultiplier>1.2</pointMultiplier>
    </genStep>
  </GenStepDef>
```