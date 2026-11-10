<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=GoldenGun.xml-blue?style=for-the-badge">

>**⚠️ 🏆<br>All credits goes to Flybit (JConfig / RConfig author) for the RingWide and JVS emulation layer,  
as U-Shoot is using RConfig core and is wrapping controls around it.**

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `game.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Use `TEST Menu` tool to set game options
  
* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Display Mode` : Change between Fullscreen or Windowed state to run the game
  * `NoCursor` : Remove mouse cursor from game window if checked
  * `NoCrosshair` : Remove crosshair if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available
  * `TEST Menu` : Change game settings
  
## <img src="/assets/icons/32px/screen.png" style="vertical-align: bottom;"> Video
Note that even in fullscreen mode, the game will use a borderless window display instead of a real fullscreen-mode if the native game resolution (1360x768) is not available on the system.  
On top of that, the game does not scale well if resolution is changed in any way...
<br><br>
To achieve that, it's either possible to simply add a custom resolution (1360x768 60Hz) to your screen with the AMD/NVIDIA software toolchain or to use DgVoodoo to fake it instead :
- Under the `[General]` section of the file, set
>OutputAPI                            = bestavailable<br>
Adapters                             = all<br>
FullScreenOutput                     = default<br>
FullScreenMode                       = true<br>
ScalingMode                          = stretched<br>

- Under the `[DirectXExt]` section of the file, set 
>DefaultEnumeratedResolutions        = none<br>
ExtraEnumeratedResolutions          = 1360x768

This will make the game believe that the needed resolution is available and stretch the display to fill the screen.  
Then use DgVoodoo GUI to enhance/upscale DirectX graphics as wanted.

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `\sv` directory inside the game main folder

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- If the game fails to load or crash at start, remove the `\sv` folder and it's content, and run agin from U-Shoot
