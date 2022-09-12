- `FactionSettlement` can no longer be used as a defModExtension. Replaced by `CustomGenOption`.
- Terrain related tag are no longer used and should be removed (`isTerrain` & `terrain`)
- Layout terrains should now be in its own tag: `terrainGrid`. If upgrading an old layout, you can copy the `li` in `layouts` that contains terrains name (usually the first or second).

### FallingStructure
- `weightedStruct` tag renamed to `structures`
- structure inside `structures` can no longer have parentheses