## ⚠️⚠️ WARNING!!!!! ⚠️⚠️ 

Before you attempt to upgrade your Unity project from XLGM 1.5 --> XLGM 2.0 scripts, PLEASE BACK UP YOUR PROJECT FOLDER.

We will not be held responsible for breaking your assets and we will probably not help you for whatever crazy fuckery will happen.

***

## What Is It?
The XLGearModifier SDK are the tools necessary to add XLGearModifier scripts to your assets.  In previous versions of XLGearModifier, you simply had a single DLL file to drop into your Unity project, called `XLGearModifier.Unity.dll`.  However, in the new version of XLGearModifier, there are a few more files to manage.  Because of this, we thought it'd be easier on everyone involved to wrap it up in a `.unitypackage` so that installs and future upgrades are easier than ever.

The XLGearModifier SDK contains 5 files:
- `XLGearModifier.Unity.dll` - This is very similar to the DLL from older version.  Contains our metadata scripts as well as some of our user interface scripts.  This is used by the mod at runtime.
- `XLGearModifier.Unity.Editor.dll` - This is a new assembly that contains all of XLGearModifier's editor tools.  This is only used in the editor and not shipped as a part of the mod.  All of the functionality here is exclusive to the Unity Editor.
- `Dependencies/AwaitExtensions.dll` - `SkaterXL.Core.dll` depends on this assembly, so it is included for compatibility reasons. Not shipped as a part of the mod, is exclusive to the editor.  This assembly already exists in the game's code.
- `Dependencies/SkaterXL.Core.dll` - `SkaterXL.Gear.dll` depends on this assembly, so it is included for compatibility reasons. Not shipped as a part of the mod, is exclusive to the editor.  This assembly already exists in the game's code.
- `Dependencies/SkaterXL.Gear.dll` - An assembly containing several of the classes we're leveraging in this new version of XLGearModifier.. Not shipped as a part of the mod, is exclusive to the editor.  This assembly already exists in the game's code.

## Installation Instructions
1. Open your (High Definition Resolution Pipeline) Unity project
1. 🛠️ If you're upgrading your existing XLGM 1.5 project, do this additional step.  If not, skip to step 3. 🛠️ 
    1. Locate your existing version of `XLGearModifier.Unity.dll` in your project and delete it.  This will cause all of your assets to reimport.  Let your project finish the reimport before continuing.
1. Install `XLGearModifier_SDK.unitypackage`. 
    1. There are two ways you can install it:
        - Via the Assets menu
            1. Click `Assets -> Import Package -> Custom Package...`
            ![Screenshot_13](https://user-images.githubusercontent.com/13354972/172196842-e1954039-2a40-4d5f-b4b9-01fb41286045.png)

            1. Find the file downloaded called `XLGearModifier_SDK.2.0.0.unitypackage` -- this is found as part of the Github PROJECT RELEASE.
            ![Screenshot_14](https://user-images.githubusercontent.com/13354972/172196908-57a6a57d-0339-4512-aea9-186363e36f88.png)
        
        - By double clicking
            1.  Give the Unity project you'd like to install the XLGearModifier_SDK to focus.  Then go find the `XLGearModifier_SDK.unitypackage` you downloaded and double click it.

    1. Dialog will be shown showing all of the assets.
    ![Screenshot_15](https://user-images.githubusercontent.com/13354972/172196874-f9ebc0e2-a8f3-4527-978c-499582388a64.png)

    1. Click Import.  This will install the SDK into `Assets/XLGM_SDK` by default.              
    ![Screenshot_17](https://user-images.githubusercontent.com/13354972/172197069-d0a532fb-a3df-431a-99b7-be68fd3d6704.png)

1. 🛠️ If you're upgrading your existing XLGM 1.5 project, do this additional step.  If not, you're finished! 🛠️ 
    1. At this point, all of your prefabs will be broken, missing references to the `XLGMClothingGearMetadata` script.  If the SDK installed correctly, and your project is buildable, you should see an entry in the menu bar for XLGM.
    ![image](https://user-images.githubusercontent.com/1085747/174190634-44703029-dc27-4126-8a06-d16c7fb50420.png)
    1. Run `XLGM -> Upgrade From 1.5 -> Upgrade Prefabs`.  This script will attempt to walk through all of your prefabs and convert them to XLGearModifier 2.0 compatible.  Most of your data will be retained, but it's still a good idea to go over your prefabs after this and ensure things are as you expect.
    ![image](https://user-images.githubusercontent.com/1085747/174190683-40e0476e-5c8a-4537-af10-5605480ea7c6.png)


