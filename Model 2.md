<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-GAME_DEPENDANT-yellow?style=for-the-badge">

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Download and unzip latest version of nebula Model2 Emulator (v1.1a)  

* Edit the file `EMULATOR.INI` to change your graphic preferences (resolution, fullscreen, etc...) 

* Open `U-Shoot.exe`, and select the wanted game in the GUI :

  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Select the Model2 Emulator to run. Both `EMULATOR.EXE` and `emulator_multicpu.exe` are supported  
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line (see [U-Shoot command line parameter](#u-shoot-command-line-parameters)

* Some games need proper calibration the first time you run them (see [Controls](#controls))

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="/assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
U-Shoot is trying to pre-calibrate the games so that your guns will always be correctly aligned with the aim. But some of the games couldn't be patched that way. In that case, go into `TEST` mode and proceed to gun calibration.
> ⚠️ Emulator need to be closed via `Emulator> Exit` menu in order to properly save calibration data to NVRAM

<table>
  <tr align="center">
    <td><b>Game Title</b></td>
    <td><b>Command</b></td>
  </tr>
  <tr>
    <td>Behind Enemy Lines</td>
    <td style="background-color:#E05D44; color:white">Calibration Needed</td>
  </tr>
  <tr>
    <td>Gunblade New-York</td>
    <td style="background-color:#E05D44; color:white">Calibration Needed</td>
  </tr>
  <tr>
    <td>Rail Chase 2</td>
    <td style="background-color:#007EC6; color:white">No Calibration Available</td>
  </tr>
  <tr>
    <td>The House of the Dead</td>
    <td style="background-color:#E05D44; color:white">Calibration Needed</td>
  </tr>
  <tr>
    <td>Virtua Cop</td>
    <td style="background-color:#44CC11; color:white">Calibration OK</td>
  </tr>
  <tr>
    <td>Virtua Cop 2</td>
    <td style="background-color:#44CC11; color:white">Calibration OK</td>
  </tr>
</table>


## <img src="/assets/icons/32px/script.png" style="vertical-align: bottom;"> Crosshairs and white-flash removal
When using U-Shoot, genuine crosshair will be removed as they won't be in line with the aim.  
To use custom crosshairs, use the m2emulator button in the GUI <img src="/assets/icons/m2.png" style="vertical-align: middle;"> to install some scripts allowing to switch crosshair visibility. 

White-flash removal scripts can also be installed if needed.

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Emulated game data (`TEST MENU` changes, etc..) are located in the `NVDATA` directory inside the emulator main folder

## <img src="/assets/icons/32px/script.png" style="vertical-align: bottom;"> U-Shoot command line parameters
<table>
  <tr align="center">
    <td><b>Game Title</b></td>
    <td><b>Command</b></td>
  </tr>
  <tr>
    <td>Behind Enemy Lines</td>
    <td style="background-color:#007EC6; color:white">-game=M2_Bel.xml</td>
  </tr>
  <tr>
    <td>Gunblade New-York</td>
    <td style="background-color:#007EC6; color:white">-game=M2_GunbladeNY.xml</td>
  </tr>
  <tr>
    <td>Rail Chase 2</td>
    <td style="background-color:#007EC6; color:white">-game=M2_RailChase2.xml</td>
  </tr>
  <tr>
    <td>The House of the Dead</td>
    <td style="background-color:#007EC6; color:white">-game=M2_Hotd.xml</td>
  </tr>
  <tr>
    <td>Virtua Cop</td>
    <td style="background-color:#007EC6; color:white">-game=M2_Vcop.xml</td>
  </tr>
  <tr>
    <td>Virtua Cop 2</td>
    <td style="background-color:#007EC6; color:white">-game=M2_Vcop2.xml</td>
  </tr>
</table>

## <img src="/assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- When using U-Shoot, all emulator controls for these games will be replaced by the ones from U-Shoot settings. This includes `TEST`, `COIN`, etc...
- To use native Emulator input system and just fetch outputs with U-Shoot, check the `NoInputs` option in the game configuration
- Rail Chase 2 aim will be off...and the game has no gun calibration option
- Native outputs from `Behind Enemy Lines` (gun motor, lamps) are not available  
