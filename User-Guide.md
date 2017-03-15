# Utilities

## Reset All ![Reset All default icon](https://github.com/giltwist/T-Square/blob/master/src/main/resources/assets/tsquare/textures/items/itemResetAll.png?raw=true)

This tool resets any and all saved T-Square configuration data for the player. To prevent accidental use, it only activates with a sneak-right click.

## Move Block ![Move Block default icon](https://github.com/giltwist/T-Square/blob/master/src/main/resources/assets/tsquare/textures/items/itemMoveBlock.png?raw=true)

This tool nudges a block in space for those times when it's not convenient to just break and replace for whatever reason.  Activates as follows:

* Left: Push away from clicked face by 1 block but only to air
* Right: Pull towards clicked face by 1 block but only to air
* Sneak-Left: Push away from clicked face by 1 block, overriding the destination block
* Sneak-Right: Pull towards clicked face by 1 block, overriding the destination block

## Rotate Block ![Rotate Block default icon](https://github.com/giltwist/T-Square/blob/master/src/main/resources/assets/tsquare/textures/items/itemRotateBlock.png?raw=true)

This tool rotates the clicked block (if it can be rotated), as follows:

* Left: Rotate based on clicked face
* Right: Rotate based on face opposite clicked.

Many blocks rotate in a set order regardless of the face clicked.

## Block Info ![Block Info default icon](https://github.com/giltwist/T-Square/blob/master/src/main/resources/assets/tsquare/textures/items/itemBlockInfo.png?raw=true)

This tool is used to examine blocks as follows:

* Left: Examine material
* Right: Examine block state.

## Eye Dropper ![Eye Dropper default icon](https://github.com/giltwist/T-Square/blob/master/src/main/resources/assets/tsquare/textures/items/itemEyeDropper.png?raw=true)

This tool saves either the material or complete block state for use with other tools.  Note that a complete block state includes materials.  Use as follows:

* Left: Select material for placement
* Right: Select block state for placement
* Sneak-Left: Select material for replacement
* Sneak-Right: Select material for replacement

## Paintbrush ![Paintbrush default icon](https://github.com/giltwist/T-Square/blob/master/src/main/resources/assets/tsquare/textures/items/itemPaintbrush.png?raw=true)

This tool changes a block to a new material or block state using the saved information from the *Eye Dropper* or whatever block is in the off-hand. Note that offhand overrides use the block's default state.  Offhand overrides may not work with blocks that are placed from a separate item (such as cake item vs cakeblock item). Activations are as follows:

* Left: Paint material (offhand overrides eye dropper)
* Right: Paint block state (offhand overrides eye dropper)
* Sneak-Left: Paint material (eye dropper only) 
* Sneak-Right: Paint block state (eye dropper only)

# Replace Mode ![Replace Mode: All default icon](https://raw.githubusercontent.com/giltwist/T-Square/master/src/main/resources/assets/tsquare/textures/items/toggleReplaceModeAll.png)

This item is placed in the offhand slot in order to tell shape tools which blocks should be replaced. By default, the item spawns in the the all mode, which replaces all blocks in within the shape.  Having no item in the offhand slot is equivalent to replace all. The following clicks change the Replace Mode:

* Left: Material
* Right: Block State
* Sneak-Left: Material Exclude
* Sneak-Right: Block State Exclude

## Material (M) ![Replace Mode: M default icon](https://raw.githubusercontent.com/giltwist/T-Square/master/src/main/resources/assets/tsquare/textures/items/toggleReplaceModeM.png)

This mode replaces all blocks of the selected replace material.  For example, if wool is selected, both blue wool and orange wool would be replaced.


## Material Exclude (Mx) ![Replace Mode: M default icon](https://raw.githubusercontent.com/giltwist/T-Square/master/src/main/resources/assets/tsquare/textures/items/toggleReplaceModeMx.png)

This mode replaces all blocks EXCEPT the selected replace material.  For example, if wool is selected, blue wool would not be changed but spruce logs and air would be.


## Block State (S) ![Replace Mode: S default icon](https://raw.githubusercontent.com/giltwist/T-Square/master/src/main/resources/assets/tsquare/textures/items/toggleReplaceModeS.png)

This mode replaces all blocks of the exact block state selected.  For example, if blue wool is selected, blue wool  would change, but orange wool would be untouched.  Keep in mind that block rotation is part of a block state.


## Block State Exclude (Sx) ![Replace Mode: M default icon](https://raw.githubusercontent.com/giltwist/T-Square/master/src/main/resources/assets/tsquare/textures/items/toggleReplaceModeSx.png)

This mode replaces all blocks EXCEPT the exact block state selected.  For example, if blue wool is selected, blue wool would not be changed but orange wool and glass would be.

# Basic Shapes

## Cuboid (2 Corners) ![Cuboid (2 Corners) default icon](https://github.com/giltwist/T-Square/blob/master/src/main/resources/assets/tsquare/textures/items/itemCuboidCorners.png?raw=true)

This tool selects the entire cuboid region between two user-defined points as follows:

* Left: Select points
* Right: Clear points
* Sneak-Left: Fill region with material
* Sneak-Right: Fill region with block state

# Advanced Shapes

Coming Soon