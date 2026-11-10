<img src="https://img.shields.io/badge/Players-4-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=GaiaAttack4.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Edit `MINIGUN.ini` file to change some settings if needed (Fullscreen mode, game resolution, cursor display). It is not required to change `JVSENABLE` and `GUNENABLE` settings.

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `game.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Language` : Change Audio/Subtitles in game. 
  * `NoCursor` : Remove mouse cursor from game window if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data location is set in the `MINIGUN.ini` file, just edit the `CNFNAME` and `RANKFILE` values.

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- To fix some video codec issues on modern windows, try thos options :
   - Install [Windows Media Video 9 VCM](https://www.free-codecs.com/windows_media_video_vcm_download.htm)
   - Register Intel Indeo codec by running `regsvr32.exe ir50_32.dll` from the game directory with an elevated command prompt
   - Set compatibility mode to `Windows XP/SP3` for `game.exe` in windows, but in that case you will have to run U-Shoot as administrator, as Windows needs elevated access to run games with compatibility layer activated.
- To display gun cursor on the screen, edit `MINIGUN.ini` file and set `GUN_CURSOR` to `1`
- Changing the `REGION` option in `MINIGUN.ini` file usually has little effect on the game. Use the `Language` option in U-Shoot game config to change the language
- U-Shoot should work perfectly with original clean exe or with Jconfig exe
