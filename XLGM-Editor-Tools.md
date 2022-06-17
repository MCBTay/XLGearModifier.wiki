Various editor tools have been written over the last few months that we found helpful/useful and wanted to include them as a part of the mod.

## Menu Tools
If you've properly installed the XLGearModifier SDK and your Unity project is buildable, then you should see a new XLGM entry in your menu bar.  Here are some brief descriptions of each of them.

### Reserialize All Prefabs
Searches for all of the prefabs in your project and attempts to save them.  This will force all of your serialized data (the data contained in your `.prefab` file) to get updated.

### Ensure Prefab Meshes Have Material Controllers
Searches for all of the prefabs in your project with an XLGMClothingGearMetadata script attached to them.  For each one it finds, it will find all Skinned Mesh Renderers.  For every Skinned Mesh Renderer found, a MaterialController component will get created if it does not already exist.  Lastly, `FindTargets()` is called on the MaterialController.

### Ensure Prefab Meshes Have Gear Prefab Controllers
Searches for all of the prefabs in your project with an XLGMClothingGearMetadata script attached to them.  For each one it finds, it will find all Skinned Mesh Renderers.  For every Skinned Mesh Renderer found, a GearPrefabController component will get created if it does not already exist.  Lastly, `PreparePrefab()` is called on the GearPrefabController.

### Find Missing or Invalid Material Controllers
Searches for all of the prefabs in your project with an XLGMClothingGearMetadata script attached to them.  For each one it finds, it will find all Skinned Mesh Renderers.  For every Skinned Mesh Renderer found, it will check if a MaterialController exists.  If a MaterialController does not exist, a warning will be logged to the Unity Editor console.  If a MaterialController does exist, it will check if it has targets.  If it does not have targets, a warning will be logged to the Unity Editor console.

### Find Missing or Invalid Gear Prefab Controllers
Searches for all of the prefabs in your project with an XLGMClothingGearMetadata script attached to them.  For each one it finds, it will find all Skinned Mesh Renderers.  For every Skinned Mesh Renderer found, it will check if a GearPrefabController exists.  If a GearPrefabController does not exist, a warning will be logged to the Unity Editor console.  If a GearPrefabController does exist, it will check if it has bones and a root bone name.  If it does not have bones or a root bone name, a warning will be logged to the Unity Editor console.

### About
Displays a small dialog showing the version of the XLGearModifier SDK that's being used as well as the version of SkaterXL that SDK is intended for.

### Upgrade From 1.5
#### Upgrade Prefabs
This is intended to be run as a part of upgrade an existing XLGearModifier 1.5 project to this new version.  It tries to identify any prefabs with missing MonoBehaviours.  This should be all of your XLGM prefabs -- if you followed directions and deleted your XLGearModifier.Unity.dll file prior to installing the XLGearModifier SDK, every reference to XLGMClothingGearMetadata will be broken.  For each prefab with missing scripts it finds, it attempts to manually update those MonoBehaviour references and restore as much of the serialized data as we can.  It then saves the prefab, which will also cause it to be reimported.

#### Upgrade From 1.5/Clear Progress Bar
There are cases where running the Upgrade Prefabs script above will "freeze" or get hung on particular assets.  When that happens, the progress bar will stay open, and because it's a dialog, you can't interact with other parts of the editor.  Use this script to clear the progress bar.

## Inspector Tools
Several custom inspectors have been written in order to make things a little easier to manage or deal with.  These were very much inspired by some of the things we saw in SkaterXL's own SDK.  In fact, some of them are clones due to the fact it seems Easy Day has no real intention of releasing the SDK to the masses.

### Gear Prefab Controller
A button is added, `Prepare Prefab` that calls the `PreparePrefab()` method, which is SkaterXL code.  This method ensures that the root bone name and bones collection are set appropriately based on the Skinned Mesh Renderer.

### Material Controller
A button is added, `Find Targets` that calls the `FindTargets()` method, which is SkaterXL code.  This method ensures that the targets collection is set appropriately based on the configured Renderers.

### XLGM Clothing Gear Metadata
A button is added, `Prepare XLGM Clothing` that loops through all of the Skinned Mesh Renderers that are a part of the prefab and ensures they have MaterialControllers and GearPrefabControllers.

### CharacterGearTemplate
Because the CharacterGearTemplate is now a part of XLGM Clothing Gear Metadata, a custom property drawer was written to only show what is applicable to the creator and to ensure the labels and tooltips make sense.

### XLGM Skater Metadata
A button is added, `Prepare XLGM Skater` that loops through all of the Skinned Mesh Renderers that are a part of the prefab and ensures they have MaterialControllers and GearPrefabControllers.

### CharacterBodyTemplate
Because the CharacterBodyTemplate is now a part of XLGM Skater Metadata, a custom property drawer was written to only show what is applicable to the creator and to ensure the labels and tooltips make sense.