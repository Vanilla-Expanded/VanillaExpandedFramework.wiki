[<- Back](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/wiki/Projectiles)

Expandable projectile def can be used to create flames or other liquid-shaped projectiles that need to expand in size. 

```c#
public int lifeTimeDuration = 100;
public float widthScaleFactor = 1f;
public float heightScaleFactor = 1f;
public Vector3 startingPositionOffset = Vector3.zero;
public float totalSizeScale = 1f;
public new ExpandableGraphicData graphicData;
public int tickFrameRate = 1;
public int finalTickFrameRate = 0;
public int tickDamageRate = 60;
public float minDistanceToAffect;
public bool disableVanillaDamageMethod;
public bool dealsDamageOnce;
public bool reachMaxRangeAlways;
public float arcSize = 2.5f;
public bool debugMode;
public bool wideAtStart;

/// <summary>
/// If true, the projectile motion will stop (and any related triggers, like filth spawning will trigger) the moment fadeout starts. If false, it'll happen after fadeout stops.
/// </summary>
public bool stopMotionOnFadeoutStarted = false;
/// <summary>
/// If set, this fleck will trigger if projectile hits terrain/is uninterrupted, just like a normal projectile. The default vanilla (non-configurable) fleck is "ShotHit_Dirt".
/// </summary>
public FleckDef impactFleck = null;
/// <summary>
/// If true and the hit terrain has takeSplashes as true, a water splash fleck will trigger projectile hits terrain/is uninterrupted (which takes precedence over <see cref="impactFleck"/>). (Water splashes are bugged out as of 1.6.4817, and have been since 1.4.)
/// </summary>
public bool triggerWaterSplashes = false;
/// <summary>
/// If set, the projectile will trigger this sound, if projectile hits terrain/is uninterrupted. The default vanilla (non-configurable) sound is "BulletImpact_Ground".
/// </summary>
public SoundDef impactSound = null;
public FloatRange impactFleckRotation = FloatRange.Zero;
public FloatRange impactFleckRotationRate = FloatRange.Zero;
public FloatRange impactFleckAngle = FloatRange.Zero;
public FloatRange impactFleckSpeed = FloatRange.Zero;
public bool impactFleckUsesProjectileAngle = false;

/// <summary>
/// A filth that will be spawned if the projectile hits the maximum distance without being interrupted/stopped
/// </summary>
public ThingDef filthOnUninterrupted = null;
/// <summary>
/// A chance that <see cref="filthOnUninterrupted"/> will be spawned.
/// </summary>
public float filthOnUninterruptedChance = 1f;
/// <summary>
/// The amount of <see cref="filthOnUninterrupted"/> to spawn.
/// </summary>
public IntRange filthOnUninterruptedCount;

/// <summary>
/// The projectile will always stop when hitting anything, as long as it matches <see cref="stopAtBuildingWithCover"/>.
/// </summary>
public bool stopWhenHit = true;
/// <summary>
/// If <see cref="stopWhenHit"/> is true, this determines the minimum fillPercent the building needs to have.
/// </summary>
public float stopAtBuildingWithCover = 1f;
/// <summary>
/// The projectile will always stop when hitting any natural rock, regardless of anything else. This includes rocks, smoothed rocks, as well as ores.
/// </summary>
public bool stopWhenNaturalRockHit = false;
/// <summary>
/// The projectile will always stop after hitting something when its damage is 0, regardless of anything else.
/// </summary>
public bool stopWhenZeroDamageAfterHit = false;
/// <summary>
/// The projectile will always stop when hitting anything whose defName is in this list, regardless of anything else.
/// </summary>
public List<string> stopWhenHitAt = new List<string>();

/// <summary>
/// Properties specifically used by the <see cref="GaussProjectile"/>.
/// </summary>
public GaussProperties gauss;
```

ExpandableGraphicData is a container class:

```c#
public Type graphicClass;
public ShaderTypeDef shaderType;
public List<ShaderParameter> shaderParameters;
public Color color = Color.white;
public Color colorTwo = Color.white;
public bool drawRotated = true;
public bool allowFlip = true;
public float flipExtraRotation;
public ShadowData shadowData;
public string texPath;
public string texPathFadeOut;
```

# How do I use this code?

The basic XML example is:
```xml
	<VEF.Weapons.ExpandableProjectileDef ParentName="BaseBullet">
		<defName>Flamethrower</defName>
		<label>flamethrower</label>
		<thingClass>VEF.Weapons.FlamethrowProjectile</thingClass> <!-- this class inherited from the ExpandableProjectile class, it inherits the DoDamage method, which is responsible for the appearance of fire and damaging all things under the projectile -->
		<graphicData>
			<texPath>Flamer</texPath> <!-- main texture series, it's just a folder with textures. it sorts them alphabetically, there is no need to fill in A-Z at the end and you are also not limited to all letters of the alphabet, 01, 02 will do -->
			<texPathFadeOut>FlamerFadeOut</texPathFadeOut> <!-- optional, if set, fading out textures will be used in final projectile moments -->
			<shaderType>MoteGlow</shaderType> <!-- optional, if not set, it will use defaul shader>
			<color></color> <!--optional, you can set the opacity via alpha channel -->
		</graphicData>
		<projectile> <!-- vanilla projectile field -->
			<damageDef>Flame</damageDef>
			<speed>25</speed>
			<damageAmountBase>1</damageAmountBase>
			<explosionRadius>0.1</explosionRadius >
			<ai_IsIncendiary>true</ai_IsIncendiary>
		</projectile>
		<drawOffscreen>true</drawOffscreen> <!-- needed to draw them properly -->
		<lifeTimeDuration>70</lifeTimeDuration> <!-- total life time duration, the counter counts every tickFrameRate property -->
		<widthScaleFactor>0.75</widthScaleFactor> <!-- optional, will scale the width of the projectile textures -->
		<heightScaleFactor>1</heightScaleFactor> <!-- optional, will scale the heigth of the projectile textures -->
		<startingPositionOffset>(0, 0, -1)</startingPositionOffset> <!-- if you need to position starting projectile position (for big dragons and flamethrowers etc -->
		<totalSizeScale>1.15</totalSizeScale> <!-- optional, will scale the size of projectile textures. was needed in order to scale Oskars textures properly to fit them after the shooter -->
		<tickFrameRate>3</tickFrameRate> <!-- speed of changing textures per ticks -->
		<finalTickFrameRate>9</finalTickFrameRate> <!-- speed of changing fade out textures per ticks -->
		<tickDamageRate>1</tickDamageRate> <!-- determines through which each tick the damage is done by the custom class (fire class for example) -->
		<minDistanceToAffect>2</minDistanceToAffect> <!-- can be set to ignore the affected cells nearby (useful if you do not need to burn sandbags or other buildings)
	</VEF.Weapons.ExpandableProjectileDef>
```

thingClass can be ExpandableProjectile, ExpandableBullet, FlamethrowProjectile or GaussProjectile