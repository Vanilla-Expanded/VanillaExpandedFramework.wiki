# Export tools

To create a structure layout, you just need to build the structure in-game, and then use the export tool provided. You need to enable dev-mode to see the tools below:
- The "Export" tool
- The "Export from area" tool

## Export tool

Can be used for structures with a max size of 51*51. Will export everything located in the square.

![](https://i.imgur.com/Qi6h1g4.png)

## Export from area tool

Can be used to export structure without size limitation. Allow to export non-square rooms.

![](https://i.imgur.com/oT0kCYx.png)

# The export window

No matter which tool you will be using, the export window will show up:

![](https://i.imgur.com/yzknI0i.png)

- You now need to choose a defName for this structure (don't add the prefix here, there is another input field for it).

- You can set the exported structure as a stockpile, this is only useful if you plan on using the structure with [`SettlementDef`](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Custom-faction-bases#using-settlementlayoutdef).

- By default, power conduit are spawned under all impassable buildings and doors (only for industrial+ factions). This can be disabled here.

- Filth isn't exported by default, it can be enabled here.

- Structure defName prefix field is required. Prefix is an identifier (for example, VFEM for Vanilla Faction Expanded Mechanoid). This will also be used as symbol prefix, and should prevent incompatibilities with other mods.

- You can also add tags to a structure, this is only needed if you plan on using the structure with [`SettlementDef`](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Custom-faction-bases#using-settlementlayoutdef). Simply use the input field and then press "Add tag". All added tags will be displayed, with the option to remove them.

- You can also add mods required (the package ID!) for a structure to be used in-game (note that if you use modded stuff to build stuffable buildings and the mod isn't loaded, the stuff will be replaced automatically). 

Now that you are done, you can copy the structure layout, paste in a file inside your mod Defs folder, and do the same for the symbols.

:warning: It is possible that no new symbols are needed, that's because all vanilla symbols are already exported automatically.

You should have something looking like this (examples are from Vanilla Faction Expanded: Medieval):
> `<li>` have been reduced for visibility

```xml
<KCSG.StructureLayoutDef>
  <defName>VFEM_Castle1</defName>
  <layouts>
    <li>...</li>
    <li>...</li>
  </layouts>
  <roofGrid>
    <li>.,.,.</li>
    <li>.,.,.</li>
  </roofGrid>
  <tags>
    <li>MedievalKingdom</li>
  </tags>
</KCSG.StructureLayoutDef>
```

And symbolDefs:

```xml
  <KCSG.SymbolDef>
    <defName>VFEM_CobblestoneWall_ChunkGranite</defName>
    <thing>VFEM_CobblestoneWall</thing>
    <stuff>ChunkGranite</stuff>
  </KCSG.SymbolDef>

  <KCSG.SymbolDef>
    <defName>VFEM_LowRockWall_ChunkGranite</defName>
    <thing>VFEM_LowRockWall</thing>
    <stuff>ChunkGranite</stuff>
  </KCSG.SymbolDef>

  <KCSG.SymbolDef>
    <defName>VFEM_WineBarrel_North</defName>
    <thing>VFEM_WineBarrel</thing>
    <rotation>North</rotation>
  </KCSG.SymbolDef>
```

# Customizing symbols

Create the symbol, then add it to the layout (search and replace make it easy!). 

## CryptosleepCasket, CorpseCasket and any building that inherit from them

If you're planning to use a building which can contain pawn, you will need to create a custom symbol. For example:
```xml
<KCSG.SymbolDef>
  <defName>MyCasket_West</defName>
  <thing>CryptosleepCasket</thing>
  <rotation>West</rotation>
  <containPawnKindAnyOf> <!-- All the possible pawnKindDefs -->
    <li>pawn1</li>
    <li>pawn2</li>
  </containPawnKindAnyOf>
  <containPawnKindForPlayerAnyOf> <!-- If the map faction is Player, those pawnkinds are used -->
    <li>pawnforPlayer1</li>
    <li>pawnforPlayer2</li>
  </containPawnKindForPlayerAnyOf>
  <chanceToContainPawn>0.1</chanceToContainPawn>
  <spawnPartOfFaction>true</spawnPartOfFaction> <!-- If the map faction is Player, pawn is spawned part of it -->
</KCSG.SymbolDef>
```

## Crate and any building that inherit from it
```xml
<KCSG.SymbolDef>
  <defName>MyCrate_North</defName>
  <thing>AncientHermeticCrate</thing>
  <rotation>North</rotation>
  <thingSetMakerDef>MapGen_AncientComplex_SecurityCrate</thingSetMakerDef> <!-- Can be any thingSetMakerDef -->
  <!-- default is 1, will not spawn stack bigger than the item maxStackSize -->
  <crateStackMultiplier>5</crateStackMultiplier>
</KCSG.SymbolDef>
```

## Pawn symbol
```xml
<KCSG.SymbolDef>
  <defName>PawnSymbol</defName>
  <pawnKindDef>Drifter</pawnKindDef>
  <isSlave>false</isSlave> <!-- Default:false -->
  <spawnPartOfFaction>false</spawnPartOfFaction> <!-- To spawn part of map faction Default:true -->
  <faction>OutlanderRough</faction> <!-- Null for wild pawn -->
  <numberToSpawn>1</numberToSpawn>
  <spawnDead>false</spawnDead> <!-- Default:false -->
  <spawnRotten>false</spawnRotten> <!-- Default:false -->
  <spawnFilthAround>false</spawnFilthAround> <!-- Default:false -->
  <defendSpawnPoint>true</defendSpawnPoint> <!-- Default:false -->
</KCSG.SymbolDef>
```
