⚠️ First you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

## Create settlement layout def

`KCSG.SettlementLayoutDef` are what's used by the modExtension to know wich layout to use, the size of the base and much more!

With it you can:

### Use multiple layouts

⚠️ This is subject to changes in coming updates

In that case you will need to set a `gridSize` different to `settlementSize`, all the structure you are going to use for this settlement def should be able to be contained in a square of this size.
* Use `<vanillaLikeDefense>` to set if vanilla defense should be used.
* Use `<path>` to set if you want to have path between the structures.
* Use `<pathType>` to set the type of path to be used (need a `TerrainDef`)
* Use `<pathWidth>` to set the path width (space between room)
* `<roomLayout>` should contain multiple `StructureLayoutDef`

### Use only one layout

In this case both `gridSize` and `settlementSize` should be equal.
* `<roomLayout>` should contain only one `StructureLayoutDef`

### Option usable in both cases

* `<clearEverything>` will remove all non walkable object before generation if set to `true`
* `<requireRoyalty>` if set to true, all non-royalty users won't see this `SettlementLayoutDef` ingame.

## Add the `KCSG.FactionSettlement` modExtension

This need to be added so the game know your faction is using the custom generation code.

Exemple (from Vanilla Faction Expanded Vikings):

Simply replace the `SettlementLayoutDef` defName with your own defName. There is no limits in the amount of `SettlementLayoutDef` `chooseFrom` can accept.
```xml
<modExtensions>
  <li Class="KCSG.FactionSettlement">
    <chooseFrom>
      <li>VFEV_Viking_Village_1</li>
      <li>VFEV_Viking_Village_2</li>
      <li>VFEV_Viking_Village_3</li>
      <li>VFEV_Viking_Village_4</li>
      <li>VFEV_Viking_Village_5</li>
      <li>VFEV_Viking_Village_6</li>
    </chooseFrom>
  </li>
</modExtensions>
```

The extension can also be added using patches.