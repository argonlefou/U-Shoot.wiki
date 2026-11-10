<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=TopGun2.xml-blue?style=for-the-badge">

## <img src="./assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Install game or Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="./assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="./assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `ShotRedLight.exe`
 
  <img src="./assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#-available-options))
  
  <img src="./assets/icons/settings.png" style="vertical-align: middle;"> Install unity plugin by clicking `Plugin Installation` button
  
  <img src="./assets/icons/settings.png" style="vertical-align: middle;"> Use `Plugin Configuration` button to change settings if needed

* Start the game, either by the GUI button <img src="./assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="./assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available
  * `Unity Plugin Installation` : Click this button to copy the necessary files into the selected game folder
  * `Unity Plugin Configuration` : Click this button to change the available plugin settings

## <img src="./assets/icons/32px/unity.png" style="vertical-align: bottom;"> Unity Plugin settings
  * `Force Resolution` : Check that option to force the game to run the resolution specified below
  * `Resolution Width` : Width of the game windows
  * `Resolution Height` : Height of the game window
  * `Fullscreen` : Fullscreen mode if checked, Windowed mode if unchecked
  * `Horizontal Screen :` : Scale the game to fit at the center of an horizontal screen if checked
  * `Local Save` : Saves data into the game foder instead of default location if checked
 
<img src="https://img.shields.io/badge/Original Resolution-1080 x 1920-blue?style=for-the-badge">

>   ⚠️ Unity resolution settings : 
> * Changing the game resolution from it's original may causes graphics issues as well as aiming offsets (especially if the custom resolution is higher than the original one) as Unity games are usually not made to be scalable.
> * When forcing the resolution once, Unity usually stores the last resolution in the registry and some games automatically use the registry data at boot to set resolution, so unchecking the `Force Resolution` option afterward may not necessary make the game use it's original resolution (game dependant)

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location

|**`Local Save`**| **Location** |
|-|-|
|✔️|`/AcountData.db`<br>`/RankData.db`<br>`/SettingsData.db` |  
|❌|`D:/AcountData.db`<br>`D:/RankData.db`<br>`D:/SettingsData.db` |  

## <img src="./assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/ReShade-D3D11.dll-brightgreen"  height="24">

## <img src="./assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Game language can be changed (English or Chineese) in the `TEST` Menu.  
- Checking `Horizontal Screen` patch in [Unity Plugin Settings](#-unity-plugin-settings) will result in a lot of unwanted graphics displaying outside the central/vertical area. Use ReShade to apply a bezel to mask those artefacts.
