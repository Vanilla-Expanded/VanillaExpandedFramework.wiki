⚠️ First you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

# Create the `KCSG.FactionSettlement` modExtension

This need to be added so the game know your faction is using the custom generation code. You need to add it to your `factionDef`. The extension can also be added to other `factionDef` using patches. First thing first, you need to determine if you want to use `StructureLayoutDef`, or `SettlementLayoutDef`.

## Directly use `StructureLayoutDef` for a faction base

The `<li>` must contain `<useStructureLayout>True</useStructureLayout>` if you want to use only `StructureLayoutDef`.
The `<li>` must also contain a list of `StructureLayoutDef`, the list tag is `chooseFromlayouts`. There is no limits in the amount of `StructureLayoutDef` you can use.

Exemple of use (from VFE Vikings, located in the `factionDef` of the mod):
```xml
<modExtensions>
  <li Class="KCSG.FactionSettlement">
    <useStructureLayout>True</useStructureLayout>
    <chooseFromlayouts>
      <li>VFEV_Viking_Village_1</li>
      <li>VFEV_Viking_Village_2</li>
      <li>VFEV_Viking_Village_3</li>
      <li>VFEV_Viking_Village_4</li>
      <li>VFEV_Viking_Village_5</li>
      <li>VFEV_Viking_Village_6</li>
    </chooseFromlayouts>
  </li>
</modExtensions>
```

## Using `SettlementLayoutDef` for a faction base ⚠️⚠️ With the current version of the framework this option isn't yet supported.

- `<useStructureLayout>False</useStructureLayout>` if you want to use `SettlementLayoutDef`.