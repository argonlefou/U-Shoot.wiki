<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=OoperationGhost.xml-blue?style=for-the-badge">

>**⚠️ 🏆<br>All credits goes to Flybit (JConfig / RConfig author) for the RingWide and JVS emulation layer,  
as U-Shoot is using RConfig core and is wrapping controls around it.**

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* In the root game folder, edit the `gs2.ini` config file to change those settings as desired (All other game options will be set in the game `TEST` menu, overriding settings from the ini file) :
  - `Fullscreen`: `0` (Windowed) or `1` (Fullscreen)
  - `EnableBlood` : `0` to disable blood spatter, `1` to enable

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `gs2.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `TEST Menu` : Run the TEST menu of the game, it's not possible to open it during the actual game 
  * `Region` : Set the Region/Languague of the game : JP (Japan), US (English), RU (Russian) 
  * `Freeplay` : Enable FREEPLAY if checked
  * `Credits to Start` : Number of requested credits to start a new game
  * `Credits to Continue` : Number of requested credits to continue after a Game Over
  * `Coins per Credit` : Number of requested coins to add 1 Credit
  * `NoCursor` : Remove mouse cursor from game window if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available
  * `No Crosshair Patch` : Replace original crosshairs texture by invisible ones
  * `Red Blood Patch` : Replace original grayish blood texture by red ones
  * `Extended Stage 3` : Change stage 3 data file to enable extended version of it
  
## <img src="/assets/icons/32px/screen.png" style="vertical-align: bottom;"> Video
Fullscreen mode will not work unless the native game resolution (1024x600) is available on the system.  
To achieve that, it's either possible to simply add a custom resolution (1024x600) to your screen with the AMD/NVIDIA software toolchain or to use DgVoodoo to fake it instead :
- Under the `[General]` section of the file, set
>OutputAPI                            = bestavailable<br>
Adapters                             = all<br>
FullScreenOutput                     = default<br>
FullScreenMode                       = true<br>
ScalingMode                          = stretched<br>

- Under the `[DirectXExt]` section of the file, set 
>DefaultEnumeratedResolutions        = none<br>
ExtraEnumeratedResolutions          = 1024x600

This will make the game believe that the needed resolution is available and stretch the display to fill the screen.  
Then use DgVoodoo GUI to enhance/upscale DirectX graphics as wanted.

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `\sv` directory inside the game main folder

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D9.dll-brightgreen" height="24">

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Original reload system is active (by pointing the gun to the edges / out of screen), but the RELOAD input can be used if you want to use a specific reload button, or if the gun tracking does not detect out of screen positionning correctly.
- To skip the noisy Adjust Sound Window at start, there are a couple of files to edit :

<table>
	<tbody>
		<tr>
			<td colspan="4" valign="center" align="center" style="background-color: #555555; color : white"><b><i>\root\scene\start\main.lua</i></b></td>
		</tr>
		<tr valign="center" align="center">
			<td><b>Line</b></td>
			<td><b>Old Text</b></td>
			<td><b>New Text</b></td>
			<td><b>Comments</b></td>
		</tr>
		<tr>
			<td rowspan="2">13</td>
			<td rowspan="2"><i>local nextModule = "scene/SoundAdjust/main.lua"</i></td>
			<td><i>local nextModule = "scene/advertise/main.lua"</i></td>
			<td>Jump to SEGA Advertisement screen</td>
		</tr>
		<tr>
			<td><i>local nextModule = "scene/title/main.lua"</i></td>
			<td>Jump directly to Game Title screen</td>
		</tr>
	</tbody>
</table>

<table>
	<tbody>
		<tr>
			<td colspan="4" valign="center" align="center" style="background-color: #555555; color : white"><b><i>\root\start.lua</i></b></td>
		</tr>
		<tr valign="center" align="center">
			<td><b>Line</b></td>
			<td><b>Old Text</b></td>
			<td><b>New Text</b></td>
			<td><b>Comments</b></td>
		</tr>
		<tr>
			<td>21</td>
			<td><i>g_StartLua = "scene/SoundAdjust/main.lua"</i></td>
			<td><i>g_StartLua = "scene/start/main.lua"</i></td>
			<td>Force the game to use the previously LUA script on boot, whatever the choosen region is</td>
		</tr>
	</tbody>
</table>

