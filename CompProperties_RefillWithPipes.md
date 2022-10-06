You can add this comp to any other building that has CompRefuelable or that is an [ItemProcessor](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Item-Processor-Basics). It allows it to connect to nets, and fill up using the net resources.

```xml
<li Class="PipeSystem.CompProperties_RefillWithPipes">
  <pipeNet>VCHE_ChemfuelNet</pipeNet>
  <thing>Chemfuel</thing>
</li>
```

Note:

In the PipeNetDef, there is this option:
```xml
<linkToRefuelables>
  <!-- You can add as many as you want -->
  <li>
    <!-- Connect to all chemfuel building -->
    <thing>Chemfuel</thing>
    <!-- 1 in pipenet: 1 when refueling -->
    <ratio>1</ratio>
  </li>
</linkToRefuelables>
```
It adds CompProperties_RefillWithPipes to all buildings that have CompRefuelable and that can be refuelled using `thing`. This option **do not** add the comp to ItemProcessors.