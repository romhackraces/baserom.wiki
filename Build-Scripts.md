**Important:** the Lunar Helper tool is the recommended method for building the baserom as it can safely resolve conflicts and insure an issue-free build of your romhack every time you make a change, since it is designed to build a rom from scratch in the event of a problem. 

Also, if you opt to use the batch scripts, anything you do using those may be overwritten by Lunar Helper if you switch to using them instead of that tool as Lunar Helper will not be aware of those changes since it typically monitors your ROM for updates when you use it.

So, if you are comfortable using batch files and resolving issues manually while building your hack, this script set will still prove useful.


### !initialize_baserom.bat
The baserom does not come with any tool executables in its zip file, both to keep the file size down and prevent any issues regarding distribution of those programs. Instead we provide this batch script which will initialize a fresh baserom by downloading all the tools needed and putting them in their proper place for use with the baserom.

### !build_hack.bat
This is the legacy build script from before the baserom switched to a Lunar Helper workflow. It can run the usual rom hack tools on demand with a keypress as well has make a BPS patch for distribution.

### !backup_hack.bat
This is a manual backup script. It can create time-stamped backups and utilize a number of functions in Lunar Magic to export and save parts of your romhack--mainly Map16, any edited levels, and the shared palette.

### !restore_from_backups.bat 
This script is a counterpart to the above `!backup_hack` script, it can import levels, map16 and shared palettes into a specified from from a backup. Additionally it can import global data and the overworld from a backed-up copy of your hack's rom file.