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