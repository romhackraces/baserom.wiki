If you would like to use the Romhack Races Baserom for your own project but want to remove some of the resources used within it you can rebuild the entire baserom and exclude things you don't want.

## How to Rebuild

### Create a Clean Starter ROM

In the "Backup" folder there is a `fastrom_2mb.bps`, patching this will create an "empty" ROM that is already expanded to 2MB and has FastROM enabled. 

If you plan to continue to use the baserom build tools, set your hack name in the `Defines\@your_defines.bat` file to keep things running smoothly.

### Undoing Graphics Modifications

If you don't want to use any of the graphics modifications in the RHR baserom, delete the `Graphics` folder and then re-extract the vanilla graphics from you fresh ROM. You can do this by opening your new ROM in Lunar Magic and performing the `File > Graphics > Extract Graphics from ROM` action (or by clicking the red normal mushroom button in the toolbar).

**Important:** if you remove the modified graphics, be sure to not apply `SpriteRemap.asm` and `MarioGFXDMA.asm` with Asar by removing them from list_asar.txt.

### Removing or Excluding Resources

Each tool has a list file that dictates what resources that would be inserted by each of the tools in each of their respective folders, e.g. `list_asar.txt`, by removing items from those lists they will be excluded from being inserted with the build scripts.

**Important:** Some more complex components, e.g. Screen Scrolling Pipes, have items inserted by multiple tools so be sure to remove all references in all tools when removing or excluding these.

