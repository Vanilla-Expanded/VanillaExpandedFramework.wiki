[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weapons-Basics)

The Weapons module adds several def mod extensions:

* [AutoRefuel Manned Turrets](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/AutoRefuelMannedTurrets): For use with CompProperties_Mannable turrets
* [Damage Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DamageExtension): Provides some extra functionality for damages
* [Expanded show turret radius extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/ExpandedShowTurretRadiusExtension): Provides some extra functionality for turrets
* [Heavy Weapon](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/HeavyWeapon): Provides some extra functionality for a weapon, turning it into a heavy weapon from Vanilla Weapons Expanded - Heavy weapons
* [Makeshift Properties](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/MakeshiftProperties): Provides some extra functionality for a weapon, turning it into a makeshift weapon from Vanilla Weapons Expanded - Makeshift
* [Mote Properties](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/MoteProperties): Provides some extra functionality for a weapon, making it produce motes when firing
* [Projectile Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/ProjectileExtension): Provides some extra functionality for projectiles
* [Weapon Trait Def Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/WeaponTraitDefExtension): Provides new functionality for Odyssey's ranged weapon traits. **IMPORTANT**: This requires a feature to be toggled, learn how here: [OptionalFeatures](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/OptionalFeatures)

# How do I use this code?

Def Extensions are added to the `<modExtensions>` tag of the def you want to add them to.

If you aren't sure if the def ALREADY has an extension (for example, if you think another mod will add their own), always use XPATH (xml patching) to add an extension, as there is already a PatchOperationAddModExtension to ensure they don't collide.