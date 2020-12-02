`XLGearModifier.Unity.dll` is an assembly that contains a scripts for asset creators to get the most out of creating assets for `XL Gear Modifier`.  These script names are all prefixed with `XL` such that they're easier to find in the Unity Editor.  This assembly is loaded by `XL Gear Modifier` at runtime, so no need to worry about delivering this script with your assets. 

**NOTE:** Use of `XLGearModifierMetadata` is **required** to put your assets into `XL Gear Modifier`.

#### `XLGearModifierMetadata.cs`
* `Display Name` - If defined, this is the name the mod will use to display the mesh in the menus.  Else it will use the name off of the prefab.
* `Sprite` - A dropdown to select which sprite you'd like to use next to this mesh in the menu.
* `Category` - A dropdown to select which category you'd like your mesh to appear in.
* `BaseOnDefaultGear` - A checkbox that allows you to leverage existing official/custom textures for base meshes.  (Backwards hat, non-clipping Tiago Pants, etc).
* `IsLayerable` - NOT YET IMPLEMENTED
* `BodyAlphaMask` - NOT YET IMPLEMENTED