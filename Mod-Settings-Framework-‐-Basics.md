The mod settings framework is a simple tool that allows any modder to quickly and easily create and manage mod settings for their mod with the need for C#! It can be fully done with only a few simple XMLs and uses xpathing/patching for most of its applications. More complex options that do require C# can also be integrated.

# Basic Setup:

In your "Defs" folder create a new folder called "ModOptionCategories", inside create a new XML file called "ModOptionCategories.xml". 
It should look something like this:
```
	<ModSettingsFramework.ModOptionCategoryDef>
		<defName>RG_Core</defName>
		<label>General</label>
		<modSettingsName>ReGrowth</modSettingsName>
		<modPackageSettingsID>ReGrowth.BOTR.Core</modPackageSettingsID>
		<order>0</order>
	</ModSettingsFramework.ModOptionCategoryDef>
```