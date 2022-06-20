So we finally updated XLGearModifier, yay!  🎉 

**Here's the bad news:**  All of your existing asset bundles are broken and incompatible. 😭 

There are a few reasons for this:
* The version of XLGearModifier that leaked was placing all of the assets on a built in HDRP shader, called HDRP/Lit.  This was a decision we were toying around with at the time, and have decided to not move forward with.  We now are back to putting all of the gear on Easy Day shaders, which gives us more uniformity as far as loading textures out of the gear folder and dealing with a single format (looking at you maskpbr textures!)
* Easy Day has shown us some love and made some changes in their SDK that we (the mod creators **and** the content creators) are going to be able to leverage now in the mod.  This itself has a few key benefits:
  * A lot of the code that we were trying to replicate and mimic to make gear work, is now 100% available in the Unity Editor.  This makes a lot of things on the mod's code side much less complex, and reducing complexity helps with stability.
  * It gives the content creator a little bit more control when it comes to materials and such.

## **Okay, that's cool -- how do I update my meshes?**
Well hopefully you still kept your unity projects around from when you originally created them.

* Open an existing unity project.
* Install the SkaterXL SDK.  (more info needed, do we install whole SDK?  just gear assemblies?)
* Make sure to include the new version of `XLGearModifier.Unity.dll` in your project, as it will have updated metadata scripts and things.
* Open the prefab that you want to update.
  * Remember the metadata script you needed to add onto the prefab that allows you to set prefix, name, and all that good stuff?  You should notice that it's pretty significantly changed.  It's got a lot less fields than it used to, and that's okay!
* As a part of the prefab, there is generally a mesh.  We're going to add some new scripts to that mesh, so open it in the inspector.  (For shoes, you'll have two meshes in a single prefab, so we'll want to do this process on both of them.)
* Press `Add Component` in the Inspector, and add a `Material Controller`.  You should see the `Material Controller` component added with a single button labeled `Find Targets`.  Click this button, and you should see the `Targets` property get filled out with your `SkinnedMeshRenderer`.
  *  You can also add alpha masks here as well for arms, chest, etc.
* Press `Add Component` in the Inspector, and add a `Gear Prefab Controller`.  You should see the `Gear Prefab Controller` component added with a single button labeled `Prepare Prefab`.  Click this button, and you should see the `Bone Names` list and `Root Bone Name` fields populated.

That's it!


# Can this page be deleted?