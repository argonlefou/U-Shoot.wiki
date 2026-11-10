<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=Lgi3D.xml-blue?style=for-the-badge">

>**⚠️ 🏆<br>All credits goes to Flybit (JConfig / RConfig author) for the RingWide and JVS emulation layer,  
as U-Shoot is using RConfig core and is wrapping controls around it.**

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed (watch for player Triggers that are named differently in that game)
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `LGI.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `TEST Menu` : Run the TEST menu of the game, it's not possible to open it during the actual game
  * `Region` : Select game region and language
  * `Display Mode` : Change between Fullscreen or Windowed state to run the game
  * `Resolution Width` : Set game resolution width
  * `Resolution Height` : Set game resolution height
  * `Freeplay` : Enable FREEPLAY if checked
  * `Credits to Start` : Number of requested credits to start a new game
  * `Credits to Continue` : Number of requested credits to continue after a Game Over
  * `NoCursor` : Remove mouse cursor from game window if checked
  * `NoCrosshair` : Remove crosshair if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `\sv` directory inside the game main folder

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Exiting `TEST menu` mode with the `EXIT` option from the menu is necessary for the game to save settings but will froze the game. Just exit it with U-Shoot exit key.
- If the game fails to load or crash at start, remove the `\sv` folder and it's content, and run agin from U-Shoot
