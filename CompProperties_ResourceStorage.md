This comp can be added to any building. It allows said building to connect to other buildings in the net and act as storage.

### Basic

Below, an example of the comp, the building do not need to tick (🟢 mean it default to true).
```xml
<li Class="PipeSystem.CompProperties_ResourceStorage">
  <!-- Accept a PipeNetDef -->
  <pipeNet>VCHE_ChemfuelNet</pipeNet>
  <!-- Amount that can be stored -->
  <storageCapacity>1500</storageCapacity>
  <!-- False if you don't want the storage bar to show -->
  <drawStorageBar>True</drawStorageBar> 🟢
  <!-- False if you don't want the storage info to show in inspect tab -->
  <addStorageInfo>True</addStorageInfo> 🟢
  <!-- False if player shouldn't be able to transfer content to other comps -->
  <addTransferGizmo>True</addTransferGizmo> 🟢
  <!-- Lenght and Width of the bar -->
  <barSize>(1.3, 0.25)</barSize>
  <!-- 0 mean there is no bar outline -->
  <margin>0.1</margin>
  <!-- Bar center offset -->
  <centerOffset>(0, 0, 0.35)</centerOffset>
  <!-- Only use this if you want the player to be able to tell pawn to extract stuff -->
  <extractOptions>
    <!-- Extract gizmo icon -->
    <texPath>UI/Gizmos/ExtractChemfuel</texPath>
    <!-- Those need to be translation key -->
    <labelKey>VCHE_ExtractChemfuel</labelKey>
    <descKey>VCHE_ExtractChemfuelDesc</descKey>
    <!-- The amount extracted -->
    <extractAmount>150</extractAmount>
    <!-- The thing spawned after extract -->
    <thing>Chemfuel</thing>
    <!-- 1 spawned, 1*X less in the grid -->
    <ratio>X</ratio>
  </extractOptions>
</li>
```

You will also need to add to your def (if `drawStorageBar` is True):
- `<drawerType>MapMeshAndRealTime</drawerType>`

### Advanced usage

If your building have this comp. Use the `GetComp<CompResourceStorage>()` method. Then you have access to:
```c#
// Inherited from CompResource
public virtual PipeNet PipeNet { get; set; }
public virtual bool TransmitResourceNow => true;
public Resource Resource => Props.pipeNet.resource;
public PipeNetManager PipeNetManager { get; private set; }
```