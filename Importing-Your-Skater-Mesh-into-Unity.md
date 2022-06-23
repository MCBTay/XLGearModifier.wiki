## Custom Characters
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

| Item            | Description                                                                                                                                                                                                                                                                                                                                                 |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Display Name    | This is the name of the item in the in-game Custom Character Menu                                                                                                                                                                                                                                                                                           |
| Skater          | Male or Female; This will dictate which gear will show for the character (when the "Allow Clothing" flag is set to TRUE)                                                                                                                                                                                                                                    |
| Template Prefix | This is the name that will be used to keep the character unique; It will also be used within the textures (explained further down)                                                                                                                                                                                                                          |
| Allow Clothing  | When this is OFF, the character will only have Deck, Grip, Trucks, and Wheels settings to change. <br> When this is ON, the character will have access to all Male or Female clothing - dependent on which Skater option was selected. <br> NOTE: Please be aware that ALL CLOTHING may not fit your custom skater, unless they were modelled for that skater to fit. |

                                                                                                                                                                                                                                                                                                                                                     
1. Click `Prepare XLGM Skater` button
      1. This will update the `Mesh` with the proper scripts in order to work
      ![Screenshot_34](https://user-images.githubusercontent.com/13354972/172211246-90da4a21-f98f-45c3-88a7-21a4fcfeee3e.png)


1. **Open the Mesh in the Prefab list**
      1. Checkbox ON `Update When Offscreen`. (Note: when this is off, at certain angles in-game, the mesh will disappear!)
      1. Update your Materials with the proper Texture and settings (such as Base Color texture, Normal texture, MaskPBR texture, smoothness value, alpha clip, double-sided, etc)
      1. Drag your Extracted Materials onto the proper slots of the Mesh, to ensure the mesh is using the Materials you have manually updated
      1. Manually review to make sure all of the materials and scripts are properly setup
      1. Review `Materials`
      1. Review `MaterialController` Scripts and make sure that MaterialIDs are present
      1. Review `PrefabController` Script
      ![Screenshot_35](https://user-images.githubusercontent.com/13354972/172211182-6544e6c0-71af-443c-867d-c692e4518e03.png)

1. **Drag the Prefab into your AssetBundles list to create a new AssetBundle for this Character.**
      1. You can alternatively drag the prefab into an existing AssetBundle in order to add multiple prefabs to a single bundle.
   ![Screenshot_36](https://user-images.githubusercontent.com/13354972/172215833-01d8de29-1a29-4afc-b5ab-54f9322acc12.png)



🚩**Notes**🚩
1. Make sure your Display name does not have any special characters ( such as `+ & ( ) - _` )
1. Make sure your prefix name does not have any special characters
1. Make sure your MaterialID's are set properly
   1. MaterialID's cannot have any spaces or special characters

    ![Screenshot_28](https://user-images.githubusercontent.com/13354972/175362071-395280e2-1ce8-49d2-ab11-2da6072b0e9c.png)

    ![Screenshot_29](https://user-images.githubusercontent.com/13354972/175362057-8c606caa-0771-4a5e-b83b-6df0ce65532e.png)
