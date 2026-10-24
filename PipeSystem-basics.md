The goal of this framework is to allow modders to easily create a new pipe system, without any C# coding required. They act similarly to power net: there are producers/users/storages. The framework come with a number of pre-coded utilities. You can easily create building that store, produce, use and convert generated resource to items.

![](https://i.imgur.com/zPIOTYy.png)

This guide will learn you how to make a pipe network.

### Creating the PipeNetDef

This def allows anyone to create a new network type. 
```xml
<PipeSystem.PipeNetDef>
  <defName>VCHE_ChemfuelNet</defName>
  <!-- Tanks marked for transfer will output the bellow amount each net tick (each 100 game ticks)-->
  <transferAmount>100</transferAmount>
  <!-- Maximum converted at once by CompThingToResource (default to -1: no limits) -->
  <convertAmount>10</convertAmount>
  <!-- If you want an alert to be displayed when there isn't any storage built for the network (off by default)-->
  <noStorageAlert>true</noStorageAlert>
  <!-- If noStorageAlert is on and you want alerts to be displayed for storage covered by the fog of war (off by default) -->
  <foggedNetAlert>true</foggedNetAlert>
  <resource>
    <!-- This is the name used in all the comps inspect panels -->
    <name>Chemfuel</name>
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
    <offTexPath>Things/Item/Resource/Chemfuel</offTexPath>
  </resource>
  <!-- All the pipe defs that can be part of this net -->
  <pipeDefs>
    <li>VCHE_ChemfuelPipe</li>
  </pipeDefs>
  <!-- Automatically create a designator that will only deconstructs net pipe(s) -->
  <designator>
    <!-- Texture-->
    <deconstructIconPath>UI/Gizmos/ChemfuelPipes_Deconstruct</deconstructIconPath>
    <!-- Designation category -->
    <designationCategoryDef>VCHE_PipeNetworks</designationCategoryDef>
  </designator>
  <!-- The overlay show up when you select any building that connect to the net -->
  <overlayOptions>
    <!-- <transmitterAtlas></transmitterAtlas> If you don't want to use the premade atlas -->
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
  <!-- List of buildings that won't display alerts if noStorageAlert is on -->
  <alertProofDefs>
    <li>PS_ChemfuelTank</li>
  </alertProofDefs>
  <!-- By default, if a non-pipe building is built next to a pipe, the pipe graphic will be rendered under such building -->
  <!-- Any building on this list won't render pipes under them -->
  <noLinkedGraphicDefs>
    <li>VCHE_ChemfuelTap</li>
  </noLinkedGraphicDefs>

  <!-- Overflow is a "hidden" extra storage in pipe nets. Its main purpose is to avoid wasting produced resources. -->
  <!-- Some buildings, like resource traders, can produce more resource than the pipe net can currently store, thus -->
  <!-- wasting the extra production. Overflow allows to store that tiny bit of extra without wasting it. -->

  <!-- If the overflow should be enabled or not. On by default. -->
  <enableOverflow>true</enableOverflow>
  <!-- The ratio of produced resources to overflow capacity, if any. If production goes down the excess is NOT removed. -->
  <productionToOverflowCapacityRatio>2.0</productionToOverflowCapacityRatio>
  <!-- Minimum amount of overflow the pipe net will have at all times, regardless of production. -->
  <overflowAmount>1.0</overflowAmount>

  <!-- The format (argument passed to float.ToString(String format)) that will be used by the format worker (if relevant). -->
  <!-- For more details, check one of the following pages: -->
  <!-- https://learn.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings -->
  <!-- https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-numeric-format-strings -->
  <resourceAmountFormat>F0</resourceAmountFormat>
  <!-- Supported workers are: -->
  <!-- PipeSystem.ResourceAmountFormatWorker - uses the resourceAmountFormat while formatting. -->
  <!-- PipeSystem.ResourceAmountFormatWorker_DecimalIfSmall - ignores the format. Displays 1/2 decimal places for numbers for numbers smaller than 10/1 -->
  <resourceAmountFormatWorkerType>PipeSystem.ResourceAmountFormatWorker</resourceAmountFormatWorkerType>
</PipeSystem.PipeNetDef>
```

### Creating pipes

Below is an example of a pipe definition. Every lines that have the ⚠️ symbol is mandatory.

```xml
<ThingDef ParentName="BuildingBase">
  <defName>VCHE_ChemfuelPipe</defName>
  <label>chemfuel pipe</label>
  <description>...</description>
  <thingClass>PipeSystem.Building_Pipe</thingClass> ⚠️
  <category>Building</category>
  <graphicData>
    <texPath>Things/Building/Linked/ChemfuelPipes_Atlas</texPath>
    <graphicClass>Graphic_Single</graphicClass>
    <linkType>Basic</linkType> ⚠️
    <!-- Any of the custom link flag. Only used so blueprint connect to buildings -->
    <linkFlags> ⚠️
      <li>Custom7</li>
    </linkFlags>
    <damageData>
      <rect>(0,0.35,1,0.3)</rect>
    </damageData>
  </graphicData>
  <uiIconPath>Things/Building/Linked/ChemfuelPipes_MenuIcon</uiIconPath>
  <uiIconScale>0.7</uiIconScale>
  <building>
    <ai_chillDestination>false</ai_chillDestination>
    <isInert>true</isInert>
    <isEdifice>false</isEdifice>
    <blueprintGraphicData>
      <texPath>Things/Building/Linked/ChemfuelPipes_Blueprint_Atlas</texPath>
    </blueprintGraphicData>
  </building>
  <drawerType>MapMeshOnly</drawerType>
  <altitudeLayer>Conduits</altitudeLayer> ⚠️
  <passability>Standable</passability>
  <leaveResourcesWhenKilled>false</leaveResourcesWhenKilled>
  <statBases>
    <MaxHitPoints>40</MaxHitPoints>
    <WorkToBuild>35</WorkToBuild>
    <Flammability>1.0</Flammability>
  </statBases>
  <placingDraggableDimensions>1</placingDraggableDimensions> ⚠️
  <costList>
    <Steel>2</Steel>
  </costList>
  <comps>
    <li Class="PipeSystem.CompProperties_Resource"> ⚠️
      <pipeNet>VCHE_ChemfuelNet</pipeNet>
    </li>
  </comps>
  <placeWorkers>
    <li>PipeSystem.PlaceWorker_Pipe</li> ⚠️
  </placeWorkers>
  <rotatable>false</rotatable> ⚠️
  <selectable>true</selectable>
  <neverMultiSelect>true</neverMultiSelect>
  <soundImpactDefault>BulletImpact_Metal</soundImpactDefault>
  <terrainAffordanceNeeded>Light</terrainAffordanceNeeded>
  <designationCategory>VCHE_PipeNetworks</designationCategory>
  <constructEffect>ConstructMetal</constructEffect>
  <clearBuildingArea>false</clearBuildingArea>
</ThingDef>
```

### Other buildings

Now you are ready to add all the others buildings your net might need:
* [Resource](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CompProperties_Resource)
* [ResourceStorage](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CompProperties_ResourceStorage)
* [ResourceProcessor](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CompProperties_ResourceProcessor)
* [ResourceTrader](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CompProperties_ResourceTrader)
* [ConvertResourceToThing](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CompProperties_ConvertResourceToThing)
* [ConvertThingToResource](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/CompProperties_ConvertThingToResource)
* [PipeValve](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/PipeValve)

Put your request here: https://github.com/Vanilla-Expanded/VanillaExpandedFramework/issues/39