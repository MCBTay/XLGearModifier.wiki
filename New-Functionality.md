### Gameplay
1. Works on the latest Public branch (`SXL 1.2.2.8`)
1. Works on the latest Alpha branch (`SXL 1.2.5.6`)
1. Custom skaters!
1. Texturing the skate shop!
1. "What's Equipped?" Menu has been overhauled and is now actually helpful
    - Shows Creator Name when applicable
    - Shows Alias when applicable
    - Expands as more gear items get added
    - Scrolls once you exceed vertical viewport.
        - To use: From any menu, move your stick to the LEFT to access the scroll-bar. To go back to the Gear Menu, move your stick to the RIGHT.
1. Male/Female flag for clothing
1. When unequipping an item, the preview is removed.
1. Layerables have been reworked to hopefully be a bit more flexible and predictable.
    - Items in category `Other` or `FacialHair` are always allowed, they don't block any other gear.
    - You cannot apply two of the same prefix/template ID twice.  For example, MShirt will block any other MShirt.
    - If both items are layerable, it should be allowed.
1. Added loading indicator messages for both built in and user bundles.
    - Displays 'Loading built in bundles...' once started and 'Loaded built in bundles.' once completed.
    - Displays 'Loading x user bundles...' once started and 'Loaded x user bundles.' once completed, where x is the number of bundles that were found.

### Unity Editor
1. XLGMClothing Script
   1. "Alias" textures allow for multiple meshes to use a single 'texture' prefix
   1. "Alpha Mask" integrated into script
   1. "Creator Name" shows your name next to the item in the "What's Equipped?" Menu