<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=SilentHill.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `KSHG.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

* See [Audio](#audio) and [Video](#video) parts of the Wiki to solve issues if needed

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Display Mode` : Change between Fullscreen or Windowed state to run the game
  * `Language` : Change game language. Only affects some Video/Subtitles (UI is in English)
  * `Level Select` : Choose the level to start at. Original value is `1-1`
  * `Remove Green Banner` : Removes the sliding green banner (e-AMUSEMENT) on Title Screen if checked
  * `Local Save` : Saves bookkeeping data in the game folder if checked
  * `AMD Fix` : Fix transparent ennemies issue on AMD GPU if checked
  * `NoCursor` : Remove mouse cursor from game window if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/volume.png" style="vertical-align: bottom;"> Audio
Original arcade was designed to play 5.1 surround, but `eax.dll` an `EaxMan.dll` are known to have issue with modern (Vista +) Windows.  
To fix this, download latest [Indirect Sound](https://www.indirectsound.com/) release and unpack `dsound.dll` and `dsound.ini` in the game main folder.

## <img src="/assets/icons/32px/screen.png" style="vertical-align: bottom;"> Video
The only needed codec/filter to play the game movies is `clvsd.ax` (CyberLink Video/SP Filter).  
Simply google the file, put it in the game folder and register it with the followinf command line:  
`regsvr32.exe clvsd.ax`
<br><br>
As for the game resolution, the preferred method is to keep the original binary run the native 640x480 resolution and upscale/stretch it with DgVoodoo.  
> ⚠️**The old [Resolution Change Tool](https://github.com/argonlefou/KSHG_ResChanger) I made years ago must be considered deprecated, that's why no such option is available in U-Shoot for that game**


## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `\Data\TestDat\` directory inside the game main folder.  
Bookkeeping is normally saved in `E:/KSHG/KACBK` and `F:/KSHG/KACBK`, but can be changed in local directory if corresponding option is checked.

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- `OPTION L` and `OPTION R` buttons from the original lightgun are not used (based on the cabinet Service Manual)
