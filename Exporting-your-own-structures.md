## Export tools

To create a structure layout, you just need to build the structure in-game, and then use the export tool provided. You need to enable dev-mode to see the tools below:
- The "Export" tool
- The "Export from area" tool

### Export tool

Can be used for structures with a max size of 51*51. Will export everything located in the square.

![](https://i.imgur.com/Qi6h1g4.png)

Now let's say you only wanted to export the room itself, and exclude the columns, in that case use the "Export from area" tool.

### Export from area tool

Can be used to export structure without size limitation. Allow to export non-square rooms.

![](https://i.imgur.com/oT0kCYx.png)

## The export window

No matter which tool you will be using, the export window will show up:

![](https://i.imgur.com/1MKMKpg.png)

- You now need to choose a defName for this structure. Good practice is to add an identifier (for example, VFEM for Vanilla Faction Expanded Mechanoid) before your defName. It will prevent incompatibilities with other mods.
- You can tag a structure to only be chosen when royalty is found. ⚠️ Don't use only royalty only structures, always add at least one non royalty alternative.
- You can also add tags to a structure, this is only needed if you plan on using the structure with `SettlementDef`. All tags added will appears on the windows and can then be deleted.
- Symbols defName and symbol prefix are required. Prefix is an identifier (for example VFEM for Vanilla Faction Expanded Mechanoid). This will prevent incompatibilities with other mods.

Now that you are done, you can copy the structure layout, paste in your mod Defs folder, and do the same for the symbols.

:warning: It is possible that no new symbols are needed, that's because a lot of vanilla symbols are already exported in this framework.

You should have something looking like this (examples are from Vanilla Faction Expanded: Mechanoid):
> layouts `<li>` have been reduced for visibility

```xml
<KCSG.StructureLayoutDef>
  <defName>VFEM_BroadcastingStation1</defName>
  <layouts>
    <li>...</li>
    <li>...</li>
  </layouts>
  <roofGrid>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,1,1,1,1,1,1,1,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
    <li>.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.,.</li>
  </roofGrid>
</KCSG.StructureLayoutDef>
```

And symbolDefs:

```xml
  <KCSG.SymbolDef>
    <defName>VFE_Turret_ChargeBlasterCannon</defName>
    <thing>VFE_Turret_ChargeBlasterCannon</thing>
    <symbol>VFE_Turret_ChargeBlasterCannon</symbol>
  </KCSG.SymbolDef>

  <KCSG.SymbolDef>
    <defName>VFE_MechanoidEnginesSmall_South</defName>
    <thing>VFE_MechanoidEnginesSmall</thing>
    <rotation>South</rotation>
    <symbol>VFE_MechanoidEnginesSmall_South</symbol>
  </KCSG.SymbolDef>

  <KCSG.SymbolDef>
    <defName>VFE_AssemblyPod</defName>
    <thing>VFE_AssemblyPod</thing>
    <symbol>VFE_AssemblyPod</symbol>
  </KCSG.SymbolDef>
```