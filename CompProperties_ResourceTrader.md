Allow building to push and pull from net. Those **do not** stop if storage is full (they work the same way power traders work).

### Basic

Below, an example of the comp, the building need to tick if you use the ambient sound.
```xml
<li Class="PipeSystem.CompProperties_ConvertThingToResource">
  <pipeNet>VCHE_ChemfuelNet</pipeNet>
  <!-- Amount used per tick, it it's negative, it's producing -->
  <consumptionPerTick>Chemfuel</consumptionPerTick>
  <!-- Ambient sound -->
  <soundAmbientReceivingResource>SoundDef</soundAmbientReceivingResource>
</li>
```

You will also need to add to your def:
- `<tickerType>Normal</tickerType>`

If you want to use it for a work table, the thingClass need to be either `Building_ResourceWorkTable` or `Building_ResourceWorkTable_HeatPush`. This will make sure the table cannot be used, or is slower (depending on `unpoweredWorkTableWorkSpeedFactor`).

If you want a building to produce heat, and stop when there is no more resource, it's thingClass should be `Building_ResourceHeater`.

### Advanced usage

If your building have this comp. Use the `GetComp<CompConvertToResource>()` method. Then you have access to:
```c#
public string OnSignal
public string OffSignal
public float Consumption
public bool ResourceOn

/// <summary>
/// Check for multiple comps (flickable, schedule, breakdownable, refuelable, powertrader) to determine if
/// resource production can be enabled.
/// </summary>
/// <returns></returns>
public bool CanBeOn()
```
And everything inherited from [CompProperties_Resource](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/CompProperties_Resource);