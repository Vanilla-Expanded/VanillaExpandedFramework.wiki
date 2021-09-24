You can now add toggables patches, they can be turned on/off from the Vanilla Framework Expanded settings :

![Framework settings](https://i.imgur.com/6TBfZ1e.png)

This is how to define them (exemple from Vanilla Expanded - Royalty Patches), they still need to be in the Patches folder :

```xml
  <Operation Class="VFECore.PatchOperationToggableSequence">
    <enabled>False</enabled>
    <mods>
      <li>Vanilla Cooking Expanded</li>
      <li>Genetic Rim</li>
    </mods>
    <label>Rat cheese acceptable by royals:</label>
    <operations>
      <li Class="PatchOperationAdd">
        <xpath>/Defs/RoyalTitleDef[defName="Acolyte" or defName="Knight" or defName="Praetor" or defName="Baron" or defName="Count" or @Name="BaseEmpireTitleNPC"]/foodRequirement/allowedDefs</xpath>
        <value>
          <li>VCE_RatCheese</li>
        </value>
      </li>
    </operations>
  </Operation>
```