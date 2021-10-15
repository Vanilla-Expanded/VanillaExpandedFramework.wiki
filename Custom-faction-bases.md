First, you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

# Create the `KCSG.FactionSettlement` modExtension

This need to be added for the game to know your faction is using the custom generation code. You need to add it to your `FactionDef`, directly or using patches. You now need to determine if you want to use `StructureLayoutDef`, or `SettlementLayoutDef`.

You use `StructureLayoutDef` when your layout(s) is(are) full settlement.
You use `SettlementLayoutDef` when your layouts are rooms that need to be placed to form a settlement.

## Using `StructureLayoutDef`

The `<li>` must contain `<useStructureLayout>True</useStructureLayout>`.
The `<li>` must also contain a list of `StructureLayoutDef`, the list tag is `chooseFromlayouts`. There is no limits in the amount of `StructureLayoutDef` you can use.

Exemple of use (from VFE Vikings, located in the `factionDef` of the mod):
```xml
<modExtensions>
  <li Class="KCSG.FactionSettlement">
    <useStructureLayout>True</useStructureLayout>
    <chooseFromlayouts>
      <li>VFEV_VikingVillage1</li>
      <li>VFEV_VikingVillage2</li>
      <li>VFEV_VikingVillage3</li>
      <li>VFEV_VikingVillage4</li>
      <li>VFEV_VikingVillage5</li>
      <li>VFEV_VikingVillage6</li>
    </chooseFromlayouts>
  </li>
</modExtensions>
```

## Using `SettlementLayoutDef`

The `<li>` must contain `<useStructureLayout>True</useStructureLayout>`.