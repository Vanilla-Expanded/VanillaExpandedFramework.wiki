[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Weapons-Basics)

The Weapons module of Vanilla Expanded Framework adds several types of Damage Workers that can be used:

* DamageWorker_BombNoCamShake: A type of bomb damage that doesn't produce a camera shake like the base game Bomb damage.
* DamageWorker_ExtinguishNoCamShake: Same, but for Extinguish damage (like firefoam poppers).
* DamageWorker_FlameNoCamShake: Same, but for Flame.
* DamageWorker_PushBackAttackMelee: melee attacks that do pushback. Used in conjunction with [Damage Extension](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/DamageExtension)

# How do I use this code?

Damage Workers must be added as a custom class of the desired DamageDef. For example, the gravity hammer damage in Vanilla Factions Expanded - Pirates:

```xml
<DamageDef ParentName="BluntBase">
    <defName>VFEP_GravityHammerAttack</defName>
    <deathMessage>{0} has been smashed to death.</deathMessage>
    <label>gravity hammer attack</label>
    <workerClass>VEF.Weapons.DamageWorker_PushBackAttackMelee</workerClass>
	<modExtensions>
		<li Class="VEF.Weapons.DamageExtension">
			<pushBackDistance>3</pushBackDistance>
			<soundOnDamage>DropPod_Open</soundOnDamage>
		</li>
	</modExtensions>
</DamageDef>
```