

# WIP

***

**Q: How do meshes work across clients?**

**A:**
- If Player A and Player B have the same assetbundles, they should be able to see the other player's clothing meshes when equipped.
- If Player A has 1 different assetbundle and equips an item from that bundle which Player B does not have, Player B will see Player A as "Default Danny", regardless that only _ONE_ item is different.

***

**Q: How do textures work across clients?**

A:
- If Player A and Player B have the exact same textures (by name), then they will be matched and shown in-game, regardless of file path (AKA: organizing folders within your `My Documents\SkaterXL\Gear` folder).
- If Player A and Player B have the same mesh, but Player A has a different texture that Player B does not have, Player B will see the "first in the list" texture on the mesh that Player A is wearing.

***

**Q: Can I have the same assets as someone, but have the bundle be named differently?**

- Example:
- Player A: has the assetbundle `My Cool Hoodie by Redgouf` which includes a mesh that has a prefix called `MyCoolHoodie_`
- Player B: has the assetbundle `mycoolhoodiebundle` which includes a mesh that has a prefix called `MyCoolHoodie_`

A:
- Assets are based on Prefix name, so the assetbundle name can be whatever you want.


***

**Q: Can I have the same texture, but it be named different?**

A:
- When this happens, the game cannot determine that the texture is the same between players, thus cannot match them up. 

***

**Q: Can my assetbundles be in a different folder within the `Assets` folder?**

A:
- Yes!

***

**Q: What happens when I switch clothing during Multiplayer?**

A:
- From our findings, it seems as if whatever clothing/meshes/skater you load into the map as, you will always show like that to other players, regardless if you change your gear during gameplay. If you disconnect from the server and re-join, your outfit will be updated to all other players.