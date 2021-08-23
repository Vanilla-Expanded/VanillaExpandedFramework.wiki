You can now add toggables patches, they can be turned on/off from the Vanilla Framework Expanded settings :

![Framework settings](https://i.imgur.com/6TBfZ1e.png)

This is how to define them (exemple from Vanilla Expanded - Royalty Patches), they still need to be in the Patches folder :

```xml
<Operation Class="VFECore.PatchOperationToggableSequence">
  <enabled>False</enabled>
  <label>Allow royals to use double fur bed:</label>
  <mods>
    <li>Vanilla Factions Expanded - Vikings</li>
  </mods>
  <operations>
    <li Class="PatchOperationAdd">
      <xpath>/Defs/RoyalTitleDef[defName="Acolyte"]/bedroomRequirements//li[3]/things</xpath>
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
</Operation>
```