[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Animal-Behaviours-Def-Extensions)

AnimalStatExtension allows you to add new entries to the animal stats that appear in the animal info panel (the one that gives you the amounts of meat they produce, their lifespan, etc).

```c#
public class AnimalStatExtension : DefModExtension
    {
        public List<string> statToAdd = null;
        public List<string> statValues = null;
        public List<string> statDescriptions = null;
    }
```

It also allows you to put an image of an animal in its info card

```c#
        public bool showImageInInfoCard = false;
        public string ImageToShowInInfoCard = "UI/EmptyImage";
```
Image is recommended to be 300 x 300 px and have a transparent background.

# How to use this code?

As an example of AnimalStatExtension, the Lernaean Hydra in Magical menagerie uses this to display details about its roles and ranged abilities. All entries point to translateable strings in Languages/English/Keyed/Misc_Gameplay.xml

```xml
<modExtensions>
	<li Class="VEF.AnimalBehaviours.AnimalStatExtension">			
		<statToAdd>
			<li>MM_SecondaryRole</li>
			<li>MM_PrimaryRole</li>
			<li>MM_RangedAttacks</li>					
		</statToAdd>
		<statValues>
			<li>MM_Tank</li>
			<li>MM_DamageRanged</li>
			<li>MM_Yes</li>					
		</statValues>
		<statDescriptions>
			<li>MM_VenomousTankDesc</li>
			<li>MM_DamageRangedDOTDesc</li>
			<li>MM_Ranged</li>
		</statDescriptions>					
	</li>
</modExtensions>
```