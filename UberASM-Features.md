## Enable LR Scrolling

Scrolling the screen with L/R is disabled baserom-wide however it can be re-enabled by setting a RAM flag. For individual levels save the following to an ASM file or include it in an existing level ASM file, and reapply UberASM.

```
init:
    lda #$01
    sta $7C ; must match Asar/RAMToggledLR.asm
    rtl
```

## Hide The Statusbar

### In Individual Levels

To hide the status bar on a per-level basis, apply `DisableStatus.asm` to each level number that you want in the `list_uberasm.txt` file in the UberASM folder (it is already applied to the Demo level 105). 

If you are using other UberASM on your level you can use the following method to hide the status bar by calling it from the `library` folder in your chosen asm by adding the following to that file, save and reapply uberASM with the build script.

```
load:
    jsl DisableStatus_load
    rtl
```

If that ASM already has a load function, simply add the `jsl DisableStatus_load` only at the start of it.

### In All Levels

If you would like to hide the status bar for all levels, it will have to be included in the ASM run during gamemode 14, which for this baserom is `retry_gm14.asm`. Just like above you will add the following to that gamemode file, save and reapply uberASM with the build script.


```
load:
    jsl DisableStatus_load
    rtl
```

## Changing the Amount of Fireballs

This baserom features the ability to set the amount of fireballs Mario can shoot in a level via a RAM flag. What this means for your levels is that by applying `MoreFireballs.asm` to your level with UberASM (this is enabled on the Demo level) you can change the number of fireballs Fire Mario can shoot to whatever you want (within technical limits).

If you already have an ASM applied to your level you can insert this into that ASM file's `init:` section.

```
; Make sure this is the same as the patch
!fireballs_freeram = $60

; How many fireballs to have in this level
!fireballs_level_amount = $05

init:
    lda.b #!fireballs_level_amount : sta !fireballs_freeram
    rtl
```

You can also in both methods set the `!fireballs_level_amount` to whatever you want by editing the file.

**Notes from the Author:**

* fireball amounts higher than 2 won't work correctly in vanilla mode 7 bosses (likely to cause graphical glitches).
* after the first 2 fireballs, the others won't be reserved like the normal ones. All this means is that Mario won't be able to shoot up to the amount you set if the extended sprite slots are full (i.e. there's a lot of extended sprites on screen), so keep that in mind for your level design. In any case, 2 fireballs are always guaranteed to spawn.
