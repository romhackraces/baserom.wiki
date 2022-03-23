Version 4 of the Romhack Races baserom has made several changes to the vanilla game via patches and hex edits that are either to provide quality of life changes, bug fixes or accommodate ease of level-building.

## Demo Level

Yoshi's Island 1 (level 105 in Lunar Magic) has been replaced with a Demo level that shows off or explains the custom blocks and advice for constructing your level.

[![demo level](https://i.imgur.com/RePyw71.png)](https://i.imgur.com/RePyw71.png)

## Graphics Changes & Additions

### Map16 Additions

Page 02 of Map16 has several common tiles laid out in a readable way as well as the included custom blocks with their graphics and other global graphics. While it is still [advisable to construct levels using the Lunar Magic "Objects" menu](https://www.smwcentral.net/?p=viewthread&t=104943) these tiles are here for your convenience.

![page 02 of Map16](https://i.imgur.com/AnzY3Ou.png)

### Extended Tiles for Mario

[A patch has been applied](https://smwc.me/s/26002) to upload all of Mario's 8x8 tiles that were originally in `GFX00.bin` via DMA. This means that several tiles are now dynamically loaded instead of being stored in the main graphics, the benefit has been to free up space in SP1 that allowed for some sprite remapping. This will have an effect on how Mario looks in Lunar Magic (shown below) but will not have any effect in-game.

![Off Mario Tiles](https://i.imgur.com/mmSblps.png)

### Sprite Remaps

The graphics for the note block and ON/OFF block bounce sprites have been remapped, as well as the tiles for Yoshi's tongue and throat, which means there will be no more broken graphics when using these in levels that do not have the proper header. The tiles for these sprites are now in `GFX00.bin` (see below) so if you make changes to the presents logo be sure to preserve those changes.

![GFX00 Updates](https://i.imgur.com/gR4Ppho.png)

### Global Blocks

Much of the graphics for Big Bush object (in GFX17) have been removed as well as some additional remapping on various vanilla objects to accommodate graphics for global line guides, custom blocks and extra animations. The bush tiles are available as ExGraphics `ExGFXFE` as needed if you desire them in your levels (see the demo level for an example).

![GFX17 Updates](https://i.imgur.com/DvHRJje.png)

### Font

A custom 8x8 font and symbol pack (as seen in the demo level) has been included in ExGraphics `ExGFXFF` for use as in-level text.

![font](https://i.imgur.com/1hkBUFH.png)

### Minor Visual Changes & Fixes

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
- palette of the double hit shell [has been changed](https://github.com/romhackraces/baserom/blob/main/common/asar/HexEdits.asm#L90) to appears grey in game (this will also affect the green parakoopa). To undo this, change the value in HexEdits.asm and reapply them.

## Block Additions

![block additions](https://i.imgur.com/s224of6.png)

A handful of commonly used custom blocks have been included in version 4, as shown above:
- blocks that only Mario can pass through
- blocks that only sprites can pass through
- directional one-way blocks
- ON/OFF blocks, a block that is solid when a switch is ON and not when switch OFF and vice versa
- a block that breaks when a thrown sprite hits it
- a block that silently kills any sprite, including held sprites (**Warning: this will lock the game if you're in P-balloon as the balloon is a held sprite.**)
- an instant death block, even when Mario is on Yoshi or has a powerup.

A demonstration of each can be found in the 105 level in the baserom itself.

## Sprite Changes

The classic and upside down Piranha Plant has been restored via hex editing and can be used from the sprite menu as normal without the need for ExGraphics.

![piranha plants](https://i.imgur.com/36VyOFP.png)

## Gameplay Changes

Some minor changes have been made to the game to optimize it for building Kaizo levels:

- Doors have been edited to have larger enterable region (similar to the boss door).
- Mario-Sprite interaction has been patched to be every frame (colloquially known as the "Frame Rules" patch).
- Scrolling with the L/R buttons has been disabled.
- Midways do not give powerups.
- Spinning is guaranteed to flip your direction while Mario is cape-flying.
- the bridge will no longer break in the Reznor fight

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