Version 4 of the Romhack Races baserom has made several changes to the vanilla game via patches and hex edits that are either to provide quality of life changes, bug fixes or accommodate ease of level-building.

# Demo Level

The baserom has a Demo level inserted into level 105 (which is normally "Yoshi's Island 1" but that has been moved to the unused level 112) that shows off or explains the custom blocks and advice for constructing your level right when you open Lunar Magic.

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