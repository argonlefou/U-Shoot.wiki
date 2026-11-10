<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=DeadstormSpecial.xml-blue?style=for-the-badge">

> ⚠️ <br>T<b>he official branch of RPCS3 does not support System 357 emulation. In order to run this arcade game, a specific build must be used. They are known as: </b>
* `RPCS3 0.0.26-local_build Alpha` (`rpcs3.exe` must be used)  
* `RPCS3 0.0.27-local_build Alpha` (`rpcs3-gun.exe` must be used)  

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unpack RPCS3 emulator, the game files and setup the whole package so that the emulator can run the game.

* Run the game once (if it was not already done) and wait for RPCS3 to fully generate the game PPU cache. U-Shoot will not start if the game PPU cache files are not detected.

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `rpcs3-gun.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
U-Shoot will replace some of the PPU cache files from the game with it's own custom ones, totally disabling the emulator inputs.  
In order to restore emulator controls, simply remove the game `cache` folder and run it again to create a new one.

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Data is saved into the `dev_hdd1\caches\` folder in the emulator main directory.

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- The emulated game window title can be changed in RPCS3 settings (`Config` > `Emulator` > `Game Window Title`), default value is OK but if it has been changed, make sure the `%T` value is set as U-SHoot will need the game name to find the correct window and adjust aiming.
- If ennemies are not hit by bullets when shooting at them, check `Write Color Buffers` in the emulator settings (`Config` > `GPU` > `Additional Settings`)

