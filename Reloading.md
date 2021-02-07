The Reloading framework lets you make weapons that need to be reloaded, much like the vanilla smokepop pack and jump pack.

# Getting Started
Copy `Assemblies/Reloading.dll` into your mods assembly folder, `Defs/Reloading.xml` into your mods def folder, and `Patches/Reloading.xml` into your mods patches folder.

# How to use
First, change the verbClass of whatever verb you want to need to be reloaded to `Reloading.Verb_ShootReloadable`. Next, add `Reloading.CompProperties_Reloadable` to your item (or `Reloading.HediffCompProperties_Reloadable` to your hediff (the properties are the same)). This has the following properties:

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
