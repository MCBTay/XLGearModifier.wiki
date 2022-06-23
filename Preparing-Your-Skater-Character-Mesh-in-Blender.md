### Blender

## Project Files
New XLGM Rig (FBX) <br>
https://drive.google.com/file/d/17fIEBy41Adxf9qlq-W03ZZMU99ow7LT6/view?usp=sharing

New XLGM Rig (Blender Project) <br>
https://drive.google.com/file/d/1ycBlkR7POxK89e0UZGvE_24zkApI6i_5/view?usp=sharing

Everything is sorted into collection "folders".

## Setup
1. Open the `Skater Rigged for XLGM 2022.blend` project in Blender
1. Import your new character model

    ![Screenshot_1](https://user-images.githubusercontent.com/13354972/175334310-74a6b8aa-d600-47ae-8238-46f0a4226129.png)

## Modify, Scale, and Position Your Character Mesh

1. Setup your character mesh to be the same height as the regular skater.

    ![Screenshot_2](https://user-images.githubusercontent.com/13354972/175334696-a02f93ff-8195-4114-b918-57f08fa65ab3.png)

1. After making your modifications, apply "Transformations" by doing `CTRL + A -> Apply All Transformations`. This will set your objects origin point to `(0,0,0)`, the scale to `(1,1,1)`, and rotation to `(0,0,0)`. This will make for a clean import into Unity later.

    ![Screenshot_3](https://user-images.githubusercontent.com/13354972/175334990-58443e7a-2528-40bd-a229-be4f8fb42db0.png)
    ![Screenshot_4](https://user-images.githubusercontent.com/13354972/175335000-b0545759-338d-4050-bd5d-cf66ae084319.png)

1. Go to `Edit -> Preferences -> Add-Ons` and search for `Rigify`; enable this add-on.
    
    ![Screenshot_5](https://user-images.githubusercontent.com/13354972/175335695-2f41c2d0-80b1-47da-a96d-3919d026e53f.png)

1. Press `Shift + A` and add `Armature > Basic > Basic Human (Meta-Rig)`

    ![Screenshot_6](https://user-images.githubusercontent.com/13354972/175336029-38149cf1-bb80-4942-9869-e502ea23f679.png)
    ![Screenshot_7](https://user-images.githubusercontent.com/13354972/175336503-861ff601-27c7-4565-9c61-16615cdb4557.png)

1. Scale the skeleton down using `S` to match the height of the new character model
    
    ![Screenshot_8](https://user-images.githubusercontent.com/13354972/175336707-64649063-3586-4025-b4b0-b97bc59f73a5.png)

1. Go to `Pose Mode` and `rotate, scale, and move` the bones for Head, Arms, Waist, Legs, and Feet of the skeleton to match the pose of the character model <br>
    ✏️ **TIP:** Use the `X-Axis Mirror` option within the sidebar `Tool > Pose Options` menu to modify both sides at the same time.
    
    ![Screenshot_9](https://user-images.githubusercontent.com/13354972/175340022-18f3b622-ff62-4cdf-befa-635f86df8027.png)

    ![Screenshot_10](https://user-images.githubusercontent.com/13354972/175340915-8436de31-8334-467f-8221-b5ef11a44e23.png)

1. After positioning is good, while still in `Pose Mode`, select the entire skeleton (by pressing `A`) and go to `Pose -> Apply -> Apply as Rest Pose`

    ![Screenshot_11](https://user-images.githubusercontent.com/13354972/175341278-ba64d2cc-06c5-4b98-b9c2-a225c0db3f02.png)

1. Switch back to `Object Mode`. Select the Skeleton and `Apply > All Transformations` to reset the scale to `(1,1,1)` and the rotation and position to `(0,0,0)`.

1. Select the ⚠**CHARACTER**⚠ first , then `Shift + Click` the skeleton. Right click and go to `Parent > Armature Deform > With Automatic Weights`.

    ![Screenshot_14](https://user-images.githubusercontent.com/13354972/175344472-5e075600-2bf5-4826-b95d-f42a0d976826.png)

1. You should see on the Character mesh, within the `Object Data` tab, all of the new vertex groups.

    ![Screenshot_15](https://user-images.githubusercontent.com/13354972/175344525-2ed0d688-b5d3-4004-837c-00fcdba0f125.png)

1. At this point, make your original Skater visible again. Use `Pose Mode` to match up the new Character to the original skater's pose (T Pose).

    ![Screenshot_16](https://user-images.githubusercontent.com/13354972/175345376-178974eb-ea2c-4858-8360-8161201b40b6.png)


1. Once positioned correctly, on the New Character, go to your `Modifiers` tab, and APPLY the "Armature" (meta-rig) modifier.

    ![Screenshot_17](https://user-images.githubusercontent.com/13354972/175345345-62410174-c790-4947-96a5-084af7f1a025.png)

1. Select the new Character, and go to the Vertex Groups in the `Object Data` tab. Click the drop-down arrow and click `Delete All Groups`. This will remove all of the old Armature vertex groups, which we no longer need.

    ![Screenshot_18](https://user-images.githubusercontent.com/13354972/175346145-a7c1b4cf-5a5b-4d37-aa29-25c676c5f840.png)

1. You can now `Hide` or `Delete` the Meta-Rig skeleton. It's purpose is done.
    
## Rigging the new Character to the Skater armature

1. `Unhide` the `Armature2022` skeleton.

1. Select the ⚠**CHARACTER**⚠ first , then `Shift + Click` the skeleton. Right click and go to `Parent > Armature Deform > With Automatic Weights`.

1. You should now have the Skater XL skeleton vertex groups in the `Object Data` tab on the New Character.

    ![Screenshot_19](https://user-images.githubusercontent.com/13354972/175348886-8a7b8179-0f39-4223-a839-524001175cfb.png)

1. Select the Character and go to `Weight Paint Mode`

    ![Screenshot_22](https://user-images.githubusercontent.com/13354972/175349254-0a05a29f-4088-436b-b93c-2970de5e1e71.png)

1. Click `Weights > Smooth`
    1. On the very bottom of the screen, you should see a new pop-up for `Smooth Vertex Weights`. Change `Active Group` to be `All Groups`. Change `Iterations = 1` to `Iterations = 2` (or whatever you think works best)

    ![Screenshot_20](https://user-images.githubusercontent.com/13354972/175349513-0db69a02-299f-4f66-8aa6-f2b58ccf8b23.png)
    ![Screenshot_21](https://user-images.githubusercontent.com/13354972/175349554-05b539f1-96bf-415a-99f5-0d2e383be78f.png)

1. You can spot check the way the character moves by putting the `Armature2022` into `Pose Mode` and adjusting the bones to see how the character moves.
1. Feel free to adjust any weights within the Vertex Groups, to make sure that only the proper body parts are moving when certain bones are being moved.

![Screenshot_25](https://user-images.githubusercontent.com/13354972/175350619-7b155a93-b9ca-458f-98e3-83d9a0521f77.png)

1. At this point, the model is rigged and ready for export!

## Export

1. Always ensure that your Rig is in `Rest Pose` before exporting.

    ![Screenshot_26](https://user-images.githubusercontent.com/13354972/175350757-92aaca84-842b-4bbe-ac42-13264ff77fa1.png)

1. In `Object Mode`, select the New Character and the `Armature2022` skeleton.
1. Go to `File > Export > FBX`

    ![Screenshot_27](https://user-images.githubusercontent.com/13354972/175351510-bfa7c969-4e55-47a4-acef-9b429dff5d8d.png)

1. Select your "SXL XLGM" preset if you have one
    1. Otherwise, follow this setup...<br>
    ![](https://user-images.githubusercontent.com/13354972/174639782-ef3853f9-619a-4822-9988-c08dcd7d1fea.png)

1. Name and save the file to your specified folder.
1. Congratulations! You are done with Blender!