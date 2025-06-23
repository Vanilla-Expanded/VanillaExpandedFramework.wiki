This allows you to create shields, defined as "a force field that protects against damage". If you want a regular shield, [we have those too](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Shield-apparel)!

For an apparel (because this can be added to Pawns too!):
- Add `<tickerType>Normal</tickerType>` to it's def

You'll also need a comp class, VEF.Apparels.CompProperties_ShieldBubble:

```
       public float EnergyShieldEnergyMax = 0f;
       public float EnergyShieldRechargeRate = 0f;
       public bool chargeFullyWhenMade;
       public float initialChargePct;
       public bool   blockRangedAttack = true;
       public bool   blockMeleeAttack  = false;
       public bool dontAllowRangedAttack = false;
       public bool dontAllowMeleeAttack = false;
       public string shieldTexPath;
       public bool	showWhenDrafted;
       public bool	showAlways;
       public bool   showOnHostiles = true;
       public bool   showOnNeutralInCombat;
       public float  minShieldSize = 1.5f;
       public float  maxShieldSize = 2f;
       public Color  shieldColor = Color.white;
       public float  EnergyLossPerDamage = 1f;
       public bool disableRotation;
       public SoundDef absorbDamageSound;
       public SoundDef brokenSound;
       public SoundDef resetSound;
       public string tooltipKey;
```

# How do I use this code?

It is a comp class, so you just add it in XML in the `<comps>` tag. For example, these are the shields for the Siegebreaker armors in Vanilla Armour Expanded:

```
<comps>
	<li Class="VEF.Apparels.CompProperties_ShieldBubble">
		<compClass>VEF.Apparels.CompShieldBubble</compClass>
		<blockRangedAttack>true</blockRangedAttack>
		<blockMeleeAttack>false</blockMeleeAttack>
		<showWhenDrafted>true</showWhenDrafted>
		<showOnHostiles>true</showOnHostiles>
		<showOnNeutralInCombat>true</showOnNeutralInCombat>
		<shieldTexPath>Other/ShieldBubble</shieldTexPath>
		<EnergyShieldRechargeRate>0.1</EnergyShieldRechargeRate>
		<EnergyShieldEnergyMax>100</EnergyShieldEnergyMax>
		<minShieldSize>1.4</minShieldSize>
		<maxShieldSize>1.8</maxShieldSize>
		<disableRotation>true</disableRotation>
	</li>
</comps>
```