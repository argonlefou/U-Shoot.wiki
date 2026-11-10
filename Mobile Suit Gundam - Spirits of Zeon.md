<img src="https://img.shields.io/badge/Players-1_or_2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=GundamSoz.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `game.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Display Mode` : Change between Fullscreen or Windowed state to run the game
  * `Game Mode` : Select 1 player or side-by-side 2 players display mode (see [Notes](#notes))
  * `P1 Pedal Mode` : Enable custom pedal-mode for Player 1 (see [Controls](#controls))
  * `P2 Pedal Mode` : Enable custom pedal-mode for Player 2 (see [Controls](#controls))
  * `Hide Console` : Hide the DOS console created by the game
  * `NoCrosshair` : Remove crosshairs from game if checked
  * `NoCursor` : Remove mouse cursor from game window if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/screen.png" style="vertical-align: bottom;"> Video
If `Fullscreen` mode and `2 Players` side-by-side are choosen in the game option, the game will try to switch to a very specific screen resolution (1280x480), and that kind of resolution is usually not compatible with single-screen displays.  
To achieve that, it's either possible to simply add a custom resolution (1280x480) to your screen with the AMD/NVIDIA software toolchain or to use DgVoodoo to fake it instead :
- Under the `[General]` section of the file, set
>OutputAPI                            = bestavailable<br>
Adapters                             = all<br>
FullScreenOutput                     = default<br>
FullScreenMode                       = true<br>
ScalingMode                          = stretched_ar<br>

- Under the `[DirectXExt]` section of the file, set 
>DefaultEnumeratedResolutions        = none<br>
ExtraEnumeratedResolutions          = 1280x480

This will make the game believe that the needed resolution is available and stretch the display to fill the screen.  
Then use DgVoodoo GUI to enhance/upscale DirectX graphics as wanted.


## <img src="/assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
Original controls need the player to point the gun out of the screen (in reality, pointing it close to one border is enough) to hide.  
Enabling the `Pedal Mode` option will change the behaviour to match Time Crisis series : as long as the pedal key is pressed, the player will not be hidden. 
<br><br>
When not using `Pedal Mode`, a player will need to set the `OFFSCREEN SHOOT` button as most home lightguns (Sinden, Gun4IR, etc...) emulate a different button when the Trigger is press offscreen to launch mines. Right Mouse button should be the way to go.  
`Pedal Mode` players should not need that as they should be able to keep pointing at the screen once covered and so, be able to launch grenades with the `TRIGGER` button.  

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `/sv` directory inside the game main folder

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

