Version 4 of the Romhack Races baserom has made several changes to the vanilla game via patches and hex edits that are either to provide quality of life changes, bug fixes or accommodate ease of level-building.

# Demo Level

The baserom has a Demo level inserted into level 105 (which is normally "Yoshi's Island 1" but that has been moved to the unused level 112) that shows off or explains the custom blocks and advice for constructing your level right when you open Lunar Magic.

# Graphics Changes & Additions

A significant number of graphical changes have been made to the base game, this is mostly to accommodate the addition of custom assets while avoiding the use of ExGraphics.

## Extended Tiles for Mario

[A patch has been applied](https://smwc.me/s/26002) to upload all of Mario's 8x8 tiles that were originally in `GFX00.bin` via DMA. This means that several tiles are now dynamically loaded instead of being stored in the main graphics, the benefit has been to free up space in SP1 that allowed for some sprite remapping. This will have an effect on how Mario looks in Lunar Magic but will not have any effect in-game.

## Remapping

### Global Sprites

In the newly available space in SP1, the graphics for the note block, glass block and ON/OFF block bounce sprites have been remapped to open tiles, as well as the sprite tiles for Yoshi's tongue & throat and the lava splashes which means there will be no more broken graphics when using these in levels that do not have the proper header.  An additional tile for a Poison Mushroom is also included as that was added to the baserom.

**NOTE: as the tiles for these sprites are now in `GFX00.bin` if you make changes to the "Presents" logo be sure to preserve those changes**

### Rearranged Sprite Tiles

The tiles for the flopping cheep-cheep have been remapped to SP3 (using space freed up by SP1 remaps) so all graphics for the fish are in the same slot, but some minor rearranging has been done to `GFX13` to accommodate their graphics, this affects one of the Hammer Brother's Hammer frames and the egg shell tile.

In the space freed up in SP2 by the flopping fish, the stem tile for the Piranha plant and the other sliding koopa frame has been remapped to those locations.

Also in SP2, the coin game coin was remapped to use the regular sprite coin so the Donut Lift sprite could be inserted.

## Global Blocks

The global line guides, custom blocks, tiles for Screen Scrolling Pipes and global block animations use tile locations that are the graphics for the Big Bush object and Large Slanted Pipe, but have to be loaded in via ExGraphics as `ExGFXE17` and they will overwrite those objects' tiles in-game.

## Font

An entirely optional custom 8x8 font and symbol pack (as seen in the demo level) has been included in ExGraphics as `ExGFXFF` for use as in-level text.

## Changed Vanilla Graphics

### Rope (GFX16)

Since the line guides are now a global graphic, the rope tile set has been adjusted to give the ropes a proper corner tile for use with ground objects. Additionally the log bridge object has been remapped to this tileset, with its tiles no longer being in `GFX19`.


## Map16 Additions

Page 02 of Map16 has several common tiles laid out in a readable way as well as the included custom blocks with their graphics and other global graphics. While it is still [advisable to construct levels using the Lunar Magic "Objects" menu](https://www.smwcentral.net/?p=viewthread&t=104943) these tiles are here for your convenience.

Page 03 of Map16 has the tiles for the Screen Scrolling Pipes.

# Block Additions

A handful of commonly used custom blocks have been included in version 4, as shown above:
- blocks that only Mario can pass through
- blocks that only sprites can pass through
- directional one-way blocks
- ON/OFF blocks, a block that is solid when a switch is ON and not when switch OFF and vice versa
- a block that breaks when a thrown sprite hits it
- a block that silently kills any sprite, including any held sprites.
- an instant death block, even when Mario is on Yoshi or has a powerup.
- a power-up and flight filter block
- an abridged version of screen scrolling pipes
- a custom question mark blocks with a variety of sprites in them to override positional block limitations.
- a throw block that is an infinite source of blocks.

# Sprite Changes

The classic and upside down Piranha Plant has been restored via hex editing and can be used from the sprite menu as normal without the need for ExGraphics.

Through a variety of patches some vanilla sprites now have new features that can be enabled by setting the extra bit of each:

1. You can place a disco shell if you insert of of the shell sprites (number DA, DB, DC, DD or DF) with extra bit set to 1.

2. You can spawn a variety of kicked shell by:
	
   * placing one of the 4 Koopa sprites (sprite number 4 through 7) with extra bit set to 1 to get a kicked shell of the same color. 
   * placing a Green Parakoopa (sprite 8 or 9) with extra bit set to 1 will spawn a kicked "special green shell" (sprite DF). 
   * placing a Buzzy Beetle (sprite 11) with extra bit set to 1 will spawn a kicked Buzzy.

3. You can now place a Throw Block (sprite 53) with the extra bit set to 0, the block will spawn in the stationary state, if set to 1 it will spawn kicked towards Mario. 

4. You can place a triple rotating Ball 'n' Chain by inserting the three rotating gray platforms (sprite E0) with extra bit set to 1.

# Tweaks

Many minor fixes or edits have been made to the base game via [hex edits](https://github.com/romhackraces/baserom/blob/main/Asar/Tweaks.asm).

## Gameplay Changes

Some minor changes have been made to the game to optimize it for building Kaizo levels:

- Doors have been edited to have larger enterable region (similar to the boss door).
- Mario-Sprite interaction has been patched to be every frame (colloquially known as the "Frame Rules" patch).
- Scrolling with the L/R buttons has been disabled.
- Midways do not give powerups.
- the rescue message when Yoshi hatches from an egg has been removed
- Spinning is guaranteed to flip your direction while Mario is cape-flying.
- the bridge will no longer break in the Reznor fight
- the framerule on yellow koopa jumping has been removed
- the float framerule has been removed from Cape
- Horizontal pipes now have an exit sound.
- Bob-Omb explosions now interact with Mario and other sprites every frame
- RNG has been removed from jumping fireballs/podobos
- the timeout on the intro message has been shortened
- Mario won't shoot fireballs while spin jumping
- Mario won't clip through a Mega Mole when it gets upwards speed while standing on it


## Fixed Bugs & Glitches

A number of bugs and glitches have been patched out of the original game so they will not impact your levels:

- Yoshi stomp hitbox will no longer wrap the screen
- double hitting an ON/OFF switch is no longer possible
- horizontal pipes now make an exit sound
- beating a boss in sublevel 18 will no longer glitch Yoshi and stop Mario from walking past a goal tape
- you can no longer duplicate blocks glitch.
- double sprite bug, where spinjumping on two sprites at once can end up hurting you, is fixed.
- the game will no longer freeze when collecting a feather outside the screen during auto-scroll.
- entering pipes, bouncing of enemies, or hitting enemies with shells 256 times will no longer overflow the game.
- game will no long crash after eating a berry and collecting a Fire Flower at the same time.
- Mario will no longer remain in a climbing state when being pushed off a rope.
- the "Time Up!" message will no longer appear when you die in a level with no time limit.
- throwing held items while spinning and pressing a direction is made consistent
- you can no longer duplicate a P-Switch with Yoshi by tonguing a pressed switch.
- clipping into noteblocks or any block in a wall (to get a jump off of it) has been patched out
- you can no longer go though blocks while using a P-balloon or Lakitu cloud, by holding the left and right buttons simultaneously.
- a number of bugs when using HDMA have be fixed
- a bug where the message box closing removes sprite tiles has been fixed
- a glitch with blocks not activating when hit with thrown sprites has been fixed

## Visual Changes & Fixes

Several minor visual problems and oversights in the vanilla game have been fixed or corrected:
- the bottom tiles of the Goal point poles have been re-tiled in map16 to appear normal
- the animation frames of the midway have been fixed
- animated castle stairs/conveyors have been fixed to have bricks
- the chuck arm's palette has been fixed
- dolphin tails will no longer appear when they are vertically off screen
- the backwards end tile on the turn block bridge sprites have been corrected
- the palette error on the "S" of MARIO START has been corrected
- Wendy's bow animation has been fixed
- the Swooper ceiling and dead Swooper graphics have been fixed
- an incorrect tile in the keyhole iris effect has been fixed
- the Erase Game darkening has been removed
- the incorrect tile color in the layer 3 cave background has been fixed
- the unused Yoshi dust has been restored