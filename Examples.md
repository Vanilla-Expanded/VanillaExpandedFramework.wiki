# Race Verb
Here is an example patch operation that adds two verbs to every animal:
```xml
<Operation Class="PatchOperationAdd">
	<xpath>/Defs/ThingDef[@Name = "AnimalThingBase"]</xpath>
	<value>
		<verbs>
			<li>
				<verbClass>Verb_Shoot</verbClass>
				<accuracyTouch>1</accuracyTouch>
				<accuracyShort>1</accuracyShort>
				<accuracyMedium>0</accuracyMedium>
				<accuracyLong>0</accuracyLong>
				<hasStandardCommand>true</hasStandardCommand>
				<defaultProjectile>Bullet_PurgeRifle</defaultProjectile>
				<warmupTime>1</warmupTime>
				<burstShotCount>1</burstShotCount>
				<minRange>1</minRange>
				<range>20</range>
				<label>short range</label>
				<muzzleFlashScale>0</muzzleFlashScale>
			</li>
			<li>
				<verbClass>Verb_Shoot</verbClass>
				<accuracyTouch>0</accuracyTouch>
				<accuracyShort>0</accuracyShort>
				<accuracyMedium>1</accuracyMedium>
				<accuracyLong>1</accuracyLong>
				<hasStandardCommand>true</hasStandardCommand>
				<defaultProjectile>Bullet_PurgeRailgun</defaultProjectile>
				<warmupTime>1</warmupTime>
				<burstShotCount>1</burstShotCount>
				<minRange>20</minRange>
				<range>30</range>
				<label>long range</label>
				<muzzleFlashScale>0</muzzleFlashScale>
			</li>
		</verbs>
	</value>
</Operation>
```

# Hediff Verb and Drawing and Independent Fire
Here is an example of a hediff that adds an independently firing and rendered minigun to the pawn.
```xml
<HediffDef ParentName="ImplantHediffBase">
  <defName>TorsoMinigun</defName>
  <label>mounted minigun</label>
  <labelNoun>a mounted minigun</labelNoun>
  <description>A minigun mounted to the torso.</description>
  <comps>
    <li Class="MVCF.Comps.HediffCompProperties_ExtendedVerbGiver">
      <verbs>
        <li>
          <verbClass>Verb_Shoot</verbClass>
          <label>minigun</label>
          <hasStandardCommand>true</hasStandardCommand>
          <defaultProjectile>Bullet_Minigun</defaultProjectile>
          <warmupTime>2.5</warmupTime>
          <range>30.9</range>
          <burstShotCount>25</burstShotCount>
          <ticksBetweenBurstShots>5</ticksBetweenBurstShots>
          <soundCast>Shot_Minigun</soundCast>
          <soundCastTail>GunTail_Medium</soundCastTail>
          <muzzleFlashScale>9</muzzleFlashScale>
          <commandIcon>Things/Item/Equipment/WeaponRanged/Minigun</commandIcon>
        </li>
      </verbs>
      <verbProps>
        <li>
          <label>minigun</label>
          <draw>true</draw>
          <canBeToggled>true</canBeToggled>
          <graphic>
            <texPath>Things/Item/Equipment/WeaponRanged/Minigun</texPath>
            <graphicClass>Graphic_Single</graphicClass>
          </graphic>
          <canFireIndependently>true</canFireIndependently>
        </li>
      </verbProps>
    </li>
  </comps>
</HediffDef>
```

# Equipment
Here is an example of a weapon with multiple verbs, where on has its own texture and fires independently:
```xml
TODO
```

# Apparel
Here is an example of a piece of armor that adds two different attacks:
```xml
TODO
```