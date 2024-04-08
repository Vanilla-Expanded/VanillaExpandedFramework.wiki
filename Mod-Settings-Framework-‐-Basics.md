The **Mod Settings Framework** is a simple tool that allows any modder to quickly and easily create and manage mod settings for their mod with the need for C#! It can be fully done with only a few simple XMLs and uses xpathing/patching for most of its applications. More complex options that do require C# can also be integrated.

# Basic Setup:

In your "_Defs_" folder create a new folder called "_ModOptionCategories_", inside create a new XML file called "_ModOptionCategories.xml_". 
It should look something like this (example from ReGrowth: Core):
```
	<ModSettingsFramework.ModOptionCategoryDef>
		<defName>RG_Core</defName>
		<label>General</label>
		<modSettingsName>ReGrowth</modSettingsName>
		<modPackageSettingsID>ReGrowth.BOTR.Core</modPackageSettingsID>
		<order>0</order>
	</ModSettingsFramework.ModOptionCategoryDef>
```
As soon as this XML exists in your mod, the Mod Settings Framework will automatically create a new settings entry for your mod.

# What do the fields do?