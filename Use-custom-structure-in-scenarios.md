⚠️ First you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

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