This comp can be added to any building. It's the most basic comp that exist within the framework. It allows said building to connect to other buildings in the net.

### Basic

Below, an example of the comp, the building do not need to tick.
```xml
<li Class="PipeSystem.CompProperties_Resource">
  <!-- Accept a PipeNetDef -->
  <pipeNet>TestNet</pipeNet>
</li>
```

### Advanced usage

If your building have this comp, and you want to access the PipeNet. Use the `GetComp<CompResource>()` method. Then you have access to:
```c#
public virtual PipeNet PipeNet { get; set; }
public virtual bool TransmitResourceNow => true;
public Resource Resource => Props.pipeNet.resource;
public PipeNetManager PipeNetManager { get; private set; }
```