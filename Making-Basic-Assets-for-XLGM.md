## GUIDE - Making Assets for XLGM
Here's the walkthrough guide on getting assets from Blender > Unity > Skater XL.

1. <a href="#blender">Blender Steps</a>
2. <a href="#xl-gear-modifier-script-preparation">XL Gear Modifier script preparation Steps</a>
3. <a href="#unity">Unity Steps</a>


### **Blender**
1. Open the "`Skater Rigged for XLGM.blend`" project in Blender
1. At this point, you'll see a few things:
- Collection > Male Assets > `Hats, Hair, Tops, Bottoms, Feet, Misc, Game Body`
- Collection > Female Assets > `F Hats, F Hair, F Tops, F Bottoms, F Feet, F Misc, F Game Body`
- Skeleton - `Armature1`

Inside each collection, you will find a selection of 'demo' assets to study and reference when making your own!

"`Armature1`" is the skeleton. This skeleton is used for both the male and female.

<a href="https://media.discordapp.net/attachments/801933735309606953/801933845234581524/Screenshot_4.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933845234581524/Screenshot_4.png" width=300></a>


3. Turn "hide item" on/off with the 'eyeball' icon, to see or hide these demo items.
1. Turn on the "`Male Assets > Game Body > Body`" mesh, if you want to make clothing for the male.
1. Turn on the "`Female Assets > F Game Body > FemaleGeneric`" mesh, if you want to make clothing for the female.

** **NOTE: in this guide, we will make an item for the male skater** **

6. Modify, scale, and position your new clothing item.

<a href="https://media.discordapp.net/attachments/801933735309606953/801943233566474240/Screenshot_22.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801943233566474240/Screenshot_22.png" width=300></a>

7. Assign your clothing item to have the "`Armature1`" to be a Parent of the mesh.

<a href="https://media.discordapp.net/attachments/801933735309606953/801944762591477760/Screenshot_24.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801944762591477760/Screenshot_24.png" width=300></a>

8. Assign an "Armature" modifier and assign the "`Armature1`" skeleton to the mesh.

<a href="https://media.discordapp.net/attachments/801933735309606953/801944767779962940/Screenshot_25.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801944767779962940/Screenshot_25.png" width=300></a>
<br>
<a href="https://media.discordapp.net/attachments/801933735309606953/801945206945480754/Screenshot_26.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801945206945480754/Screenshot_26.png" width=300></a>

9. Select your mesh and add the proper "Vertex Groups", based on what part of the skeleton should move your clothing (the head, the chest, the arm, the leg, etc...)
1. _NOTE: Make sure the vertex groups have the exact same spelling/capitalization as the skeleton bones you are using._
1. Select your mesh and click "`Mode > Weight Painting`" in the top left corner
1. Select the Vertex Group from the list and assign weights.

Blue = 0% weighting

red = 100% weighting

Gradient color in-between will move the mesh slightly

(**TIP: Study the weights and vertex groups from the demo assets included in the project!**).

<a href="https://media.discordapp.net/attachments/801933735309606953/801933854809260032/Screenshot_10.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933854809260032/Screenshot_10.png" width=300></a>

13. Click your mesh and `Shift + Click` the skeleton.

<a href="https://media.discordapp.net/attachments/801933735309606953/801948945520656404/Screenshot_27.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801948945520656404/Screenshot_27.png" width=300></a>

14. Click `File > Export > FBX`

<a href="https://media.discordapp.net/attachments/801933735309606953/801933848622530570/Screenshot_6.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933848622530570/Screenshot_6.png" width=300></a>

15. Set your export settings to what you see in this image:

<a href="https://media.discordapp.net/attachments/801933735309606953/801948948473708564/Screenshot_28.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801948948473708564/Screenshot_28.png" width=300></a>

16. You are done with Blender!

***

### **XL Gear Modifier script preparation**

1.  Find and Open the zip of the `XL Gear Modifier` mod
1. Select the "`XLGearModifier.Unity.dll`" file and extract it to a location you can remember

<a href="https://media.discordapp.net/attachments/801933735309606953/801951084859752458/Screenshot_18.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801951084859752458/Screenshot_18.png" width=300></a>

***

### **Unity**

**Project Setup**

1. Open Unity Hub and create a new "`HDRP Project`" - It is recommended you use `Unity Version 201934.8f1`
1. Name your project and select a location you'll remember

<a href="https://media.discordapp.net/attachments/801933735309606953/801933850891649034/Screenshot_8.png"  target="_blank">
<img src="https://media.discordapp.net/attachments/801933735309606953/801933850891649034/Screenshot_8.png" width=300></a>

3. On the HDRP Pop-Up message, click "Install Configuration Editable Package" (_Note: You should only have to do this one time ever_)
1. Click "`File > New Scene`" and Create a new Scene and name it something.
1. In the Project files browser on the bottom left, Right click "Assets" folder and click "`Create > Folder`" and name it "XLGM Gear" or anything you'd like, for organizational purposes.
1. Open your new folder and add a 2nd and 3rd folder named "`Meshes`" and "`Prefabs`". This will also help you stay organized.
1. Open the "`Scripts`" folder.
1. `Right click > "Import New Asset"` and select the latest "`XLGearModifier.Unity.dll`" file, from which we extracted in the previous section.

**Importing Your Asset**
1. asd