Add the `KCSG.BiomeStructGenExtension` mod extension to your BiomeDef. You can have multiple of those on your def. Example of use below:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<modExtensions>
  <li Class="KCSG.BiomeStructGenExtension">
    <structures>
      <li>
        <layout>Layout1</layout>
        <commonality>0.2</commonality>
      </li>
      <li>
        <layout>Layout2</layout>
        <commonality>0.6</commonality>
      </li>
      <li>
        <layout>Layout3</layout>
        <commonality>1.0</commonality>
      </li>
    </structures>
    <canSpawnInMontains>true</canSpawnInMontains> <!-- False: will not check if cell are walkable -->
    <clearCellRadiusAround>2</clearCellRadiusAround> <!-- canSpawnInMontains need to be false -->
    <spawnCount>80</spawnCount> <!-- Count to spawn -->
    <countScaleHiliness>true</countScaleHiliness> <!-- Should tile hiliness multiply count -->
    <scalingOptions> <!-- Multipliers -->
      <flat>0.5</flat>
      <smallHills>1</smallHills>
      <largeHills>2</largeHills>
      <mountainous>3</mountainous>
    </scalingOptions>
    <postGenerateOre>true</postGenerateOre> <!-- Regnerate ore after spawn -->
    <canSpawnOnBridgeableTerrain>false</canSpawnOnBridgeableTerrain> <!-- Spawn on water... -->
  </li>
</modExtensions>
```