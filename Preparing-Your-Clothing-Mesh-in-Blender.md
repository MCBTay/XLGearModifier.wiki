## Project Files
Male & Female Skeleton (with demo assets) - BLENDER FILE
- [Mega.nz](https://mega.nz/file/WZVHCYZC#OGMBWIaze_3hnld7EXZxraSsUI11CZ0zuAvJCnM4OLw)
- [Google Drive](https://drive.google.com/file/d/1mDxlsXx6_yYjOFiASA3NJCZ4TdjYnhXy/view?usp=sharing)

Everything is sorted into collection "folders".

## Setup
1. Open the `Skater Rigged for XLGM.blend` project in Blender
1. At this point, you'll see many collections.  Inside each collection, you will find a selection of 'demo' assets to study and reference when making your own! `Armature1` is the skeleton. This skeleton is used for both the male and female.  The collections are as follows:
    - Collection > Male Assets > `Hats`, `Hair`, `Tops`, `Bottoms`, `Feet`, `Misc`, `Game Body`
    - Collection > Female Assets > `F Hats`, `F Hair`, `F Tops`, `F Bottoms`, `F Feet`, `F Misc`, `F Game Body`
    - Skeleton - `Armature1`

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801933845234581524/Screenshot_4.png)

### 🗒️ Notes
- Turn "hide item" on/off with the 'eyeball' icon, to see or hide these demo items.
- Turn on the "`Male Assets > Game Body > Body`" mesh, if you want to make clothing for the male.
- Turn on the "`Female Assets > F Game Body > FemaleGeneric`" mesh, if you want to make clothing for the female.

## Modify, Scale, and Position Your Clothing Mesh
In this guide, we will make a simple item for the male skater.
1. Setup your mesh to how you want it to sit on the rig.

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801943233566474240/Screenshot_22.png)
1. After making your modifications, apply "Transformations" by doing `CTRL + A -> Apply All Transformations`. This will set your objects origin point to `(0,0,0)`, the scale to `(1,1,1)`, and rotation to `(0,0,0)`. This will make for a clean import into Unity later.

    ![Screenshot_3](https://user-images.githubusercontent.com/13354972/174638455-f0a83254-59fa-4b2f-b5f7-8477b51326a7.png)

1. Assign an `Armature` modifier and assign the `Armature1` skeleton to the mesh.

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801944767779962940/Screenshot_25.png)
    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801945206945480754/Screenshot_26.png)
1. Select your mesh and add the proper "Vertex Groups", based on what part of the skeleton should move your clothing (the head, the chest, the arm, the leg, etc...)
   - 🗒️ **NOTE:** _Make sure the vertex groups have the exact same spelling/capitalization as the skeleton bones you are using._
   - Select your mesh and click `Mode > Weight Painting` in the top left corner
   - Select the Vertex Group from the list and assign weights.
       - Blue = 0% weighting, Red = 100% weighting
       - Gradient color in-between will move the mesh slightly
    - ✏️ **TIP:** Study the weights and vertex groups from the demo assets included in the project!

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801933854809260032/Screenshot_10.png)
1. Click your mesh and `Shift + Click` the skeleton.

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801948945520656404/Screenshot_27.png)
1. Click `File > Export > FBX`

    ![image](https://cdn.discordapp.com/attachments/801933735309606953/801933848622530570/Screenshot_6.png)
1. Set your export settings to what you see in this: <br>
(Blender 2.9x) <br>
    ![Screenshot_2](https://user-images.githubusercontent.com/13354972/174639782-ef3853f9-619a-4822-9988-c08dcd7d1fea.png)

1. You are done with Blender!