<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=CastlevaniaArcade.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Edit `setting.csv` from the main game folder to set desired options like resolution, fullscreen, region, level select, secret character, etc...

> ⚠️ When playing fullscreen, keeping the original resolution (1360x768) may not be supported by your monitor. Any suported resolution should work fine.

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `HCV.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `NoCursor` : Remove mouse cursor from game window if checked
  * `Local Save` : Change Bookkeeping hardcoded path to local folder
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/volume.png" style="vertical-align: bottom;"> Audio
To fix audio driver issue, use the following procedure :  
 * Install [Creative Alchemy 1.45.20](https://community.pcgamingwiki.com/files/file/1881-creative-alchemy/)  
 * Install [EAX4](https://archive.org/download/eax-4-unified-redist-4001/EAX4Unified_Redist_4001.exe)
 * Open Alchemy, then add the game's exe folder
 * Move the added folder from `installed` to `active` on Alchemy
 * Alchemy must be running at the same time than the game

Like the real Arcade cab, the game has SFX for 1P in mono left channel and for the 2nd player in mono to the right channel.

It's also possible to force a fake stereo sound with [indirectsound](https://www.indirectsound.com/)
Try this setup .ini to force l/r channels remux in stereo :

>monoSourceBehavior = "frontLeftAndRight"  
disabled3dBehavior = "all"  
eax1 = true  
eax2 = true  
hardwareBufferCount = 32  


## <img src="/assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
This game is normally played with a whip-alike controller (like a Wiimote)

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data will be saved in `HCV.EXE` directory into `HCVSETTING.DAT`  
`BOOKKEEPINGS` folder will be saved :
  - either at the root of `D:`, `E:` and `F:` drives if the `Local Save` option has not been checked
  - or in `HCV.EXE` directory, if the `Local Save` option has been checked  


## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- `freePlay` setting from `setting.csv` file has no effect, it has to be changed in `TEST` menu
- `language` setting from `setting.csv` file has no effect, change `destArea` setting to change the displayed language

