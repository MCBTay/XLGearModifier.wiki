### Blender

**Project Files**

Male & Female Skeleton (with demo assets) - BLENDER FILE

> Mega:
> https://mega.nz/file/WZVHCYZC#OGMBWIaze_3hnld7EXZxraSsUI11CZ0zuAvJCnM4OLw

> Google Drive:
> https://drive.google.com/file/d/1mDxlsXx6_yYjOFiASA3NJCZ4TdjYnhXy/view?usp=sharing 

Everything is sorted into collection "folders".


***


**Setup**

1 - Open the "`Skater Rigged for XLGM.blend`" project in Blender <br>
2 - At this point, you'll see a few things: <br>
- Collection > Male Assets > `Hats`, `Hair`, `Tops`, `Bottoms`, `Feet`, `Misc`, `Game Body`
- Collection > Female Assets > `F Hats`, `F Hair`, `F Tops`, `F Bottoms`, `F Feet`, `F Misc`, `F Game Body`
- Skeleton - `Armature1`

Inside each collection, you will find a selection of 'demo' assets to study and reference when making your own!

"`Armature1`" is the skeleton. This skeleton is used for both the male and female.

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801933845234581524/Screenshot_4.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801933845234581524/Screenshot_4.png" width=300></a>

   2A. Turn "hide item" on/off with the 'eyeball' icon, to see or hide these demo items. <br>
   2B. Turn on the "`Male Assets > Game Body > Body`" mesh, if you want to make clothing for the male. <br>
   2C. Turn on the "`Female Assets > F Game Body > FemaleGeneric`" mesh, if you want to make clothing for the female. <br>

** **NOTE: in this guide, we will make an item for the male skater** **

3 - Modify, scale, and position your new clothing item.

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801943233566474240/Screenshot_22.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801943233566474240/Screenshot_22.png" width=300></a>

4. After making your modifications, apply "Transformations" by doing CTRL + A -> Apply All Transformations. This will set your objects origin point to (0,0,0), the scale to (1,1,1), and rotation to (0,0,0). This will make for a clean import into Unity later.

< insert picture here >

5. Assign an "Armature" modifier and assign the "`Armature1`" skeleton to the mesh.

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801944767779962940/Screenshot_25.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801944767779962940/Screenshot_25.png" width=300></a>
<br>
<a href="https://cdn.discordapp.com/attachments/801933735309606953/801945206945480754/Screenshot_26.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801945206945480754/Screenshot_26.png" width=300></a>

6. Select your mesh and add the proper "Vertex Groups", based on what part of the skeleton should move your clothing (the head, the chest, the arm, the leg, etc...)
   1. _NOTE: Make sure the vertex groups have the exact same spelling/capitalization as the skeleton bones you are using._
   1. Select your mesh and click "`Mode > Weight Painting`" in the top left corner
   1. Select the Vertex Group from the list and assign weights.

Blue = 0% weighting <br>
red = 100% weighting <br>
Gradient color in-between will move the mesh slightly <br>
(**TIP: Study the weights and vertex groups from the demo assets included in the project!**).

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801933854809260032/Screenshot_10.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801933854809260032/Screenshot_10.png" width=300></a>

7. Click your mesh and `Shift + Click` the skeleton.

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801948945520656404/Screenshot_27.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801948945520656404/Screenshot_27.png" width=300></a>

8. Click `File > Export > FBX`

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801933848622530570/Screenshot_6.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801933848622530570/Screenshot_6.png" width=300></a>

9. Set your export settings to what you see in this image:

<a href="https://cdn.discordapp.com/attachments/801933735309606953/801948948473708564/Screenshot_28.png"  target="_blank">
<img src="https://cdn.discordapp.com/attachments/801933735309606953/801948948473708564/Screenshot_28.png" width=300></a>

10. You are done with Blender!