⚠️ First you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

# Prerequisites

First create a new `SitePartDef`, here is an exemple (from Vanilla Faction Expanded Mechanoid):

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
* ⚠️ You **need** to add `<linkWithSite>` with the defName of the SitePartDef you created before or it won't work (see exemple below).
* Use `KCSG.GenStep_CustomStructureGen` as the `<genStep>` Class.
* There is no limits in the number of `structureLayoutDefs` `<structureLayoutDefs>` can accept.

Exemple:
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

# Editing the `QuestScriptDef`

Most of the quests use the `QuestNode_GetSitePartDefsByTagsAndFaction` node. If yours don't, add it in `QuestScriptDef/root[Class="QuestNode_Sequence"]/nodes`.
You can now add the defName of the `SitePartDef` you created earlier to `<sitePartsTags>`.

Exemple (abandonned factory quest from Vanilla Faction Expanded Mechanoid):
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

## Add ennemies to quest map

The `SitePartDef` we created earlier won't spawn ennemies. That's why this framework also contain the premade `KCSG_EnnemiesPresence` `SitePartDef`.
If you add it to the `QuestNode_GetSitePartDefsByTagsAndFaction` node, it will spawn ennemies on the quest map. It generate a combat group of pawns using  the current player wealth.

Exemple (abandonned factory quest from Vanilla Faction Expanded Mechanoid):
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

### Want to cusomize the ennemy group?

Create a new `SitePartDef`, a new `GenStepDef` with `KCSG.GenStep_EnnemiesPresence` as a Class and add it to the node instead of `KCSG_EnnemiesPresence`.
Options available:
* `forcedfaction` to force ennemies to spawn part of this faction (map faction owner will also be changed to this faction).
* `spawnOnEdge` if you want ennemies to come from the edge of the map.

Exemple:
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
    </genStep>
  </GenStepDef>
```