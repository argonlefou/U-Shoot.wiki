<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=PrimevalHunt.xml-blue?style=for-the-badge">

>**⚠️ 🏆<br>All credits goes to [LinuxLoader](https://github.com/lindbergh-loader/linuxloader) team for the Lindbergh emulation layer,  
as U-Shoot is only wrapping it to replace controls.**

## <img src="assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Download and unpack [LinuxLoader](https://github.com/lindbergh-loader/linuxloader)

* Unpack the game rom somewhere

* Edit the `linuxloader.ini` file to set the `PRIMEVAL_HUNT_SCREEN_MODE` option as desired

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed
 
  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `linuxloader.exe` if none has been already set in the [Default Path](./Main-GUI-Window#default-paths) options, or if a specific different path is needed for that game.

  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set the path to the game elf `main.exe`
 
  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#-available-options))

* Start the game, either by the GUI button <img src="assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Game ELF` : Game binary, mandatory to run the linux loader
  * `TEST Menu` : Run game TEST mode if checked
  * `LinuxLoader options` : If you are using some custom commandline parameters to run `linuxloader.exe` (ex: `--config` or `--controls` options)
  * `Screen Mode` : Select the option to match the mode set in `linuxloader.ini` (`PRIMEVAL_HUNT_SCREEN_MODE` setting)
  * `Hide Console` : Hide the DOS console created by the game
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
### Touch Screen
The original cabinet is using a 2nd screen (Touch Screen) to allow player to move and do some actions.  
That screen can be display and emulated by the emulator, based on the `PRIMEVAL_HUNT_SCREEN_MODE` setting in the `linuxloader.ini` file. It's important to set U-Shoot [option](#-available-options) `Screen Mode` to the same value to properly map the controller aim to the game screens.
<br><br>
To use the touch screen, simply aim to it with P1 or P2 controller and press the `TOUCH SCREEN` system input button. (It can safely be mapped to the same button as the `TRIGGER` player inputs).  
Gestures and control of the character view angle will not work, but moving and selecting buttons on screen will.   

### Reload
* If the reload is set to `OUT OF SCREEN` in game `TEST` menu, use the `RELOAD` player input to activate it (this will shoot out of screen).   
* If the reload is set to `PUMP` in game `TEST` menu, use the `PUMP` player input to activate it.   

## <img src="assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `eeprom.bin` and `sram.bin` files in the game ELF directory

## <img src="assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Cursor, display ration, resolution, fullscreen options are in the linuxloader config file, see their wiki for more details
- Only the following `linuxloader.ini` screen modes will be supported by U-Shoot: `1`,`2` and `3`.   
`0` is the same as `2`  
`4` is not worth it on horizontal screens 
- The game screen originally uses 4/3 format. If `KEEP_ASPECT_RATIO = true` is set in `linuxloader.ini` file and the Touch Screen not displayed at all, it may be necessary to set U-Shoot `X Scaling` option to `4/3` for that game to properly scale the X Axis and remove offsets created by the left/right black borders
