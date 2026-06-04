[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weapon-Def-Extensions)

Verb_MakeshiftShoot is a verb class that turns a weapon into a makeshift weapon from Vanilla Weapons Expanded - Makeshift

# How do I use this code?

This verb class is added to the <verbClass> tag of the verb you want to add it to.

```xml
      <verbClass>VEF.Weapons.Verb_MakeshiftShoot</verbClass>
```

You will also need [MakeshiftProperties](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/MakeshiftProperties) in the weapon!

For example, the makeshift pistol in Vanilla Weapons Expanded - Makeshift:
```xml
<verbs>
	<li>
		<verbClass>VEF.Weapons.Verb_MakeshiftShoot</verbClass>
		<hasStandardCommand>true</hasStandardCommand>
		<defaultProjectile>VWE_Bullet_MakeshiftPistol</defaultProjectile>
		<warmupTime>0.6</warmupTime>
		<range>19.9</range>
		<ticksBetweenBurstShots>10</ticksBetweenBurstShots>
		<soundCast>Shot_Autopistol</soundCast>
		<soundCastTail>GunTail_Light</soundCastTail>
		<muzzleFlashScale>9</muzzleFlashScale>
	</li>
</verbs>

```

And then:

```xml
<modExtensions>
	<li Class="VEF.Weapons.MakeshiftProperties">
		<shots>0~1</shots>
	</li>
</modExtensions>
```

# Current limitation

At the moment Verb_MakeshiftShoot inherits from Verb_ShootWithSmoke, and that needs [MoteProperties](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/MoteProperties) to be defined too. If you need them to be separated please let us know
