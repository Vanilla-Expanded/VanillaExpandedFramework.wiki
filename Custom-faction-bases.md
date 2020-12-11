⚠️ First you need to export your own structures ➡️ [Exporting your own structures](https://github.com/AndroidQuazar/VanillaExpandedFramework/wiki/Exporting-your-own-structures)

To make your own faction use custom bases generation, you need to add the `KCSG.FactionSettlement` modExtension.

Exemple (from Vanilla Faction Expanded Vikings):

Simply replace the structure defName with your own defName. There is no limits in the amount of structure `chooseFrom` can accept.
```xml
<modExtensions>
  <li Class="KCSG.FactionSettlement">
    <chooseFrom>
      <li>VFEV_Viking_Village_1</li>
      <li>VFEV_Viking_Village_2</li>
      <li>VFEV_Viking_Village_3</li>
      <li>VFEV_Viking_Village_4</li>
      <li>VFEV_Viking_Village_5</li>
      <li>VFEV_Viking_Village_6</li>
    </chooseFrom>
  </li>
</modExtensions>
```

The extension can also be added using patches.