A common mod in various versions of the game is to customize the textures being used on the "Skateshop".  The "Skateshop" is the room the skaters are in during gear selection.  Previously you had to modify the asset bundle where those assets were contained and load that back into your game, but SkaterXL's conversion to Addressables is making that more and more difficult.

Now in XLGearModifier, there is support to allow you to customize these textures easily through the Gear folder.  The mod is looking for:
- `SkateShop.png`
- `SkateShop.normal.png`
- `SkateShop.maskpbr.png`

If any of these textures are found, they will be applied to the skateshop the next time you enter gear selection.

![Screenshot_5](https://user-images.githubusercontent.com/13354972/175352566-04b20929-3936-44e8-9798-55637ce88ed4.png)

### 🗒️ Notes
- Currently, only PNG is supported.  If there is enough demand for other file types (jpg/jpeg for example), we can look into adding support for those.


**Template:**
![SS_M_SkateShop_01_CC](https://user-images.githubusercontent.com/13354972/178033615-79d7e1c0-b456-4092-8c3f-b8b92708cf13.png)

Non-shiny MASKPBR:
![Empty_Maskpbr_Map](https://user-images.githubusercontent.com/13354972/178033704-65701aad-b563-4241-92dc-137df38f4a92.png)
