Now that you have exported your own structure(s) (see [Exporting buildings](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-buildings) if you didn't), you can use them to create custom settlement for factions.

## Create the `KCSG.CustomGenOption` modExtension

Add the extension to your faction. You need to add it to your `FactionDef`, directly or using patches. Use `StructureLayoutDef` when your layout should be a full settlement. Use `SettlementLayoutDef` when your layouts are rooms that need to be randomly placed to create a settlement.

```xml
<modExtensions>
  <li Class="KCSG.CustomGenOption">
    <!-- The following option will prevent lake/marsh and
         patches in general to generate. Use this if you 
         don't want your settlement to have to use bridges -->
    <preventBridgeable>true</preventBridgeable>
  </li>
</modExtensions>
```

If you are using it for your own faction, simply add the extension to its definition. Else, you can use a patch:
```xml
<Operation Class="PatchOperationFindMod">
  <mods>
    <li>Royalty</li>
  </mods>

  <match Class="PatchOperationAddModExtension">
    <xpath>/Defs/FactionDef[defName="Empire"]</xpath>
    <value>
      <li Class="KCSG.CustomGenOption">
        <preventBridgeable>true</preventBridgeable>
        [...]
      </li>
    </value>
  </match>
</Operation>
```

## Using `StructureLayoutDef`

You will need to add a list of `StructureLayoutDef` (list tag is `chooseFromlayouts`) in the modExtension. There are no limits in the amount of `StructureLayoutDef` you can use. Layouts mods requirements, if any, will be applied at generation. Example of list:
```xml
<chooseFromlayouts>
  <li>Wiki_Struct1</li>
  <li>Wiki_Struct2</li>
  <li>...</li>
</chooseFromlayouts>
```

There are a couple of options you can use:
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

You will need to add a list of `SettlementLayoutDef` (list tag is `chooseFromSettlements`) in the modExtension. There are no limits in the amount of `SettlementLayoutDef` you can use. Example of list:
```xml
<chooseFromlayouts>
  <li>Wiki_SettlementDef1</li>
  <li>Wiki_SettlementDef2</li>
  <li>...</li>
</chooseFromlayouts>
```

### Creating `SettlementLayoutDef`s

