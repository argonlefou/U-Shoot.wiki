<img src="https://img.shields.io/badge/Players-4-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=MarsSortie.xml-blue?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Install game or Unzip the game files

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `CowBoy.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))
  
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Install unity plugin by clicking `Plugin Installation` button
  
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Use `Plugin Configuration` button to change settings if needed

* Open `Config.xml` file from the game main directory, and edit the following line to set the number of players on screen (U-Shoot will only be able to handle up to 4 players) :  
  ><span style="color:green"><configuration </span><span style="color:red">players="4"</span><span style="color:green"> fusion="false" gameName="TJZS"></span>

* Open `Config.xml` file from the game main directory, and edit the following lines to disable COM port pinging if you're not using the original hardware :  
  ><span style="color:green"><devicePort0 portName="COM1" sleepTime="20"  </span><span style="color:red">enable="false"</span><span style="color:green"> baudRate="38400" version="ljm_0x10"/></span>

  ><span style="color:green"><deviceGPIO portName="COM1" deviceCount="2" </span><span style="color:red">enable="false"</span><span style="color:green"> baudRate="38400" readTimeout="5" writeTimeout="5" waitAckTimeout="20"/></span>
  
* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available
  * `Unity Plugin Installation` : Click this button to copy the necessary files into the selected game folder
  * `Unity Plugin Configuration` : Click this button to change the available plugin settings

## <img src="/assets/icons/32px/unity.png" style="vertical-align: bottom;"> Unity Plugin settings
  * `Force Resolution` : Check that option to force the game to run the resolution specified below
  * `Resolution Width` : Width of the game windows
  * `Resolution Height` : Height of the game window
  * `Fullscreen` : Fullscreen mode if checked, Windowed mode if unchecked
 
  <img src="https://img.shields.io/badge/Original Resolution-1920 x 1080-blue?style=for-the-badge">

> ⚠️ Unity resolution settings : 
 * Changing the game resolution from it's original may causes graphics issues as well as aiming offsets (especially if the custom resolution is higher than the original one) as Unity games are usually not made to be scalable.
 * When forcing the resolution once, Unity usually stores the last resolution in the registry and some games automatically use the registry data at boot to set resolution, so unchecking the `Force Resolution` option afterward may not necessary make the game use it's original resolution (game dependant)

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Data is saved in `\GameRecords1.dat` and `\GameRecords2.dat` in the main game directory

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/ReShade-D3D11.dll-brightgreen"  height="24">

