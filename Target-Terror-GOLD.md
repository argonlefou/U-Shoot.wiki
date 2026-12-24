<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-green?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=TargetTerrorGold.xml-blue?style=for-the-badge">

>**⚠️ 🏆<br>All credits goes to [LinuxLoader](https://github.com/lindbergh-loader/linuxloader) team for the Lindbergh emulation layer,  
as U-Shoot is only wrapping it to replace controls.**

>**⚠️ <br> Raw Thrills games need an [unofficial forked](https://github.com/aderumier/linuxloader) version of linuxloader to boot.<br>This wiki has been done using build v3.15.3**

## <img src="assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

⚠️That game only runs thanks to an unofficial build of linuxloader emulator



* Download and unpack the emulator and the rom files.

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed
 
  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `linuxloader.exe` if none has been already set in the [Default Path](./Main-GUI-Window#default-path) options, or if a specific different path is needed for that game.

  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set the path to the game elf `game`
 
  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#-available-options))

* Start the game, either by the GUI button <img src="assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Game ELF` : Game binary, mandatory to run the linux loader
  * `TEST Menu` : Run game TEST mode if checked
  * `LinuxLoader options` : If you are using some custom commandline parameters to run `linuxloader.exe` (ex: `--config` or `--controls` options)
  * `Hide Console` : Hide the DOS console created by the game
  * `No white flash` : Remove the old-school white screen flashing used for CRT lightguns
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `/save` sub directory into the game ELF folder

## <img src="assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Cursor, display ration, resolution, fullscreen options are in the linuxloader config file, see their wiki for more details
- Outputs and inputs support should be independant from the version of linuxloader used and not be impacted by an emulator update, but it can't be guaranteed as updates can strip more parts of the game to include it in the loader (making the hooked coded unreachable)
