## Custom Gear

## Adding Scripts to Unity
1. Open your (High Definition Resolution Pipeline) Unity project
1. Click `Assets -> Import Package -> Custom Package...`
1. Find the file downloaded called `XLGearModifier_SDK.2.0.0.unitypackage`
1. Click Import

### Blender

1. **Setup**
1. **Armature**
1. **Exports**

### Unity

1. **Import your Clothing Mesh**
1. **Extract the Material and Textures from the mesh to your Unity Editor**
   1. Open the Mesh Object and click `Extract Materials` and make a materials folder for your mesh (this helps for organization)
   1. Open the Mesh Object and click `Extract Textures`
      1. If this option is available, you will need to manually import your character textures for the materials to be assigned properly
1. **Create a Prefab of your mesh**
   1. Drag the Mesh from the Project to the Scene
   1. Drag the Mesh from the Scene back to your Project folder. This will create a Prefab
1. **Double Click your new Prefab to edit.**
1. **Click `Add Component` and search using the term `XLGM`**
   1. Add the `XLGM Clothing Gear` Script
1. **Update the Script**
   1. Display Name (used for the Menu)
   1. Creator Name (your name!)
   1. Skater (Male or Female)
   1. Sprite (What icon will show in the Gear Menu)
   1. Category (What group it will show inside in the Gear Menu)
   1. Template Prefix (used for Custom Gear Folder textures)
   1. Alpha Masks
      1. If using Alpha Masks, you can update the number to be 1 - any
      1. Select the Location from the dropdown
      1. Change the Threshold (between 1 - 250)
   1. Is Layerable (this will allow multiple items to be equipped at the same time from the same category)
   1. Based on Default (when ON, this will allow you to target the already in-game prefixes to pull textures from, such as `MPants` or `ESShirt` etc)
   1. Prefix Alias (this will allow your mesh to target a different set of textures, using the same prefix - such as pointing `Hoodie Hood Up` and `Hoodie Hood Down` to the same single texture set)
   1. Click `Prepare XLGM Clothing` button
      1. This will update the `Mesh` with the proper scripts in order to work
1. **Open the Mesh in the Prefab list**
   1. Checkbox ON `Update When Offscreen`. (Note: when this is off, at certain angles in-game, the mesh will disappear!)
   1. Update your Materials with the proper Texture and settings (such as Base Color texture, Normal texture, MaskPBR texture, smoothness value, alpha clip, double-sided, etc)
   1. Drag your Extracted Materials onto the proper slots of the Mesh, to ensure the mesh is using the Materials you have manually updated
   1. Manually review to make sure all of the materials and scripts are properly setup
      1. Review `Materials`
      1. Review `MaterialController` Scripts and make sure that MaterialIDs are present
      1. Review `PrefabController` Script
1. **Drag the Prefab into your AssetBundles list to create a new AssetBundle for this Gear.**
   1. You can alternatively drag the prefab into an existing AssetBundle in order to add multiple prefabs to a single bundle.

🚩**Notes**🚩
1. Make sure your Display name does not have any special characters ( such as `+ & ( ) - _` )
1. Make sure your prefix name does not have any special characters


***


## Custom Characters

### Blender

1. **Setup**
1. **Armature**
1. **Exports**

### Unity

1. **Import your Skater Mesh**
1. **Extract the Material and Textures from the mesh to your Unity Editor**
   1. Open the Mesh Object and click `Extract Materials` and make a materials folder for your mesh (this helps for organization)
   1. Open the Mesh Object and click `Extract Textures`
      1. If this option is available, you will need to manually import your character textures for the materials to be assigned properly
1. **Create a Prefab of your mesh**
   1. Drag the Mesh from the Project to the Scene
   1. Drag the Mesh from the Scene back to your Project folder. This will create a Prefab
1. **Double Click your new Prefab to edit.**
1. **Click `Add Component` and search using the term `XLGM`**
   1. Add the `XLGM Character` Script
1. **Update the Script**
   1. Give the Character a Display Name (used for the Menu)
   1. Give the Character a prefix
   1. Click `Prepare XLGM Skater` button
      1. This will update the `Mesh` with the proper scripts in order to work
1. **Open the Mesh in the Prefab list**
   1. Checkbox ON `Update When Offscreen`. (Note: when this is off, at certain angles in-game, the mesh will disappear!)
   1. Update your Materials with the proper Texture and settings (such as Base Color texture, Normal texture, MaskPBR texture, smoothness value, alpha clip, double-sided, etc)
   1. Drag your Extracted Materials onto the proper slots of the Mesh, to ensure the mesh is using the Materials you have manually updated
   1. Manually review to make sure all of the materials and scripts are properly setup
      1. Review `Materials`
      1. Review `MaterialController` Scripts and make sure that MaterialIDs are present
      1. Review `PrefabController` Script
1. **Drag the Prefab into your AssetBundles list to create a new AssetBundle for this Character.**
   1. You can alternatively drag the prefab into an existing AssetBundle in order to add multiple prefabs to a single bundle.


🚩**Notes**🚩
1. Make sure your Display name does not have any special characters ( such as `+ & ( ) - _` )
1. Make sure your prefix name does not have any special characters
1. Make sure your MaterialID's are set properly
   1. MaterialID's cannot have any spaces or special characters
