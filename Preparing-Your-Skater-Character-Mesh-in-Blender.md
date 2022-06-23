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

1. Select the CHARACTER first, then `Shift + Click` the skeleton. Right click and go to `Parent > Armature Deform > With Automatic Weights`.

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

1. 

1. 












1. Assign an `Armature` modifier and assign the `Armature2022` skeleton to the mesh.

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801944767779962940/Screenshot_25.png)
    ![Screenshot_12](https://user-images.githubusercontent.com/13354972/175333572-4f4d5e1d-0f15-4748-b0d1-d38e64553f3d.png)

1. Select your mesh and add the proper "Vertex Groups", based on what part of the skeleton should move your clothing (the head, the chest, the arm, the leg, etc...)
   - 🗒️ **NOTE:** _Make sure the vertex groups have the exact same spelling/capitalization as the skeleton bones you are using._
   - Select your mesh and click `Mode > Weight Painting` in the top left corner
   - Select the Vertex Group from the list and assign weights.
       - Blue = 0% weighting, Red = 100% weighting
       - Gradient color in-between will move the mesh slightly
    - ✏️ **TIP:** Study the weights and vertex groups from the demo assets included in the project!

## Export

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801933854809260032/Screenshot_10.png)
1. Click your mesh and `Shift + Click` the skeleton.

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801948945520656404/Screenshot_27.png)
1. Click `File > Export > FBX`

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801933848622530570/Screenshot_6.png)
1. Set your export settings to what you see in this: <br>
(Blender 2.9x) <br>
    ![Screenshot_2](https://user-images.githubusercontent.com/13354972/174639782-ef3853f9-619a-4822-9988-c08dcd7d1fea.png)

1. You are done with Blender!