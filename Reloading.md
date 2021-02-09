The Reloading framework lets you make weapons that need to be reloaded, much like the vanilla smokepop pack and jump pack.

# Installing
Copy `Assemblies/Reloading.dll` into your mods assembly folder, `Defs/Reloading.xml` into your mods def folder, and `Patches/Reloading.xml` into your mods patches folder.

# How to use
First, change the `verbClass` of whatever verb you want to need to be reloaded to `Reloading.Verb_ShootReloadable`. Next, add `Reloading.CompProperties_Reloadable` to your item (or `Reloading.HediffCompProperties_Reloadable` to your hediff (the properties are the same)). Set the `compClass` to either `Reloading.CompReloadable` for normal use or `Reloading.CompChangeableAmmo` for firing projectiles based on ammo (like mortars) (Hediffs use `Reloading.HediffComp_Reloadable` or `Reloading.HediffComp_ChangeableAmmo`) This has the following properties:

#### `AmmoFilter` : `ThingFilter` (required)
Same as the `fuelFilter` in `CompRefuelable`, defines what items can be used to reload this.

#### `ItemsPerShot` : `int` (required)
How many items it takes to reload one shot.

#### `MaxShots` : `int` (required)
The maximum amount of shots that can be loaded.

#### `ReloadTimePerShot` : `float` (required)
How long (in seconds) it takes to reload one shot.

#### `ReloadSound` : `SoundDef` (optional)
Sound to be played 2 seconds before finishing reloading. This will eventually be more flexible.

# Examples

## Hediff
```xml
<HediffDef ParentName="ImplantHediffBase">
  <defName>RocketArm</defName>
  <label>rocket arm</label>
  <labelNoun>a rocket arm</labelNoun>
  <description>An installed rocket arm.</description>
  <comps>
    <li Class="Reloading.HediffCompProperties_Reloadable">
        <compClass>Reloading.HediffComp_Reloadable</compClass>
        <MaxShots>1</MaxShots>
        <AmmoFilter>
        <categories>
           <li>RocketAmmo</li>
        </categories>
        </AmmoFilter>
        <ItemsPerShot>1</ItemsPerShot>
        <ReloadTimePerShot>10</ReloadTimePerShot>
        <ReloadSound>ReloadRocket</ReloadSound>
    </li>
    <li Class="HediffCompProperties_VerbGiver">
      <verbs>
        <li>
          <verbClass>Reloading.Verb_ShootReloadable</verbClass>
          <hasStandardCommand>true</hasStandardCommand>
          <defaultProjectile>Bullet_Rocket</defaultProjectile>
          <forcedMissRadius>0.9</forcedMissRadius>
          <burstShotCount>1</burstShotCount>
          <warmupTime>4</warmupTime>
          <ai_AvoidFriendlyFireRadius>5</ai_AvoidFriendlyFireRadius>
          <range>35.9</range>
          <soundCast>InfernoCannon_Fire</soundCast>
          <soundCastTail>GunTail_Heavy</soundCastTail>
          <onlyManualCast>true</onlyManualCast>
          <targetParams>
            <canTargetLocations>true</canTargetLocations>
          </targetParams>
          <muzzleFlashScale>14</muzzleFlashScale>
        </li>
      </verbs>
    </li>
  </comps>
</HediffDef>
```
