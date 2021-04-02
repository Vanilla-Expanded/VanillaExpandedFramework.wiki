The Apparel module of the framework has one comp class that can be added to any apparel item to provide special behaviours:

* CompProperties_SwitchApparel: New Comp that allows switching between different apparels, but only if they have the same layers and bodypartgroups.

# How do I use this code?

It is a comp classes, so you just add it in XML in the `<comps>` tag of the apparel item you want to be able to be swapped.

```
<comps>
	<li Class="VanillaApparelExpanded.CompProperties_SwitchApparel">
		<SwitchTo></SwitchTo>                   //ThingDef to switch to
		<graphicPath></graphicPath>             //graphicPath for the gizmo icon (default is UI/Gizmo/Switch)		
		<label></label>                         //description label for the gizmo
	</li>
</comps>
```
