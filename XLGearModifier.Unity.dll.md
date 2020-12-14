`XLGearModifier.Unity.dll` is an assembly that contains scripts for asset creators to get the most out of creating assets for `XL Gear Modifier`.  These script names are all prefixed with `XLGM` such that they're easier to find in the Unity Editor.  This assembly is loaded by `XL Gear Modifier` at runtime, so no need to worry about delivering this script with your assets. 

**NOTE:** Use of at least one of these scripts is **required** to put your assets into `XL Gear Modifier`.

### `XLGM Clothing Gear Metadata`
* `Display Name` - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* `Prefix` - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.
* `Sprite` - This is the sprite/icon that will be used in the menu.
* `Category` - This is the Category of the gear and will dictate which category folder the mesh shows up in.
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

### `XLGM Board Gear Metadata`
* `Display Name` - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* `Prefix` - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.

### `XLGM Skater Metadata`
* `Display Name` - This is the name that will be displayed in the menu.  If left blank, we will use the prefab name.
* `Prefix` - This is the 'prefix' or 'type' associated with the mesh. This will be used in order for the mod to know which mesh to load but also to know which textures to load.  Arguably more important for meshes that are not based on default gear.  Examples from the base game would be MHatDad or FHatDad.


***

### `XLGM Alpha Mask Texture Info`

### `XLGM Gear Alpha Mask Config`

### `XLGM Texture Set`