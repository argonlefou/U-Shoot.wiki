<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=HantedMuseum.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Edit `MUSEUM.ini` file to change some settings if needed (Fullscreen mode, game resolution, cursor display). It is not required to change `JVSENABLE` and `GUNENABLE` settings.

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
Game data location is set in the `MUSEUM.ini` file, just edit the `CNFNAME` and `RANKFILE` values.  
> ⚠️ Note that if a folder is specified (for example : `.\sv\`), the game will not create missing folders or save data if the full path is not already created.

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Changing `xxx_WIDTH` and `xxx_HEIGHT` options in the `MUSEUM.ini` file to something different than original 4/3 resolution (1024x768) will cause 2D graphics to be unaligned with 3D graphics. Keeping original resolution and using DgVoodoo to strech/upscale graphics is the preferred solution.  
- To display gun cursor on the screen, edit `MUSEUM.ini` file and set `GUN_CURSOR` to `1`
- Changing the `REGION` option in `MUSEUM.ini` file usually has little effect on the game. Use the `Language` option in U-Shoot game config to change the language
- Depending on the game version and the savedata content, game may ask for an initial calibration at first start. In that case, proceed by just pressing trigger anywhere, calibration data is not used with U-Shoot.
- U-Shoot should work perfectly with original clean exe or with Jconfig exe