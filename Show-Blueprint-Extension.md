[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Buildings-Def-Mod-Extensions)

# This extension is now obsolete and should not be used!

Please use [Ghost Graphic Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Ghost-Graphic-Extension) instead, as it supports the same features this does (and more).

For archival reasons, below is the old, unmodified wiki page:

ShowBlueprintExtension allows you to show a building's blueprint when it is in ghost (placement) mode

```c#
public bool showBlueprintInGhostMode = true;
```

# How to use this code?

It is a def extension, so you just add it in XML in the `<modExtensions>` tag. For example, this is the factories in VFE Mechanoids

```xml
<modExtensions>
	<li Class="VEF.Buildings.ShowBlueprintExtension">
		<showBlueprintInGhostMode>true</showBlueprintInGhostMode>
	</li>
</modExtensions>
```
