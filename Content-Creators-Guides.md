# IMPORTANT!!!

⚠️ ⚠️ ⚠️ PLEASE!!!!! ⚠️ ⚠️ ⚠️ 

Before you attempt to upgrade your Unity project from XLGM 1.5 --> XLGM 2.0 scripts, PLEASE BACK UP YOUR PROJECT FOLDER.

We will not be held responsible for breaking your assets and we will probably not help you for whatever crazy fuckery will happen.

Now.... onto the guide...

## Adding Scripts to Unity

### Unity Project Setup
1. Open your (High Definition Resolution Pipeline) Unity project
1. **If you're upgrade your existing XLGM 1.5 project:**
1. 1. Locate your existing version of `XLGearModifier.Unity.dll` in your project and delete it.  This will cause all of your assets to reimport.  Let your project finish the reimport before continuing.
1. Install `XLGearModifier_SDK.unitypackage`.  
    1. There are two ways you can install it:
        - Via the Assets menu
            1. Click `Assets -> Import Package -> Custom Package...`
            ![Screenshot_13](https://user-images.githubusercontent.com/13354972/172196842-e1954039-2a40-4d5f-b4b9-01fb41286045.png)

            1. Find the file downloaded called `XLGearModifier_SDK.2.0.0.unitypackage`
            ![Screenshot_14](https://user-images.githubusercontent.com/13354972/172196908-57a6a57d-0339-4512-aea9-186363e36f88.png)
        
        - By double clicking
            1.  Give the Unity project you'd like to install the XLGearModifier_SDK to focus.  Then go find the `XLGearModifier_SDK.unitypackage` you downloaded and double click it.

    1. Dialog will be shown showing all of the assets.
    ![Screenshot_15](https://user-images.githubusercontent.com/13354972/172196874-f9ebc0e2-a8f3-4527-978c-499582388a64.png)

    1. Click Import.  This will install the SDK into `Assets/XLGM_SDK` by default.              
    ![Screenshot_17](https://user-images.githubusercontent.com/13354972/172197069-d0a532fb-a3df-431a-99b7-be68fd3d6704.png)


## Custom Gear

### Blender

1. **Setup**
1. **Armature**
1. **Exports**

### Unity

1. **Import your Clothing Mesh**                 
![Screenshot_19](https://user-images.githubusercontent.com/13354972/172197782-345e6f9b-ee38-46b6-a989-825db63839b9.png)

1. **Extract the Material and Textures from the mesh to your Unity Editor**
   1. Open the Mesh Object and click `Extract Materials` and make a materials folder for your mesh (this helps for organization)
   1. Open the Mesh Object and click `Extract Textures`
      1. If this option is available, you will need to manually import your character textures for the materials to be assigned properly
      ![Screenshot_18](https://user-images.githubusercontent.com/13354972/172197599-f7bd34d9-5631-4a94-9ba6-fbb3ebd0be40.png)

1. **Create a Prefab of your mesh**
   1. Drag the Mesh from the Project to the Scene                
   ![Screenshot_20](https://user-images.githubusercontent.com/13354972/172198173-01955d9b-7007-4f14-9286-67cb48aef09e.png)

   1. Drag the Mesh from the Scene back to your Project folder. This will create a Prefab
   ![Screenshot_21](https://user-images.githubusercontent.com/13354972/172198193-22cc3a8c-6d34-4105-878a-a1d9d201ef80.png)

1. **Double Click your new Prefab to edit.**
![Screenshot_22](https://user-images.githubusercontent.com/13354972/172198475-a725c922-b2cc-4b74-b202-cb36fa90ef0c.png)

1. **Click `Add Component` and search using the term `XLGM`**
   1. Add the `XLGM Clothing Gear` Script
![Screenshot_23](https://user-images.githubusercontent.com/13354972/172198623-845587ab-7ba8-49c2-98fc-4a829245f2b6.png)
![Screenshot_24](https://user-images.githubusercontent.com/13354972/172198844-108c63a7-482d-41d2-89b1-ed7d5b69dd48.png)

1. **Update the Script**

| Item             | Description                                                                                                                                                                                                                                |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Display Name     | This is the name of the item in the in-game Custom Gear Menu                                                                                                                                                                               |
| Creator Name     | Your name!                                                                                                                                                                                                                                 |
| Skater           | Male or Female; Male Gear will ONLY show up for Male skater, same for Female Gear and Female skater                                                                                                                                        |
| Sprite           | What icon will show in the Gear Menu                                                                                                                                                                                                       |
| Category         | What group it will show inside in the Gear Menu                                                                                                                                                                                            |
| Template Prefix  | This is the name that will be used at the beginning of your custom gear folder Textures. Example: `MBackwardsHat`                                                                                                                          |
| Alpha Masks      | 1. If using Alpha Masks, you can update the number to be 0 - any <br> 1. Select the Location from the dropdown <br> 1. Change the Threshold (between 0 - 250)                                                                                        |
| Is Layerable     | This will allow multiple items to be equipped at the same time from the same category (Hat + Hair, Two Hairs, Two Shirts, etc)                                                                                                             |
| Based on Default | When ON, this will allow you to target the already in-game prefixes to pull textures from, such as `MPants` or `ESShirt`, etc                                                                                                              |
| Prefix Alias     | This will allow your mesh to target a different set of textures, using the same prefix - such as pointing `Hoodie Hood Up (MyNewHoodieHoodUp_` and `Hoodie Open Front (MyNewHoodieOpen_)` to the same single texture set of `MyNewHoodie_` |

![Screenshot_25](https://user-images.githubusercontent.com/13354972/172199050-5353bcde-7b1c-4d66-bc2e-2acb864de29f.png)
![Screenshot_26](https://user-images.githubusercontent.com/13354972/172199452-00be982d-9d28-4f95-9eef-b785a5d66b84.png)

   1. Click `Prepare XLGM Clothing` button                
   ![Screenshot_27](https://user-images.githubusercontent.com/13354972/172199984-8327afb4-849a-4ca5-b4d3-3c287249dd3c.png)
   ![Screenshot_28](https://user-images.githubusercontent.com/13354972/172199985-6e280aa7-c39c-493a-be76-919d617c9410.png)


      1. This will update the `Mesh` with the proper scripts in order to work
1. **Open the Mesh in the Prefab list**
   1. Checkbox ON `Update When Offscreen`. (Note: when this is off, at certain angles in-game, the mesh will disappear!)
   ![Screenshot_30](https://user-images.githubusercontent.com/13354972/172205584-2854ae36-257d-4ef9-a74e-f10e22cf8992.png)

   1. Update your Materials with the proper Texture and settings (such as Base Color texture, Normal texture, MaskPBR texture, smoothness value, alpha clip, double-sided, etc)
   1. Drag your Extracted Materials onto the proper slots of the Mesh, to ensure the mesh is using the Materials you have manually updated
   ![Screenshot_29](https://user-images.githubusercontent.com/13354972/172200372-17957f71-abca-46ac-8e5a-aa2a78dbccfc.png)
   ![Screenshot_32](https://user-images.githubusercontent.com/13354972/172206865-53a425b9-731e-47da-8798-9a06591c7d51.png)

   1. Manually review to make sure all of the materials and scripts are properly setup
      1. Review `Materials`
      1. Review `MaterialController` Scripts and make sure that MaterialIDs are present
      1. Review `PrefabController` Script
1. **Drag the Prefab into your AssetBundles list to create a new AssetBundle for this Gear.**
   1. You can alternatively drag the prefab into an existing AssetBundle in order to add multiple prefabs to a single bundle.
   ![Screenshot_33](https://user-images.githubusercontent.com/13354972/172207330-2b34b23b-866e-41e4-b2b9-10792c5e3f41.png)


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
