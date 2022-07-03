If you would like to use the Romhack Races baserom for your own project but want to remove some of the resources used within it you can easily do so with the Lunar Helper tool as they will simply be excluded at build time if not included.

## Excluding Asar Patches

Lunar Helper applies the list of patches defined in `config_patches.txt` in the LunarHelper folder. Removing any or all of these from this list will not apply patches to your baserom when it is (re)built.

## Removing Graphics Modifications

If you don't want to use any of the graphics modifications in the RHR baserom, delete the **Graphics** folder and then re-extract the vanilla graphics from a clean ROM, this will repopulate the Graphics folder with unmodified graphics files. You can do this by opening a clean ROM in Lunar Magic and performing the `File > Graphics > Extract Graphics from ROM` action (or by clicking the red normal mushroom button in the toolbar).

**Important:** if you remove the modified graphics, be sure to not apply SpriteRemap.asm and MarioGFXDMA.asm with Asar by removing them from `LunarHelper\config_patches.txt`.

## Removing or Excluding Tool Resources

Each tool has a list file that dictates what resources that would be inserted by each of the tools in each of their respective folders, e.g. `list_gps.txt`, by removing items from those lists they will be excluded from being inserted with the build scripts.

**Important:** Some more complex components, e.g. Screen Scrolling Pipes, have items inserted by multiple tools so be sure to remove all references in all tools when removing or excluding these.
