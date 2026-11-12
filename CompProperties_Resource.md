This comp can be added to any building. It's the most basic comp that exist within the framework. It allows said building to connect to other buildings in the net.

### Basic

Below, an example of the comp, the building do not need to tick.
```xml
<li Class="PipeSystem.CompProperties_Resource">
  <!-- Accept a PipeNetDef -->
  <pipeNet>TestNet</pipeNet>
  <!-- If you plan on using the premade sustainer methods -->
  <sustainer>SoundDef</sustainer>
  <!-- If the basic inspect string data should be displayed or not. -->
  <!-- This includes: not connected, stored amount, production data, and god mode data. -->
  <!-- This can be useful if applying multiple different resource comps on a single building. -->
  <displayBasicInspectStringData>true</displayBasicInspectStringData>
  <!-- Translation key that will be used for the not connected text. List of all named arguments in a section below. -->
  <notConnectedKey>TestNetNotConnectedKey</notConnectedKey>
  <!-- . List of all named arguments in a section below. -->
  <pipeNetStoredKey>TestNetPipeNetStoredKey</pipeNetStoredKey>
</li>
```

### Advanced usage

If your building have this comp, and you want to access the PipeNet. Use the `GetComp<CompResource>()` method. Then you have access to:
```c#
public virtual PipeNet PipeNet
public virtual bool TransmitResourceNow
public Resource Resource
public PipeNetManager PipeNetManager

/// <summary>
/// Try spawn sustainer
/// </summary>
public void StartSustainer();

/// <summary>
/// End and remove sustainer
/// </summary>
public void EndSustainer();

/// <summary>
/// If have an ambient sound, and should be active now, maintain it
/// If it is null or ended, recreate it.
/// If it shouldn't make sound, end it and null it.
/// </summary>
/// <param name="check">Should make sound?</param>
public void UpdateSustainer(bool check);
```

### Translation arguments

Currently, this comp only uses [default PipeSystem arguments](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/PipeSystem-basics#translation-arguments).