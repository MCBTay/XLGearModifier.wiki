Archival of XLGM v1.5 Documentation
## 1. Prerequisites
You'll need the following tools/software in order to create assets to be used in XLGearModifier:
* **Blender** - https://www.blender.org/
* **Unity** - SkaterXL runs on `2019.3.15`, but we've used `2019.4.8` with no issues (https://unity3d.com/unity/whats-new/2019.4.8).  You **cannot** use 2020 as the asset bundles generated will not be able to be read by the mod.
* **Asset Bundle Browser** - This is a package in Unity.  Instructions to install it can be found [here](https://github.com/redgouf/XLGM/wiki/Installing-Asset-Bundle-Browser).
* **XLGearModifier.Unity.dll** - This DLL contains the scripts you'll need to use in your Unity project in order for your assets to get recognized by the mod.  More details about this DLL and the scripts contained within can be found [here](https://github.com/redgouf/XLGM/wiki/XLGearModifier.Unity.dll).

### Installing Asset Bundle Browser
1. Copy the link to the latest version of "Asset Bundles Browser" - this is how we will make our mesh packages work with Skater XL. <br>
> https://github.com/Unity-Technologies/AssetBundles-Browser/archive/1.7.0.zip <br><br>
1. In Unity, click "`Window > Package Manager`"

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801962728281473034/Screenshot_31.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801962728281473034/Screenshot_31.png" width=300></a>

3. Click the "+" icon and select "`Add package from GIT url...`"
1. Paste the direct download link to the .zip of the Asset Bundle Browser.

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801962732353749012/Screenshot_33.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801962732353749012/Screenshot_33.png" width=300></a>

5. Look through the list, find, and click on "`Asset Bundle Browser`" and Click "`Install`".
1. Click "`Window > AssetBundle Browser`". A new pop-up window will appear.

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801962736707436575/Screenshot_34.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801962736707436575/Screenshot_34.png" width=300></a>

7. Drag and Drop the new window tab to the right of your "`Inspector`" tab.

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801962743544020992/Screenshot_35.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801962743544020992/Screenshot_35.png" width=300></a>

### XLGearModifier.Unity.dll
`XLGearModifier.Unity.dll` is an assembly that contains scripts for asset creators to get the most out of creating assets for `XL Gear Modifier`.  These script names are all prefixed with `XLGM` such that they're easier to find in the Unity Editor.  This assembly is loaded by `XL Gear Modifier` at runtime, so no need to worry about delivering this script with your assets. 

**NOTE:** Use of at least one of these scripts is **required** to put your assets into `XL Gear Modifier`.

#### XLGM Clothing Gear Metadata
* **Display Name** - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* **Prefix** - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.
* **Sprite** - This is the sprite/icon that will be used in the menu.
  * `Headwear`, `Top`, `Shoes`, `Bottom`, `Socks`, `Wildcard`, `FacialHair`, `Hair`
* **Category** - This is the category of the gear and will dictate which category folder the mesh shows up in.
  * `Hair`, `Headwear`, `Top`, `Bottom`, `Shoes`
* **Is Layerable** - This checkbox allows a mesh to be 'layerable' over it's own gear slot.  For example, you could apply two separate shirt meshes at the same time if they're both layerable.
* **Texturing**
  * **Base On Default Gear** - Use this for a mesh that has a close UV to one of the original meshes.  Allows you to re-use the existing textures/prefixes associated with the base mesh.
    * **Base Hair Style** - This is the list of base hair styles in the game.
      * `MHairAfroShort`, `MHairAfroLong`, `MHairCounterpart`, `MHairCurlyLong`, `MHairCurlyShort`, `MHairDreads`, `MHairPompadour`, `MHairSidepart`, `MHairSpikt`, `MHairWavy`, `FHairBraidedPonyTail`, `FHairShortPonytail`, `FHairStraightBun`
    * **Base Headwear Type** - This is the list of base headwear styles in the game.
      * `MHat5Panel`, `MHatBeanieCuffed`, `MHatDad`, `MHatSnapback`, `FHatDad`, `TABonnet`
    * **Base Shoe Type** - This is the list of base shoes in the game.
      * `MShoes`, `MShoesDCHyde`, `MShoesDCHyde2`, `MShoesDCKalisVulc`, `MShoesEmericaLacedRomero`, `MShoesEmericaSpankyG6`, `MShoesEmericaWinoG6`, `MShoesESAccelSlim`, `MShoesESAccelSlimPlus`, `MShoesESSilo`, `MShoesEtniesCallicut`, `MShoesEtniesFader`, `MShoesEtniesMarana`, `MShoesLakaiCambridge`, `MShoesLakaiNewport`, `MShoesLakaSheffield`, `MShoesNewBalance255`, `MShoesNewBalance288S`, `MShoesNewBalance913`, `MShoesNewBalanceFoy306`, `MShoesVansKyleWalker2`, `FShoes`, `FShoesDCHyde`, `FShoesDCKalisVulc`, `FShoesEmericaLacedRomero`, `FShoesEmericaWinoG6`, `FShoesESAccelSlim`, `FShoesESAccelSlimPlus`, `FShoesEtniesCallicut`, `FShoesEtniesMarana`, `FShoesLakaiNewport`, `FShoesLakaiSheffield`, `FShoesNewBalance306`, `FShoesNewBalance913`, `FShoesVansKyleWalker2`, `ESShoes`, `TAShoes`, `BWShoes`, `TLShoes`
    * **Base Top Type** - This is the list of base top styles in the game.
      * `MHoodie`, `MShirt`, `MShirtLong`, `MShirtButtonLong`, `MSweater`, `FShirt`, `ESShirt`, `TAShirt`, `BWHoodie`, `TLSweater`
    * **Base Bottom Type** - This is the list of base bottom styles in the game.
      * `MPants`, `MPantsDenim`, `MPantsSweat`, `MShortsDenim`,	`MShortsKhaki`,	`FPantsDenim`, `ESPants`, `TAPants`, `BWPants`, `TLPants`
* **Texture Set** - Defines a default texture set for a mesh that is not based on default gear.  Includes color/albedo, normal map, and mask map.  It's one of our custom `ScriptableObjects`, called `XLGM Texture Set`.
* **Alpha Mask Thresholds** - Set the threshold(s) for various alpha masks when this mesh is applied.  It will add it to the gear template if it is not already defined, or override it if it is.  Typically used for masking various areas of the body.
* **Material Alpha Masks** - Set the alpha masks on this mesh's material.  The one that makes the most sense here is a location of `PantsWaist` as the other types are meant to apply to the body.

#### XLGM Board Gear Metadata (not currently being worked on, YMMV)
* **Display Name** - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* **Prefix** - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.
* **Category** - This is the category of the gear and will dictate which category folder the mesh shows up in.
  * `Deck`, `Griptape`, `Trucks`, `Wheels`
* **Texturing**
  * `Base On Default Gear` - Use this for a mesh that has a close UV to one of the original meshes.  Allows you to re-use the existing textures/prefixes associated with the base mesh.
    * **Base Truck Style** - This is the list of base truck styles in the game.
      * `Trucks`, `TrucksIndependent`, `TrucksThunder`, `TrucksVenture`
    * **NOTE:** There are no drop downs for `Deck`, `Griptape`, or `Wheels`.
#### `XLGM Skater Metadata`
* **Display Name** - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* **Prefix** - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.
* **BasedOn** - Determines which skater's gear you'd like to use.
  * `Male`, `Female`
* **Texture Sets** - This is a list of `XLGM Texture Set`s that will be mapped over to the new meshes materials.

***
These are the `ScriptableObject`s that are used by `XL Gear Modifier`.  You can create any of these by right clicking and hovering `Create`.  You should find these three objects at the top of the list.  

#### XLGM Alpha Mask Texture Info
* This was a class that was taken directly from `SkaterXL` but will hopefully be extracted soon into a DLL that we can use directly in our projects.  Use this to set alpha mask textures on the material of a particular mesh.
* **Type** - This is the location to which the `Threshold` will be applied. 
  * `Arms`, `Chest`, `Legs`, `Feet`, `PantsWaist` 
* **Texture** - The texture to be used.

#### XLGM Gear Alpha Mask Config
* This was a class that was taken directly from `SkaterXL` but will hopefully be extracted soon into a DLL that we can use directly in our projects.  Use this in order to control the alpha masking done on a particular mesh. 
* **Mask Location** - This is the location to which the `Threshold` will be applied. 
  * `Arms`, `Chest`, `Legs`, `Feet`, `PantsWaist`
* **Threshold** - The threshold to be evaluated.

#### XLGM Texture Set
* Used to provide a default set of textures for a mesh.  Generally will be sued when the mesh is **not** based on default gear.  If you leave any of the three fields blank, there are default "empty" textures that the mod will fall back on.
* **Texture Color** - This is the default texture the shader will use unless the user supplies an override in the Gear folder.  If left blank, an empty albedo will be used.
* **Texture Normal Map** - This is the default normal map the shader will use unless the user supplies an override in the Gear folder.  If left blank, an empty normal map will be used.
* **Texture Mask PBR** - This is the default mask map the shader will use unless the user supplies an override in the Gear folder.  If left blank, an empty mask map will be used.


## 3. GUIDE - Making Basic Assets for XLGM
Here's the walkthrough guide on getting assets from Blender > Unity > Skater XL.

1. <a href="#blender">Blender Steps</a>
2. <a href="#xl-gear-modifier-script-preparation">XL Gear Modifier script preparation Steps</a>
3. <a href="#unity">Unity Steps</a>
4. <a href="#ready-for-skater-xl"> Ready for Skater XL Steps</a>


### **Blender**
1. Open the "`Skater Rigged for XLGM.blend`" project in Blender
1. At this point, you'll see a few things:
- Collection > Male Assets > `Hats, Hair, Tops, Bottoms, Feet, Misc, Game Body`
- Collection > Female Assets > `F Hats, F Hair, F Tops, F Bottoms, F Feet, F Misc, F Game Body`
- Skeleton - `Armature1`

Inside each collection, you will find a selection of 'demo' assets to study and reference when making your own!

"`Armature1`" is the skeleton. This skeleton is used for both the male and female.

<a href="https://media.discordapp.net/attachments/801933735309606953/801933845234581524/Screenshot_4.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933845234581524/Screenshot_4.png" width=300></a>


3. Turn "hide item" on/off with the 'eyeball' icon, to see or hide these demo items.
1. Turn on the "`Male Assets > Game Body > Body`" mesh, if you want to make clothing for the male.
1. Turn on the "`Female Assets > F Game Body > FemaleGeneric`" mesh, if you want to make clothing for the female.

** **NOTE: in this guide, we will make an item for the male skater** **

6. Modify, scale, and position your new clothing item.

<a href="https://media.discordapp.net/attachments/801933735309606953/801943233566474240/Screenshot_22.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801943233566474240/Screenshot_22.png" width=300></a>

7. Assign your clothing item to have the "`Armature1`" to be a Parent of the mesh.

<a href="https://media.discordapp.net/attachments/801933735309606953/801944762591477760/Screenshot_24.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801944762591477760/Screenshot_24.png" width=300></a>

8. Assign an "Armature" modifier and assign the "`Armature1`" skeleton to the mesh.

<a href="https://media.discordapp.net/attachments/801933735309606953/801944767779962940/Screenshot_25.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801944767779962940/Screenshot_25.png" width=300></a>
<br>
<a href="https://media.discordapp.net/attachments/801933735309606953/801945206945480754/Screenshot_26.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801945206945480754/Screenshot_26.png" width=300></a>

9. Select your mesh and add the proper "Vertex Groups", based on what part of the skeleton should move your clothing (the head, the chest, the arm, the leg, etc...)
1. _NOTE: Make sure the vertex groups have the exact same spelling/capitalization as the skeleton bones you are using._
1. Select your mesh and click "`Mode > Weight Painting`" in the top left corner
1. Select the Vertex Group from the list and assign weights.

Blue = 0% weighting <br>
red = 100% weighting <br>
Gradient color in-between will move the mesh slightly <br>
(**TIP: Study the weights and vertex groups from the demo assets included in the project!**).

<a href="https://media.discordapp.net/attachments/801933735309606953/801933854809260032/Screenshot_10.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933854809260032/Screenshot_10.png" width=300></a>

13. Click your mesh and `Shift + Click` the skeleton.

<a href="https://media.discordapp.net/attachments/801933735309606953/801948945520656404/Screenshot_27.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801948945520656404/Screenshot_27.png" width=300></a>

14. Click `File > Export > FBX`

<a href="https://media.discordapp.net/attachments/801933735309606953/801933848622530570/Screenshot_6.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933848622530570/Screenshot_6.png" width=300></a>

15. Set your export settings to what you see in this image:

<a href="https://media.discordapp.net/attachments/801933735309606953/801948948473708564/Screenshot_28.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801948948473708564/Screenshot_28.png" width=300></a>

16. You are done with Blender!

***

### **XL Gear Modifier script preparation**

1.  Find and Open the zip of the `XL Gear Modifier` mod
1. Select the "`XLGearModifier.Unity.dll`" file and extract it to a location you can remember

<a href="https://media.discordapp.net/attachments/801933735309606953/801951084859752458/Screenshot_18.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801951084859752458/Screenshot_18.png" width=300></a>

***

### **Unity**

**Project Setup**

1. Open Unity Hub and create a new "`HDRP Project`" - It is recommended you use `Unity Version 201934.8f1`
1. Name your project and select a location you'll remember

<a href="https://media.discordapp.net/attachments/801933735309606953/801933850891649034/Screenshot_8.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933850891649034/Screenshot_8.png" width=300></a>

3. On the HDRP Pop-Up message, click "Install Configuration Editable Package" (_Note: You should only have to do this one time ever_)
1. Click "`File > New Scene`" and Create a new Scene and name it something.
1. In the `Project files browser` on the bottom left, Right click "Assets" folder and click "`Create > Folder`" and name it "XLGM Gear" or anything you'd like, for organizational purposes.
1. Open your new folder and add a 2nd and 3rd folder named "`Meshes`" and "`Prefabs`". This will also help you stay organized.
1. Open the "`Scripts`" folder.
1. `Right click > "Import New Asset"` and select the latest "`XLGearModifier.Unity.dll`" file, from which we extracted in the previous section.

<br><br>
**Installing AssetBundle Browser**
<br><br>

1. Copy the link to the latest version of "Asset Bundles Browser" - this is how we will make our mesh packages work with Skater XL. <br>
> https://github.com/Unity-Technologies/AssetBundles-Browser/archive/1.7.0.zip <br><br>
1. In Unity, click "`Window > Package Manager`"

<a href="https://media.discordapp.net/attachments/801933735309606953/801962728281473034/Screenshot_31.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801962728281473034/Screenshot_31.png" width=300></a>

3. Click the "+" icon and select "`Add package from GIT url...`"
1. Paste the direct download link to the .zip of the Asset Bundle Browser.

<a href="https://media.discordapp.net/attachments/801933735309606953/801962732353749012/Screenshot_33.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801962732353749012/Screenshot_33.png" width=300></a>

5. Look through the list, find, and click on "`Asset Bundle Browser`" and Click "`Install`".
1. Click "`Window > AssetBundle Browser`". A new pop-up window will appear.

<a href="https://media.discordapp.net/attachments/801933735309606953/801962736707436575/Screenshot_34.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801962736707436575/Screenshot_34.png" width=300></a>

7. Drag and Drop the new window tab to the right of your "`Inspector`" tab.

<a href="https://media.discordapp.net/attachments/801933735309606953/801962743544020992/Screenshot_35.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801962743544020992/Screenshot_35.png" width=300></a>

<br><br>
**Importing Your Asset**
<br><br>

1. Open the "`XLGM Gear > Meshes`" folder.
1. `Right click > "Import New Asset"` and select your exported FBX asset from Blender.

<a href="https://media.discordapp.net/attachments/801933735309606953/801933857364115466/Screenshot_12.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933857364115466/Screenshot_12.png" width=300></a>

3. Drag and drop the mesh object into `Hierarchy list` on the top left. This will add the mesh to the scene.

<a href="https://media.discordapp.net/attachments/801933735309606953/801933858396045352/Screenshot_13.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933858396045352/Screenshot_13.png" width=300></a>

4. Drag and drop the mesh object from the `Hierarchy list` to your "`Prefabs`" folder.
1. Click "Original Prefab" in the pop-up message

<a href="https://media.discordapp.net/attachments/801933735309606953/801933891320545290/Screenshot_15.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933891320545290/Screenshot_15.png" width=300></a>
<br>
<a href="https://media.discordapp.net/attachments/801933735309606953/801933897410805789/Screenshot_14.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933897410805789/Screenshot_14.png" width=300></a>

6. Double Click the prefab to open the item. You should see the Prefab, the skeleton, and the mesh all together. You can collapse the skeleton tree to see easier. We don't need to do anything with these bones.

<a href="https://media.discordapp.net/attachments/801933735309606953/801957874456723466/Screenshot_16.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801957874456723466/Screenshot_16.png" width=300></a>

7. On the mesh, turn on the "Update When Offscreen" checkbox. (Note: when this is off, at certain angles in-game, the mesh will disappear!)

<a href="https://media.discordapp.net/attachments/801933735309606953/801957878537125938/Screenshot_17.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801957878537125938/Screenshot_17.png" width=300></a>

8. On the Prefab, click "Add Component" and search "XL". You should see a collection of scripts from the "XLGM" dll file we imported earlier.
1. Select "XLGM Clothing Gear Metadata"
1. Give your mesh a name (you will see this name in the in-game menu)
1. Give your mesh a prefix (this is how the game knows which mesh to equip in-game.<br>
**In-game examples**: "`MPants`" or "`MHoodie`" <br>
**Custom examples:** "`MPantsFixedWaist`" or "`MHoodieHoodUp`")

12. Select the Category the item should be in.
1. Select the Sprite to be used in the gear menu.
1. Click "Based on default gear" if your item should use the in-game textures or custom textures for already existing game items.<br>
**Example:** In this guide, we turned the snapback backwards, but it should still use the same game textures/custom user textures.
1. Set the "Based On" gear - for our guide, we will pick "M Hat Snapback".

<a href="https://media.discordapp.net/attachments/801933735309606953/801959676119744532/Screenshot_30.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801959676119744532/Screenshot_30.png" width=300></a>

16. Drag and Drop your new Asset from the "`Project Files browser`" into your "`AssetBundles > Configure`" tab
1. You should see your Mesh + Prefab in your list as part of a single AssetBundle!
1. Click "`Build`" tab.
1. Change the output path to a location you can find.
1. Click "`Advanced`" and change "`Compression`" to be "`Chunk Based Compression (LZ4)`".
1. Click "`Build`" !!!!!!!

***

### **Ready for Skater XL**

1. Find the location of the AssetBundle that was built.
1. Copy the file and Paste it into your "`C:\Users\<name>\Documents\SkaterXL\XLGearModifier\Asset Packs`" directory
1. **Launch your game**
1. Open "`Character`" gear menu
1. Scroll until you see the "`Custom Meshes`" tab
1. Equip your new mesh and enjoy!

<a href="https://media.discordapp.net/attachments/801933735309606953/801968005919408149/Screenshot_1.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801968005919408149/Screenshot_1.png" width=300></a>

## 4. Skeletal Meshes, Export Settings
1. Make sure your mesh is rigged and matched to an armature that starts with the first bone as `Skater_Root`
2. Make sure the item is weighted. Otherwise, the item will float away.
3. Click the Mesh and `Ctrl + Click` the main armature from the list
4. Click File > Export > FBX and set your preferences. Save the preferences so you can easily swap to that loadout when exporting.
5. Import FBX to Unity!


![](https://i.imgur.com/V8LRRvi.png)

## 5. Tinting Hair and Facial Hair

[![](https://media.discordapp.net/attachments/852588650994073625/852589155648274432/Screenshot_3.png)](https://youtu.be/V5k8Bxq7gEE)

https://youtu.be/V5k8Bxq7gEE

1. Add your texture image to photoshop
1. Add a Saturation/Hue Layer
   1. Enable "Colorize" checkbox
   1. Set Saturation to white
   1. Adjust Lightness to make the hair closest to light grey, without losing hair strand details (NEVER MAKE IT SOLID WHITE)
1. Add a Levels layer (if needed)
   1. Adjust the darks/lights so you can get the hair as close to a light grey as you can, but still maintain the dark spots and highlights that the texture has.
1. Add solid color layer
   1. Change layer blend mode to "Multiply"
1. ALT+Click between color layer and hair texture
1. Change hair color with the Solid Color layer
1. Export as PNG
1. Enjoy.

## 6. Workflows
Category, Default Gear

This gear workflow is intended to be used for meshes that use the same UV Map as one that already exists in the game. The mesh should pull all default and custom textures that fit that meshes prefix.

Example; MHatSnapback - turning the snap back hat mesh backwards. Same UV, therefore it should display all1 existing snap back textures when selected.


Category, "Wildcard" Gear
TBD


## 7. Beta Creator Testing
### Assets to include with beta release

Hats:
- [x] Backwards Dad Hat
- [x] Backwards Dad Hat (For Zach Hair)
- [x] Backwards Dad Hat (For Hair)
- [x] Backwards Snapback
- [x] Backwards Snapback 2
- [x] JBoogie Nike SB Snapback
- [x] JBoogie Vans Ropehat
- [x] Skimask 1
- [x] Skimask 2

Hair:
- [x] Zach Hair (For Backwards Dad Hat)
- [x] Counterpart Hair (For Forwards Hats)
- [x] Any (or all) Dawg Hairs

Tops:
- [x] Button Up (Open Top Button)
- [x] Button Up (Open Full)
- [x] Shirt (for Button Up [Open Full])
- [x] Shirt Longer Sleeves
- [x] Longsleeve Undershirt
- [x] Tank Top
- [x] Hoodie (Hood Up)
- [x] Hoodie (Hood Down)
- [x] Hoodie Unzipped (Jacket)
- [x] Hoodie Unzipped Hood Up (Jacket)
- [x] Hoodie Unzipped (Shirt)

Bottoms:
- [x] Cargo Shorts
- [x] Pants Fixed Waist 2
- [x] Pants Cropped
- [x] Pants Cropped Cuffed
- [x] Straight Leg Cuffed
- [x] Male Skinny Jeans
- [x] Evan Smith Pants Fixed
- [x] Tom Asta Pants Fix
- [x] Tiago Pants Fix

Feet:
- [x] Mid Socks
- [x] Nike - Air Jordan Dunk Retro
- [x] Nike - Blazer Mids
- [x] Adidas - Busenitz
- [x] Adidas - Superstar
- [x] Adidas - Tyshawn
- [x] Converse All-Star Low 2
- [x] SXL Alpha Shoes
- [x] Vans - Authentics

Misc:
- [x] All Misc

Facial Hair:
- [x] All Facial Hair

## 8. Custom Textures for Pro Gear
Custom texturing pro gear is available through the gear menu, much like custom texturing the standard meshes.

Here's a list of file prefixes that can be used to apply textures to pro gear:

| Evan Smith | Tom Asta    | Brandon Westgate | Tiago Lemos  |
| ---------- | ----------- | ---------------- | -----------  |
| `ESShirt_` | `TABonnet_` | `BWHoodie_`      | `TLSweater_` |
| `ESPants_` | `TAShirt_`  | `BWPants_`       | `TLPants_`   |
| `ESShoes_` | `TAPants_`  | `BWShoes_`       | `TLShoes_`   |
|            | `TAShoes_`  |                  |              |