### Others
- `FactionSettlement` can no longer be used as a defModExtension. Replaced by `CustomGenOption`.
- Now fully work with VE mountableOnWall
- Layouts can now be tested right after export (without reloading the game) with the "Quickspawn temp structure" debug option.
- Pawn and corpse symbols are now auto generated (it is still possible to customize them).

### CustomGenOption
- `useStructureLayout` no longer needed and removed.
- `shouldRuin` no longer required and removed.
- `ruinSymbolResolvers` renamed to `symbolResolvers`.

### FallingStructure
- `weightedStruct` tag renamed to `structures`
- structure inside `structures` can no longer have parentheses

### GenStep_CustomStructureGen
- `shouldRuin` no longer required and removed.
- `ruinSymbolResolvers` renamed to `symbolResolvers`.

### SymbolDef
- Terrain related tag are no longer used and should be removed (`isTerrain` & `terrain`). This mean all terrains symbolDefs need to be removed.
- Removed obsolete `lordJob` tag.

### StructureLayoutDef
- Layout terrains should now be in its own tag: `terrainGrid`. If upgrading an old layout, you can copy the `li` in `layouts` that contains terrains name (usually the first or second `li`).