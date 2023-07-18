The Romhack Races baserom comes with a significant number of patches to the base game. They are listed below with a brief summary to explain why they are used.

## Bug Fixes
- [$13FB Game Crash Fix](https://smwc.me/s/18319)
    * this fixes a crash that occurs during sprite collision, notably when collecting a fire flower and eating a berry on Yoshi
- [Block Duplication Fix](https://smwc.me/s/18413)
    * patches out the ability to use a held sprite to duplicate a block; the baserom has modified this patch to make this toggleable via FreeRAM
- [Bounce Blocks Death Fix](https://smwc.me/s/25647)
    * fixes an issue where Mario can trigger blocks that have a bounce sprite when dying
- [Cape Layer 2 Position Fix](https://smwc.me/s/12328)
    * fixes an issue with the Capespin hitbox persisting if the game is frozen, e.g. during power-up/down, etc.
- [Cluster Boo Ducking Fix](https://smwc.me/s/11618)
    * fixes a bug where ducking doesn't actually work with cluster boos/bats.
- [Dark Room Background Fix](https://smwc.me/s/19456)
    * allows the spotlight/dark room effect to be used in other level modes (besides 11) and not erase the background
- [Feather Autoscroll Freeze Fix](https://smwc.me/s/19333)
    * fixes a game crash that occurs if you collect a feather while offscreen in an autoscroller
- [Horizontal Scroll Snap Fix](https://smwc.me/s/29085)
    * fixes an issue where the screen snaps horizontally when the player isn't in the middle of the screen
- [Item Box Mushroom Priority Fix](https://smwc.me/s/18320)
    * changes the Mushroom to be a lower priority sprite in the item box, not overriding a reserve Flower
- [Layer 2+3 Wallrun Triangle Fix](https://smwc.me/s/21413)
    * enabled the wall run triangle to be used on Layer 2
- [Line Guide Acts-Like Fix](https://smwc.me/s/23847)
    * allows you to use the line guide tiles outside of the Rope graphics header
- [No Sprite Interaction Fix](https://smwc.me/s/19222)
    * fixes an issue in sprite interaction where sometimes a sprite in a given slot won't interact with another
- [P-Balloon and Cloud Clipping Fix](https://smwc.me/s/8771)
    * removes the glitch where if you press left and right simultaneously you can pass through blocks while in the cloud or p-balloon
- [P-Switch Duplication with Yoshi Fix](https://smwc.me/s/22611)
    * prevents the Glitch where you can grab and spit out a used p-switch with Yoshi to get another
- [Proximity Wraparound fix](https://smwc.me/s/26926)
    * fixes a bug in the proximity-to-sprites check where it can wrap the screen border
- [Question Block Item Collision Fix](https://smwc.me/s/29094)
    * removes collision from sprites spawned from blocks for a short time so they can't interact with other sprites
- [Rollover Fix](https://smwc.me/s/14053)
    * fixes an issue where if you exceed 255 door entries, enemy bounces, or shell hits the game will overflow
- [Time Up Fix](https://smwc.me/s/15110)
    * prevents "TIME UP" from appearing when you die in a zero time limit level
- [Walljump/Note Block Glitch Fix](https://smwc.me/s/19932)
    * prevents Mario from catching on solid tiles when he jumps at a wall

## Sprite Fixes
- [Dead Spring Fix](https://smwc.me/s/29595)
    * fixes an issue where springs can warp Mario if they are killed (usually by sprite-kill blocks)
- [Ball n' Chain and Yoshi Interaction Fix](https://smwc.me/s/22761)
    * this fixes an issue where Yoshi can be hurt by the middle of a ball n' chain
- [Hammer Bro Fix](https://smwc.me/s/18722)
    * allows more than one Hammer Brother to be placed
- [Line-Guided Rope Length Fix](https://smwc.me/s/18948)
    * changes the Rope so it's length isn't sprite memory dependent
- [Moving Castle Block Offscreen Handling Fix](https://smwc.me/s/18721)
    * fixes an issue in the Castle block where it doesn't despawn when offscreen
- [Rope Fix](https://smwc.me/s/8784)
    * fixes the bug where being pushed off a rope by a wall will leave Mario in climbing state
- [Skull Raft Fix](https://smwc.me/s/20145)
    * removes the issue in the skull raft where Mario can get stuck between two skulls
- [Springboard Fixes](https://smwc.me/s/22084)
    * this patch prevents Mario from being able to regrab a springboard very briefly after it's been kicked as well as prevents Mario from losing his x speed on the same frame one is picked up
- [Sprite Ceiling Fix](https://smwc.me/s/14697)
    * fixes an issue with a number of sprite's collision where they will pass through a ceiling when they come in contact with it
- [Sprite Scroll Fix](https://smwc.me/s/13675)
    * fixes an issue with sprite despawning during screen scroll (not via L/R)
- [Triple Rotating Platform Vertical Level Fix](https://smwc.me/s/21707)
    * a fix for the rotating platform not spawning when placed in vertical levels
- [Vertical Level Bowser Statue Fireball Fix](https://smwc.me/s/16781)
    * fixes a bug where Bowser statue fireballs don't despawn offscreen in vertical levels
- [Vertical Spawn/Despawn Fix](https://smwc.me/s/22833)
    * fixes a glitch where sprites despawn when (re)entering the screen vertically

## Visual Glitch Fixes
- [BG Candle Flames Priority Fix (for SA-1 MaxTile)](https://smwc.me/s/32380)
    * if using SA-1 there is an issue with the candle flames having priority over other sprites, this fixes that
- [Bob-omb Kicked Palette Fix](https://smwc.me/s/24684)
    * fixes an issue in the bob-omb where when it is kicked while flashing it sticks in that palette
- [Climbing Net Door on Subscreen Boundary](https://smwc.me/s/32586)
    * fixes a mostly visual bug in the Net door sprite where it doesn't fully erase tiles behind it when on a screen boundary
- [Spike Swim Fix](https://smwc.me/s/17740)
    * fixes an issue where when Mario takes damage underwater during a swim his graphics appear garbled
- [Star/Slide Kill GFX Fix](https://smwc.me/s/30709)
    * fixes the garbled graphics when you kill a sprite via slide or star that does not have death graphics
- [Title Window Cleaner](https://smwc.me/s/8975)
    * removes garbage tiles from the title screen that appear when certain sprites are on positions in the overworld
- [Torpedo Ted Offscreen Smoke Fix](https://smwc.me/s/26503)
    * patches out Torpedo Teds smoke appearing when vertically offscreen
- [Victory Pose Fix](https://smwc.me/s/22372)
    * fixes a visual issue with Mario's head being squish at level end when small and on Yoshi
- [Yoshi Pipe Animation Fix](https://smwc.me/s/30127)
    * fixes an issue where a dismounted Yoshi will use an entering-a-pipe pose when Mario enters a pipe

## Changes for Consistency
- Capespin Direction Consistency
    * makes it so pressing spin while in flight will consistently turn Mario around; the baserom has modified this patch to make this toggleable via FreeRAM
- Capespin Hitbox Consistency + Net Punching Hitbox Correction
    *  this patch makes the capespin hitbox is always active on both sides of Mario, check for interaction with sprites every single frame, and check for interaction with tiles either on the left or right side of Mario based on whether the frame is even or odd.
- [Double Spinjump Antifail](https://smwc.me/s/13400)
    * prevents Mario from dying when spinjumping on two sprites at once
- Item Release Consistency Fix
    * this largely makes item throwing and dropping consistent with Mario's movement or the direction on the D-pad being held
- [Player X Speed Fix](https://smwc.me/s/24862)
    * patches Mario's x-speed oscillation to be consistent when he is at max speed as well as his inability to jump when going at high speed

## Optimizations
- [Optimize 1F0](https://smwc.me/s/31950)
    * fixes an issue where placing sprites on slope-assist tiles runs up the CPU usage and could potentially cause slowdown
- [Fixed Color Data NMI Optimizer](https://smwc.me/s/18596)
    * improves how the background colour is stored so there's fewer cycles used during NMI
- [Lunar Magic's "VRAM Patch" Optimization](https://smwc.me/s/28028)
    * optimizes Lunar Magic's handling of VRAM
- [Layer 2 Buoyancy Optimization](https://smwc.me/s/16366)
    * fixes slowdown that may occur if use Lunar Magic's second buoyancy option but still have water tiles on Layer 2
- [Status Bar NMI Optimizer](https://smwc.me/s/33996)
    * faster NMI for the Status Bar saving more scanlines

## Additional Patches

- [No More Sprite Tile Limits](https://smwc.me/s/24816)
    * allows more sprite tiles to be displayed on screen simulateneously
- [Extended No Sprite Tile Limits](https://smwc.me/s/24642)
    * the same as above but for extended sprite tiles
- Free Up Tile 69
    * patch to re-assign the empty tile at $69 in SP1 to $83 to allow it to be used for other purposes

## New Features
- [Individual Dragon Coin Save](https://smwc.me/s/22888)
    * patches the Dragon Coin system so they are saved when collected
- [ObjecTool 0.5](https://smwc.me/s/24217)
    * this system allows for the insertion of custom objects, the baserom makes use of this to enable toggleable features
- [Mario's 8x8 Tiles DMA-er](https://smwc.me/s/26002)
    * this moves all of the small 8x8 tiles used by Mario when he is climbing or swimming or caping, to be a dynamic asset freeing up a bunch of sprite tiles space in SP1
- [RAM Specific L/R Scroll Disable](https://smwc.me/s/20355)
    * rather than a global solution disabling L/R scroll this enabled it to be toggled via FreeRAM
- [RAM Toggled Status Bar](https://smwc.me/s/28449)
    * allows the status bar to be toggled via FreeRAM instead of patched out globally

## Enhancements
- Double Bounce Shell Palette
    * used to display the double bounce shell as grey in-game to distinguish it from the normal green shell
- [Monty Mole, Hammer Bro and Dry Bone Behavior on Extra Bit](https://smwc.me/s/30450)
    * these three sprite typically have a sub-map specific behaviour in vanilla, this patch changes that to be enabled by extra bit instead
- [Pitchin' Chuck Won't Turn On Extra Bit](https://smwc.me/s/28579)
    * with this patch all types of chucks will persist in their behaviour after jumping on them, instead of chasing Mario
- [Placeable (Kicked) Throw Block](https://smwc.me/s/22809)
    * this allows for placing a throw block without the need for the block object, it can be put in kicked state with extra bit
- [Placeable Disco Shell](https://smwc.me/s/21597)
    * enables a disco shell to be placed directly without the need for a yellow koopa and shell set up, saving a sprite slot
- [Placeable Kicked Shell](https://smwc.me/s/28994)
    * enables a kicked shell to be spawned  without the need for a kicking koopa, saving a sprite slot
- [Poison Mushroom](https://smwc.me/s/20440)
    * replaces one of the unused vanilla sprites with a Poison mushroom
- [Red Stem Piranha Plants on Extra Bit + Stem Fix](https://smwc.me/s/32080)
    * fixes the incorrect stem of the pirahna plants in the Vanilla game but also enhances them with extra bit functionality to have them ignore Mario
- [Rexes With Extra Bit Set Are Squished](https://smwc.me/s/27788)
    * starts a Rex in squished state
- [Spike Top Ceiling Cling](https://smwc.me/s/18949)
    * patch to allow spinies to be placed on the ceiling
- [Triple Ball 'n' Chain](https://smwc.me/s/19256)
    * enhances the triple grey platform sprite to be a triple ball n' chain when the extra bit is set

## Tweaks

Many minor fixes or edits have been made to the base game via [hex edits](https://github.com/romhackraces/baserom/blob/main/Tools/Asar/Tweaks.asm).

### Gameplay Changes

Some minor changes have been made to the game to optimize it for building Kaizo levels:

- Doors have been edited to have larger enterable region (similar to the boss door).
- Mario-Sprite interaction has been patched to be every frame (colloquially known as the "Frame Rules" patch).
- Bob-Omb explosions now interact with Mario and other sprites every frame
- the rescue message when Yoshi hatches from an egg has been removed
- the bridge will no longer break in the Reznor fight
- the framerule on yellow koopa jumping has been removed
- Horizontal pipes now have an exit sound.
- RNG has been removed from jumping fireballs/podobos
- the timeout on the intro message has been shortened
- Mario won't shoot fireballs while spin jumping

### Fixed Bugs & Glitches

A number of bugs and glitches have been patched out of the original game so they will not impact your levels:

- Yoshi stomp hitbox will no longer wrap the screen
- horizontal pipes now make an exit sound
- music won't disappear overworld when boss defeated
- game will no longer crash if trying to stop layer 3 smash with generator D2
- an issue where ? block sprites are immune to fire has been fixed
- beating a boss in sublevel 18 will no longer glitch Yoshi and stop Mario from walking past a goal tape
- a bug where the message box closing removes sprite tiles has been fixed

### Visual Changes & Fixes

Several minor visual problems and oversights in the vanilla game have been fixed or corrected:
- the chuck arm's palette has been fixed
- dolphin tails will no longer appear when they are vertically off screen
- the backwards end tile on the turn block bridge sprites have been corrected
- the palette error on the "S" of MARIO START has been corrected
- Wendy's bow animation has been fixed
- the Swooper ceiling and dead Swooper graphics have been fixed
- an incorrect tile in the keyhole iris effect has been fixed
- the Erase Game darkening has been removed
- the incorrect tile color in the layer 3 cave background has been fixed
- magikoopa's palette cycle has been corrected
- a number of bugs when using HDMA have be fixed
