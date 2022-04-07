The goal of this framework is to allow modders to easily create a new pipe system, without any C# coding required. They act similarly to power net: there are producers/users/storages. The framework come with a number of pre-coded utilities. You can easily create building that store, produce, use and convert generated resource to items.

![](https://i.imgur.com/zPIOTYy.png)

This guide will learn you how to make a pipe network.

### Creating the PipeNetDef

This def allows anyone to create a new network type. 
```xml
<PipeSystem.PipeNetDef>
  <defName>TestNet</defName>
  <resource>
    <!-- This is the name used in all the comps inspect panels -->
    <name>Thing</name>
    <!-- This is the unit, also used in all comps inspect panels -->
    <unit>l</unit>
    <!-- This is the resource color, it will be used by all storages of this net -->
    <color>(0.68, 0.43, 0.19)</color>
    <!-- If this is true, all things connected to net will have this line:
             {name} stored in network: {storedAmount} {unit} 
         Else: {name} excess (stored) in network: {production} {unit}/d ({storedAmount} {unit}) 
         The latter should only be used if you plan to use CompResourceTrader.
    -->
    <onlyShowStored>True</onlyShowStored>
    <!-- This is the texture that will be used to indicate a building is missing resource -->
    <offTexPath>UI/ThingOff</offTexPath>
  </resource>
  <!-- All the pipe defs that can be part of this net -->
  <pipeDefs>
    <li>VCHE_ChemfuelPipe</li>
  </pipeDefs>
  <!-- Automatically create a designator that will only deconstructs building contained in pipeDefs -->
  <designator>
    <!-- Texture-->
    <deconstructIconPath>UI/Gizmos/ChemfuelPipes_Deconstruct</deconstructIconPath>
    <!-- Designation category -->
    <designationCategoryDef>VCHE_PipeNetworks</designationCategoryDef>
  </designator>
  <!-- The overlay show up when you select any building that connect to the net -->
  <overlayOptions>
    <!-- <transmitterAtlas></transmitterAtlas> Only if you don't want to use the premade atlas -->
    <!-- The color of the overlay -->
    <overlayColor>(0.68, 0.43, 0.19)</overlayColor>
  </overlayOptions>
  <!-- If you want the net to automatically connect and refuel other buildings -->
  <linkToRefuelables>
    <!-- You can add as many as you want -->
    <li>
      <!-- Connect to all chemfuel building -->
      <thing>Chemfuel</thing>
      <!-- 1 in pipenet: 1 when refueling -->
      <ratio>1</ratio>
    </li>
  </linkToRefuelables>
</PipeSystem.PipeNetDef>
```