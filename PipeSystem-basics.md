The goal of this framework is to allow modders to easily create a new pipe system, without any C# coding required. They act similarly to power net: there are producers/users/storages. The framework come with a number of pre-coded utilities. You can easily create building that store, produce, use and convert generated resource to items.

![](https://i.imgur.com/zPIOTYy.png)

This guide will learn you how to make a pipe network.

### Creating the PipeNetDef

This def allows anyone to create a new network type. 
```xml
<PipeSystem.PipeNetDef>
  <defName>TestNet</defName>
  <resource>
    <name>Thing</name> <!-- This is the name used in all the comps inspect panels -->
    <unit>l</unit> <!-- This is the unit, also used in all comps inspect panels -->
    <color>(0.68, 0.43, 0.19)</color> <!-- This is the resource color, it will be used by all storages of this net -->
    <offTexPath>UI/ThingOff</offTexPath> <!-- This is the texture that will be used to indicate a building is missing resource -->
  </resource>
  <pipeDefs> <!-- All the pipe defs that can be part of this net -->
    <li>VCHE_ChemfuelPipe</li>
  </pipeDefs>
  <designator> <!-- Automatically create a designator that will only deconstructs building contained in pipeDefs -->
    <deconstructIconPath>UI/Gizmos/ChemfuelPipes_Deconstruct</deconstructIconPath> <!-- Texture-->
    <designationCategoryDef>VCHE_PipeNetworks</designationCategoryDef> <!-- Designation category -->
  </designator>
  <overlayOptions>
    <!-- <transmitterAtlas></transmitterAtlas> Only if you don't want to use the premade atlas -->
    <overlayColor>(0.68, 0.43, 0.19)</overlayColor> <!-- -->
  </overlayOptions>
  <linkToRefuelables>
    <li>
      <thing>Chemfuel</thing>
      <ratio>1</ratio>
    </li>
  </linkToRefuelables>
</PipeSystem.PipeNetDef>
```