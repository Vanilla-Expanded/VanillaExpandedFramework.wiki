First, you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

Add the following ScenPart to your scenario:

```xml
<li Class="KCSG.ScenPart_AddStartingStructure">
  <def>VFEC_AddStartingStructure</def>
  <structureLabel>An abandoned factory</structureLabel>
  <nearMapCenter>True</nearMapCenter>
  <chooseFrom>
    <li>VFEM_Factory1</li>
    <li>VFEM_Factory2</li>
    <li>VFEM_Factory3</li>
    <li>VFEM_Factory4</li>
    <li>VFEM_Factory5</li>
    <li>VFEM_Factory6</li>
    <li>VFEM_Factory7</li>
    <li>VFEM_Factory8</li>
  </chooseFrom>
</li>
```

* You can modify the `structureLabel` with your own text. It will be showed on the scenario page:

![](https://i.imgur.com/N5v4wEN.png)

* You can change `nearMapCenter` to false, in that case, the game will choose a place to spawn the structure on the map.
* Add your own `StructureLayoutDef` in `chooseFrom`, no limit in the amount.
* Add `<spawnPartOfEnnemyFaction>True</spawnPartOfEnnemyFaction>` if you want the structure to be owned by a random hostile faction.
* Add `<spawnConduits>False</spawnConduits>` if you don't want conduit to be spawned under every impassable/doors. Useful when you already placed conduit in your structure, and want the player to repair the net himself.

It can also be used to spawn starting pawns and equipments. In some cases, you might want to spawn pawns in a specific room of your structure. In that case you will need to:
* Set `nearMapCenter` to `True`
* Add `<spawnTheStartingPawn>True</spawnTheStartingPawn>`
That's it for the defModExtension itself. Now we need to edit the structures layouts referenced in `chooseFrom`.
We can add spawn point to them. These are calculated from map center:

| -1,-1 | 0,-1 | 1,-1 |
|---|---|---|
| -1,0 | 0,0 | 1,0 |
| -1,1 | 0,1 | 1,1 |

Now add them to the structure def using:
```xml
<spawnAt>
  <li>0,0</li> <!-- Map center -->
</spawnAt>
```