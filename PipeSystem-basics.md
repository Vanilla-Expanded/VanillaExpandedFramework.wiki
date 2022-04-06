The goal of this framework is to allow modders to easily create a new pipe system, without any C# coding required. They act similarly to power net: there are producers/users/storages. The framework come with a number of pre-coded utilities. You can easily create building that store, produce, use and convert generated resource to items.

![](https://i.imgur.com/zPIOTYy.png)

This guide will learn you how to make a pipe network.

### Creating the PipeNetDef

This def allows anyone to create a new network type. 
```xml
<PipeSystem.PipeNetDef>
  <defName>TestNet</defName>
  <resource>
    <name>Chemfuel</name> <!-- This is the name used in all the comps inspect panels -->
    <unit>l</unit> <!-- -->
    <color>(0.68, 0.43, 0.19)</color>
    <offTexPath>Things/Item/Resource/Chemfuel</offTexPath>
  </resource>
  <pipeDefs>
    <li>VCHE_ChemfuelPipe</li>
  </pipeDefs>
  <designator>
    <deconstructIconPath>UI/Gizmos/ChemfuelPipes_Deconstruct</deconstructIconPath>
    <designationCategoryDef>VCHE_PipeNetworks</designationCategoryDef>
  </designator>
  <overlayOptions>
    <overlayColor>(0.68, 0.43, 0.19)</overlayColor>
  </overlayOptions>
  <linkToRefuelables>
    <li>
      <thing>Chemfuel</thing>
      <ratio>1</ratio>
    </li>
  </linkToRefuelables>
</PipeSystem.PipeNetDef>
```