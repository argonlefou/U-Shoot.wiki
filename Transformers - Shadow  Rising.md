<img src="https://img.shields.io/badge/Players-1_or_2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=Transformers2.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `Transformers2.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

   <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Use `TEST Menu` tool to set game options
   
* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Display Mode` : Change between Fullscreen or Windowed state to run the game
  * `Resolution Width` : Set game rendering width (or window width if `Windowed` display mode is selected)
  * `Resolution Height` : Set game rendering height (or window height if `Windowed` display mode is selected)
  * `NoCrosshair` : Remove crosshairs and lasers lines from game if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available
  * `TEST Menu` : Change game settings

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
`TEST` menu settings are saved in `..\ShellData\` folder (starting from `Transformers2.exe` folder)

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade_/_DXVK-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Game can have some serious graphical glitch with AMD GPU/iGPU. Using [DXVK](https://github.com/doitsujin/DXVK) and lowering the resolution a bit can help solve this issue.  
Do not forget to set `dxvk.allowFse = True` in `dxvk.cfg` to inscrease performance.

