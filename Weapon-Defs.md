[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weapons-Basics)

The Weapons module of Vanilla Expanded Framework adds a single new Def:

* ToolsUsableByNonViolentPawnsDef: When added to a weapon, it will be usable by non-violent pawns. useful to define something as a tool.

# How do I use this code?

Defs are added just by creating an XML file for them. Examples:
```xml
<VEF.Weapons.ToolsUsableByNonViolentPawnsDef>
	<defName>Example_ToolsUsableByNonViolentPawns</defName>
	<toolsUsableByNonViolentPawns>			
		<li>MyToolsDefName</li>
	</toolsUsableByNonViolentPawns>							
</VEF.Weapons.ToolsUsableByNonViolentPawnsDef>
```