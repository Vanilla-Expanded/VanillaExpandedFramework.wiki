- `FactionSettlement` can no longer be used as a defModExtension. Replaced by `CustomGenOption`.


### SymbolDef
- Terrain related tag are no longer used and should be removed (`isTerrain` & `terrain`). This mean all terrains symbolDefs need to be removed.
- Removed obsolete `lordJob` tag.

### StructureLayoutDef
- Layout terrains should now be in its own tag: `terrainGrid`. If upgrading an old layout, you can copy the `li` in `layouts` that contains terrains name (usually the first or second `li`).

### FallingStructure
- `weightedStruct` tag renamed to `structures`
- structure inside `structures` can no longer have parentheses