<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=Hodsd.xml-blue?style=for-the-badge">


>**🏆<br>Big thanks to PaCiFiKbAllA for analysing the game and finding out how to hack native inputs and outputs without AMDaemon running .**

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Unzip the game files

* Run the main game exe (`Hodzero\WindowsNoEditor\Hodzero\Binaries\Win64\Hodzero-Win64-Shipping.exe`) once to make it create needed files in the AppData directory.

* Edit (or create if not existing) `%localappdata%\Hodzero\Saved\Config\WindowsNoEditor\Game.ini` : 
><b>[/Script/Hodzero.AppGameInstance]</b>  
DevelopSetting_PlayerGunDevice=0  
DevelopSetting_SvnRevisionString=0  
DebugAMBackup=True  
DebugAMCredit=False  
DebugAMCreditFreePlay=True  
DebugWithoutAMDaemon=True  
DevelopSetting_DspEnemyAIWorkingStatus=True 

* Edit (or create if not existing) `%localappdata%\Hodzero\Saved\Config\WindowsNoEditor\GameUserSettings.ini` : 
><b>[/Script/Engine.GameUserSettings]</b>  
bUseDesktopResolution=False  
bUseVSync=True  
ResolutionSizeX=1920  
ResolutionSizeY=1080  
FullscreenMode=0  
FrameRateLimit=0.000000  
version=5  

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="/assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed 
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `Hodzero-Win64-Shipping.exe`
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `NoCursor` : Remove mouse cursor from game window if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
Setting the game display to 1920x1080 in the `GameUserSettings.ini` file is important, otherwise the cursor will be off during the game menus.  
Original reload system is active (by pointing the gun to the edges / out of screen), but a `RELOAD` input button is also available (for example : if the gun tracking does not detect out of screen positionning correctly, or if a specific reload switch is used).

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `%localappdata%\Hodzero\Saved\Data` directory

## <img src="/assets/icons/32px/3d.png" style="vertical-align: bottom;"> Graphic enhancements : 
<img src="https://img.shields.io/badge/DgVoodoo_/_ReShade-D3D11.dll-brightgreen" height="24">

