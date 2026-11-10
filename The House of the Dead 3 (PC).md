<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=Hod3pc.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `hod3pc.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Arcade Mod` : Applies my [Arcade Mod](https://github.com/argonlefou/Hotd3pc_ArcadeMod) to the game if checked
  * `NoCursor` : Remove mouse cursor from game window if checkedRemove crosshairs from game if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available
  * `Arcade Mod Settings` : Open the arcade mod configuration tool
 
## <img src="/assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
`LEFT` / `RIGHT` buttons are used when the player must choose a path during the game.<br>  
As an alternative, I added an `ACTION` button : press it while aiming to the left half of the screen to trigger the `LEFT` key, and to the right half of the screen to trigger the `RIGHT` key.

 
## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Data is saved `\NVRAM` directory inside the game main folder (usually in the parent folder of `hod3pc.exe`)

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- A texture pack can be downloaded [HERE](https://community.pcgamingwiki.com/files/file/2469-house-of-the-dead-3-texture-fix-pack/) to fix some graphics issue from the Windows port of the game.
- Enabling Arcade Mod will allow the game to run like a portable app (no Registry check, no Windows folder used, etc...) and it does not alter any of the original game file. Just unchecking the option or running the game normally without U-Shoot will keep the original game as it was created.
- If `NoInput` option is checked  along with `Arcade Mod` option, there will be no controls in game : Arcade Mod inputs will only work with U-SHoot.