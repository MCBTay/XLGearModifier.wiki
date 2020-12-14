`XLGearModifier.Unity.dll` is an assembly that contains scripts for asset creators to get the most out of creating assets for `XL Gear Modifier`.  These script names are all prefixed with `XLGM` such that they're easier to find in the Unity Editor.  This assembly is loaded by `XL Gear Modifier` at runtime, so no need to worry about delivering this script with your assets. 

**NOTE:** Use of at least one of these scripts is **required** to put your assets into `XL Gear Modifier`.

### `XLGM Clothing Gear Metadata`
* `Display Name` - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* `Prefix` - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.
* `Sprite` - This is the sprite/icon that will be used in the menu.
  * `Headwear`, `Top`, `Shoes`, `Bottom`, `Socks`, `Wildcard`, `FacialHair`, `Hair`
* `Category` - This is the category of the gear and will dictate which category folder the mesh shows up in.
  * `Hair`, `Headwear`, `Top`, `Bottom`, `Shoes`
* `Is Layerable` - This checkbox allows a mesh to be 'layerable' over it's own gear slot.  For example, you could apply two separate shirt meshes at the same time if they're both layerable.
* **Texturing**
  * `Base On Default Gear` - Use this for a mesh that has a close UV to one of the original meshes.  Allows you to re-use the existing textures/prefixes associated with the base mesh.
    * `Base Hair Style` - This is the list of base hair styles in the game.
      * `MHairAfroShort`, `MHairAfroLong`, `MHairCounterpart`, `MHairCurlyLong`, `MHairCurlyShort`, `MHairDreads`, `MHairPompadour`, `MHairSidepart`, `MHairSpikt`, `MHairWavy`, `FHairBraidedPonyTail`, `FHairShortPonytail`, `FHairStraightBun`
    * `Base Headwear Type` - This is the list of base headwear styles in the game.
      * `MHat5Panel`, `MHatBeanieCuffed`, `MHatDad`, `MHatSnapback`, `FHatDad`, `TABonnet`
    * `Base Shoe Type` - This is the list of base shoes in the game.
      * `MShoes`, `MShoesDCHyde`, `MShoesDCHyde2`, `MShoesDCKalisVulc`, `MShoesEmericaLacedRomero`, `MShoesEmericaSpankyG6`, `MShoesEmericaWinoG6`, `MShoesESAccelSlim`, `MShoesESAccelSlimPlus`, `MShoesESSilo`, `MShoesEtniesCallicut`, `MShoesEtniesFader`, `MShoesEtniesMarana`, `MShoesLakaiCambridge`, `MShoesLakaiNewport`, `MShoesLakaSheffield`, `MShoesNewBalance255`, `MShoesNewBalance288S`, `MShoesNewBalance913`, `MShoesNewBalanceFoy306`, `MShoesVansKyleWalker2`, `FShoes`, `FShoesDCHyde`, `FShoesDCKalisVulc`, `FShoesEmericaLacedRomero`, `FShoesEmericaWinoG6`, `FShoesESAccelSlim`, `FShoesESAccelSlimPlus`, `FShoesEtniesCallicut`, `FShoesEtniesMarana`, `FShoesLakaiNewport`, `FShoesLakaiSheffield`, `FShoesNewBalance306`, `FShoesNewBalance913`, `FShoesVansKyleWalker2`, `ESShoes`, `TAShoes`, `BWShoes`, `TLShoes`
    * `Base Top Type` - This is the list of base top styles in the game.
      * `MHoodie`, `MShirt`, `MShirtLong`, `MShirtButtonLong`, `MSweater`, `FShirt`, `ESShirt`, `TAShirt`, `BWHoodie`, `TLSweater`
    * `Base Bottom Type` - This is the list of base bottom styles in the game.
      * `MPants`, `MPantsDenim`, `MPantsSweat`, `MShortsDenim`,	`MShortsKhaki`,	`FPantsDenim`, `ESPants`, `TAPants`, `BWPants`, `TLPants`
* `Texture Set` - Defines a default texture set for a mesh that is not based on default gear.  Includes color/albedo, normal map, and mask map.  It's one of our custom `ScriptableObjects`, called `XLGM Texture Set`.
* `Alpha Mask Thresholds` - Set the threshold(s) for various alpha masks when this mesh is applied.  It will add it to the gear template if it is not already defined, or override it if it is.  Typically used for masking various areas of the body.
* `Material Alpha Masks` - Set the alpha masks on this mesh's material.  The one that makes the most sense here is a location of `PantsWaist` as the other types are meant to apply to the body.

### `XLGM Board Gear Metadata`
* `Display Name` - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* `Prefix` - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.
* `Category` - This is the category of the gear and will dictate which category folder the mesh shows up in.
  * `Deck`, `Griptape`, `Trucks`, `Wheels`
* **Texturing**
  * `Base On Default Gear` - Use this for a mesh that has a close UV to one of the original meshes.  Allows you to re-use the existing textures/prefixes associated with the base mesh.
    * `Base Truck Style` - This is the list of base truck styles in the game.
      * `Trucks`, `TrucksIndependent`, `TrucksThunder`, `TrucksVenture`
    * **NOTE:** There are no drop downs for `Deck`, `Griptape`, or `Wheels`.
### `XLGM Skater Metadata`
* `Display Name` - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* `Prefix` - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.
* `BasedOn` - Determines which skater's gear you'd like to use.
  * `Male`, `Female`
* `Texture Sets` - This is a list of `XLGM Texture Set`s that will be mapped over to the new meshes materials.

***
These are the `ScriptableObject`s that are used by `XL Gear Modifier`.  You can create any of these by right clicking and hovering `Create`.  You should find these three objects at the top of the list.  

### `XLGM Alpha Mask Texture Info`
* This was a class that was taken directly from `SkaterXL` but will hopefully be extracted soon into a DLL that we can use directly in our projects.  Use this to set alpha mask textures on the material of a particular mesh.
* `Type` - This is the location to which the `Threshold` will be applied. 
  * `Arms`, `Chest`, `Legs`, `Feet`, `PantsWaist` 
* `Texture` - The texture to be used.

### `XLGM Gear Alpha Mask Config`
* This was a class that was taken directly from `SkaterXL` but will hopefully be extracted soon into a DLL that we can use directly in our projects.  Use this in order to control the alpha masking done on a particular mesh. 
* `Mask Location` - This is the location to which the `Threshold` will be applied. 
  * `Arms`, `Chest`, `Legs`, `Feet`, `PantsWaist`
* `Threshold` - The threshold to be evaluated.

### `XLGM Texture Set`
* Used to provide a default set of textures for a mesh.  Generally will be sued when the mesh is **not** based on default gear.  If you leave any of the three fields blank, there are default "empty" textures that the mod will fall back on.
* `Texture Color` - This is the default texture the shader will use unless the user supplies an override in the Gear folder.  If left blank, an empty albedo will be used.
* `Texture Normal Map` - This is the default normal map the shader will use unless the user supplies an override in the Gear folder.  If left blank, an empty normal map will be used.
* `Texture Mask PBR` - This is the default mask map the shader will use unless the user supplies an override in the Gear folder.  If left blank, an empty mask map will be used.