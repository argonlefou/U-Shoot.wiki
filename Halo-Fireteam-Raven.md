<img src="https://img.shields.io/badge/Players-4-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-PARTIAL-yellow?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<img src="https://img.shields.io/badge/Calibration-NOT_NEEDED-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=Halo.xml-blue?style=for-the-badge">

>**⚠️ 🏆<br>All credits goes to [LinuxLoader](https://github.com/lindbergh-loader/linuxloader) team for the Lindbergh emulation layer,  
as U-Shoot is only wrapping it to replace controls.**

>**⚠️ <br> Raw Thrills games need an [unofficial forked](https://github.com/aderumier/linuxloader) version of linuxloader to boot.<br>This wiki has been done using build v3.15.3**

## <img src="assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Download and unpack [LinuxLoader fork](https://github.com/aderumier/linuxloader/releases)

* Unpack the game dump somewhere

* Open `U-Shoot.exe`, and select the game in the GUI :

  <img src="assets/icons/inputs.png" style="vertical-align: middle;"> Set game specific Inputs if needed
 
  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `linuxloader64.exe`

  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set the path to the game elf `game`
 
  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#-available-options))

* Start the game, either by the GUI button <img src="assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Game ELF` : Game binary, mandatory to run the linux loader
  * `TEST Menu` : Run game TEST mode if checked
  * `LinuxLoader options` : If you are using some custom commandline parameters to run `linuxloader.exe` (ex: `--config` or `--controls` options)
  * `Hide Console` : Hide the DOS console created by the game
  * `Cabinet Type` : To choose between 4 options : 
    - SUPER DELUXE TETHERED : 4 Players
    - STANDARD MOUNTED : 2 Players
    - STANDARD TETHERED : 2 Players
    - DUAL-SCREEN DELUXE MOUNTED: 4 Players
  * `NoCrosshair` : Remove crosshairs from game if checked
  * `X Scaling` : Change Axis X scalling computing
  * `NoInputs` : Disable all inputs mods if checked, keeping only outputs available

## <img src="assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
>⚠️ Only Gun controller inputs (Trigger, Pump, Aiming) are handled by U-Shoot, mainly for devices not working with the genuine loader config file.<br><br>
>For people having lighguns and beeing able to fully control the game with the linuxloader input system, it's highly recommended to stick to the original input system and deactivate inputs hack by checking the `NoInputs` in the [game options](#-available-options)

>⚠️ Cabinet type choosen in the [game options](#-available-options) must be a TETHERED type to have inputs working. I don't know if linuxloader is emulating Mounted-gun-cabinet types.

<table>
  <tr>
    <td colspan="4" align="center"><b>Default linuxloader Controls</b>
  </tr>  
  
  <tr>
    <td align="center"><b>Keyboard Key</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
  </tr>  
  <tr>
    <td align="center"><kbd>1</kbd></td>
    <td colspan="3" align="center">P1 START</td>
  </tr>
  <tr>
    <td align="center"><kbd>2</kbd></td>
    <td colspan="3" align="center">P2 START</td>
  </tr> 
  <tr>
    <td align="center"><kbd>3</kbd></td>
    <td colspan="3" align="center">P3 START</td>
  </tr> 
  <tr>
    <td align="center"><kbd>4</kbd></td>
    <td colspan="3" align="center">P4 START</td>
  </tr>  
  <tr>
    <td align="center"><kbd>5</kbd></td>
    <td colspan="3" align="center">COIN 1</td>
  </tr>
  <tr>
    <td align="center"><kbd>6</kbd></td>
    <td colspan="3" align="center">COIN 2</td>
  </tr>
  <tr>
    <td align="center"><kbd>7</kbd></td>
    <td colspan="3" align="center">COIN 3</td>
  </tr>
  <tr>
    <td align="center"><kbd>8</kbd></td>
    <td colspan="3" align="center">COIN 4</td>
  </tr> 
  <tr>
    <td align="center"><kbd>F1</kbd></td>
    <td colspan="3" align="center">SERVICE</td>
  </tr> 
  <tr>
    <td align="center"><kbd>F2</kbd></td>
    <td colspan="3" align="center">TEST</td>
  </tr> 
  <tr>
    <td align="center"><kbd>&uarr;</kbd></td>
    <td colspan="3" align="center">VOLUME UP</td>
  </tr>   
  <tr>
    <td align="center"><kbd>&darr;</kbd></td>
    <td colspan="3" align="center">VOLUME DOWN</td>
  </tr>   
</table>

## <img src="assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location
Game data (`TEST MENU` changes, etc..) are located in the `pmuser\adj\save` sub folder in the game main directory

## <img src="assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Cursor, display ration, resolution, fullscreen options are in the linuxloader config file, see their wiki for more details
- When choosing a 2-Players-Type of cabinet, the game uses P4 data for P2 : so `P4_CtmRecoil` and `P4_Damage` outputs need to be used to animate P2 outputs 
- Outputs and gun inputs support should be independant from the version of linuxloader used and not be impacted by an emulator update, but it can't be guaranteed as updates can strip more parts of the game to include it in the loader (making the hooked coded unreachable)
