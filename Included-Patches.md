
## Fixes
- [No More Sprite Tile Limits](https://smwc.me/s/24816)
    * allows more sprite tiles to be displayed on screen simulateneously
- [Extended No Sprite Tile Limits](https://smwc.me/s/24642)
    * the same as above but for extended sprite tiles
Free Up Tile 69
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
- [Rexes With Extra Bit Set Are Squished](https://smwc.me/s/27788)
    * starts a Rex in squished state
- [Spike Top Ceiling Cling](https://smwc.me/s/18949)
    * patch to allow spinies to be placed on the ceiling
- [Triple Ball 'n' Chain](https://smwc.me/s/19256)
    * enhances the triple grey platform sprite to be a triple ball n' chain when the extra bit is set