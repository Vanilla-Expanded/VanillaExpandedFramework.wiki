This DefModExtension can be added to weather defs, in their `<modExtensions>` tag. You also need to add `<li>WeatherOverlay_Effects</li>` to `<overlayClasses>`.

Here is an example:
```xml
<li Class="VFECore.WeatherEffectsExtension">
  <ticksInterval>1000</ticksInterval>                 <!-- Do effects ticks interval -->
  <severity>0.010</severity>                          <!-- Initial and added severity to hediffs -->
  <hediffs>                                           <!-- Hediffs added to pawns -->
    <li>
      <hediffDefName>ToxicBuildup</hediffDefName>     <!-- Hediff defName -->
      <affectingStat>ToxicSensitivity</affectingStat> <!-- Stat taken into account for severity -->
    </li>
  </hediffs>
  <causesRotting>True</causesRotting>                 <!-- Should it rott things -->
  <killingPlants>false</killingPlants>                <!-- Should it kill plants -->
</li>
```