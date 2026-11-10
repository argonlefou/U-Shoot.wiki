<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=ElevatorActionInvasion.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `ESGame-Win64-Shipping.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/screen.png" style="vertical-align: bottom;"> Video
Game originally runs on a vertical display (1080x1920). To run it on a horiontal screen, there are a couple of possibilities :

### 1) Fullscreen Window
 Edit `%localappdata%\ESGame\Saved\Config\WindowsNoEditor\GameUserSettings.ini` the following way (if the desktop resolution is 1920x1080):
 > [/Script/Engine.GameUserSettings]  
ResolutionSizeX=607  
ResolutionSizeY=1080  
FullscreenMode=2  

The game should run in a centered-borderless-window

### 2) Fullscreen
 Edit `%localappdata%\ESGame\Saved\Config\WindowsNoEditor\GameUserSettings.ini` the following way (if the desktop resolution is 1920x1080):
 > [/Script/Engine.GameUserSettings]  
ResolutionSizeX=1080  
ResolutionSizeY=1920  
FullscreenMode=0  

The game should run full screen (distorded), and will need ReShade to stretch back the display to a vertical-centered window.  
For example, using ArcCabView plugin for ReShade, it just needs the following setting to be changed :  
> GameScreen_zoom=31.600000,100.000000  

In that case, U-Shoot `X Scalling` option for that game should be set to `3.16`

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data is saved in multiple `.ini` files in the game exe folder (`Setting_GameSetting.ini`, `Setting_DailyReport.ini`, etc...)

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

