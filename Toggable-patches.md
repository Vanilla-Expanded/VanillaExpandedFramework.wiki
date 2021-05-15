You can now add toggables patches, they can be turned on/off from the Vanilla Framework Expanded settings :

![Framework settings](https://i.imgur.com/6TBfZ1e.png)

This is how to define them (exemple from Vanilla Expanded - Royalty Patches), they still need to be in the Patches folder :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Operation Class="VFECore.PatchOperationToggable">
  <enabled>False</enabled>
  <mods>
    <li>Vanilla Factions Expanded - Vikings</li>
  </mods>
  <label>Allow royals to use double fur bed:</label>
  <match Class="PatchOperationSequence">
    <operations>
      <li Class="PatchOperationAdd">
        <xpath>/Defs/RoyalTitleDef[defName="Esquire"]/bedroomRequirements//li[3]/things</xpath>
        <value>
          <li>VFEV_DoubleFurBed</li>
        </value>
      </li>
      <li Class="PatchOperationAdd">
        <xpath>/Defs/RoyalTitleDef[defName="Knight" or defName="Praetor" or defName="Baron" or defName="Count" or @Name="BaseEmpireTitleNPC"]/bedroomRequirements//li[4]/things</xpath>
        <value>
          <li>VFEV_DoubleFurBed</li>
        </value>
      </li>
    </operations>
  </match>
</Operation>
```