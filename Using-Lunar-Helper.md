Lunar Helper is the build tool for the Baserom, it's designed to entirely rebuild your rom (from scratch) whenever you want to add (or remove) things to make it always works everytime. It will also help you with quickly editing, testing and packaging your hack for distribution.

## Running

When first running Lunar Helper you will be presented with this screen:

```
Welcome to Lunar Helper ^_^
B - (Re)Build, Q - Quick Build, R - Run
T - Test (Build -> Run)
E - Edit (in Lunar Magic)
P - Package, H - Help, ESC - Exit
```

### B - (Re)Build
Creates your ROM from scratch, using your provided clean SMW ROM as a base and inserting all the configured patches, graphics, levels, etc.

### Q - Quick Build
Attempts to reuse a previously built ROM for the build process if it is available. Automatically determines if a full rebuild is needed or if only certain tools need to be reapplied or resources need to be reinserted.

### R - Run
Loads the previously-built ROM into the configured emulator for testing. The ROM must already be built first.

### T - Test (Build -> Run)
Executes the above two commands in sequence.

### E - Edit (in Lunar Magic)
Opens the previously-built ROM in Lunar Magic. The ROM must already be built first. **Note: It is important to open Lunar Magic through Lunar Helper or otherwise run Lunar Magic from your project's `Tools\LunarMagic` directory in order for Lunar Monitor to run. If you do not, your level edits will not be saved in a way Lunar Helper can track and build, and Lunar Helper will overwrite those changes on Build or Quick Build!** See below for more information on Lunar Monitor.

### P - Package
Creates a BPS patch for your ROM against the configured clean SMW ROM, so that you can share it!

### H - Help
Displays the information above about each function.

## Lunar Monitor

Bundled along with Lunar Magic and Lunar Helper is a tool to monitor your hack and enable you to quickly export levels, map16, palettes and other global data for use with Lunar Helper's (re)build functions. So, when you open Lunar Magic from the Edit option in Lunar Helper, you'll will find a new button between the Save and Undo buttons in the toolbar for 1-click export.