ConditionalStatAffecters allow a gene to apply a stat modifier when certain conditions are met, such as "under sunlight". The Framework adds a bunch of new ConditionalStatAffecters: 

* **ConditionalStatAffecter_Armor**: Stats are modified if the subject is wearing armor, defined as any apparel made of metal OR containg the "ApparelArmor" tag OR a Warcasket from Vanilla Factions Expanded - Pirates
* **ConditionalStatAffecter_BelowZero**: Stats are modified if the subject is in a below zero environment (in Celsius)
* **ConditionalStatAffecter_OverFortyDegrees**: Stats are modified if the subject is in an environment with a temperature above 40ºC
* **ConditionalStatAffecter_Water**: Stats are modified if the subject is in a terrain that is water
* **ConditionalStatAffecter_DryLand**: Stats are modified if the subject is in a terrain that is NOT water
* **ConditionalStatAffecter_NoSunlight**: Stats are modified if the subject is in a tile that is NOT under direct sunlight

# How do I use this code?

You'll add these with the conditionalStatAffecters tag in a GeneDef:

```
<GeneDef>
	<conditionalStatAffecters>	
		<li Class="VanillaGenesExpanded.ConditionalStatAffecter_Water">
			<statFactors>
				<MoveSpeed>3</MoveSpeed>				
			</statFactors>
		</li>
	</conditionalStatAffecters>
        .
        .
        .
</GeneDef>
```