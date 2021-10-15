First, you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

# Create the `KCSG.CustomGenOption` modExtension

This need to be added for the game to know your faction is using the custom generation code. You need to add it to your `FactionDef`, directly or using patches. You now need to determine if you want to use `StructureLayoutDef`, or `SettlementLayoutDef`.

You use `StructureLayoutDef` when your layout(s) is(are) full settlement.
You use `SettlementLayoutDef` when your layouts are rooms that need to be placed to form a settlement.

## Using `StructureLayoutDef`

### Mod Extension

The `<li>` must contain `<useStructureLayout>True</useStructureLayout>`.

The `<li>` must also contain a list of `StructureLayoutDef`, the list tag is `chooseFromlayouts`. There are no limits in the amount of `StructureLayoutDef` you can use. Layouts mods restriction will be applied at generation, if any.

Example of use (from Vanilla Faction Expanded Medieval):
```xml
<modExtensions>
  <li Class="KCSG.CustomGenOption">
    <useStructureLayout>True</useStructureLayout>
    <chooseFromlayouts>
      <li>VFEM_Castle1</li>
      <li>VFEM_Castle2</li>
      <li>VFEM_Castle3</li>
      <li>VFEM_Castle4</li>
      <li>VFEM_Castle5</li>
      <li>VFEM_Castle6</li>
    </chooseFromlayouts>
  </li>
</modExtensions>
```

### Options

* Add `<tryFindFreeArea>True</tryFindFreeArea>` if you want the structure to not be generated in the center, but in a free of mountain space (will default to center if no such space exist).
* Ruin option:
```xml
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
```

## Using `SettlementLayoutDef`

The `<li>` must contain `<useStructureLayout>True</useStructureLayout>`.