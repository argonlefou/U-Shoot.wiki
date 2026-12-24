<img src="https://img.shields.io/badge/Players-2-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/Inputs-NO-red?style=for-the-badge">
<img src="https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge">
<br>
<img src="https://img.shields.io/badge/COMMAND---game=TerminatorSalvation.xml-blue?style=for-the-badge">

>**⚠️ 🏆<br>All credits goes to [LinuxLoader](https://github.com/lindbergh-loader/linuxloader) team for the Lindbergh emulation layer,  
as U-Shoot is only wrapping it to replace controls.**

>**⚠️ <br> Raw Thrills games need an [unofficial forked](https://github.com/aderumier/linuxloader) version of linuxloader to boot.<br>This wiki has been done using build v3.15.3**

## <img src="assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

⚠️That game only runs thanks to an unofficial build of linuxloader emulator

* Download and unpack the emulator and the rom files.

* Open `U-Shoot.exe`, and select the game in the GUI :
 
  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set the path to `linuxloader.exe` if none has been already set in the [Default Path](./Main-GUI-Window#default-path) options, or if a specific different path is needed for that game.

  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set the path to the game elf `game`
 
  <img src="assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#-available-options))

* Start the game, either by the GUI button <img src="assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line

## <img src="assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Game ELF` : Game binary, mandatory to run the linux loader
  * `TEST Menu` : Run game TEST mode if checked
  * `LinuxLoader options` : If you are using some custom commandline parameters to run `linuxloader.exe` (ex: `--config` or `--controls` options)
  * `Hide Console` : Hide the DOS console created by the game

## <img src="assets/icons/32px/inputs.png" style="vertical-align: bottom;"> Controls
- Inputs are handled in the emulator and can't be modded in a reliable way (emulator-buil-dependant) and as far as I know, can't be edited in any config file (?).

<table>
  <tr>
    <td colspan="4" align="center"><b>Default Gun Controls (mouse or mouse-based-lightguns)</b>
  </tr>  
  <tr>
    <td align="center"><b>Mouse Button</b></td>
    <td colspan="3" align="center"><b>Action</b></td>
  </tr>  
  <tr>
    <td align="center"><kbd>Left</kbd></td>
    <td colspan="3" align="center">TRIGGER</td>
  </tr>
  <tr>
    <td align="center"><kbd>Middle</kbd></td>
    <td colspan="3" align="center">GRENADE</td>
  </tr>  
  <tr>
    <td align="center"><kbd>Right</kbd></td>
    <td colspan="3" align="center">RELOAD</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="4" align="center"><b>Default Panel Controls</b>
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
    <td align="center"><kbd>5</kbd></td>
    <td colspan="3" align="center">COIN 1</td>
  </tr>
  <tr>
    <td align="center"><kbd>6</kbd></td>
    <td colspan="3" align="center">COIN 2</td>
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
Game data (`TEST MENU` changes, etc..) are located in the `T4User\aud` sub folder in the game main directory

## <img src="assets/icons/32px/notes.png" style="vertical-align: bottom;"> Notes
- Cursor, display ration, resolution, fullscreen options are in the linuxloader config file, see their wiki for more details
- Crosshair can be enabed/disabled in the game `TEST` menu (`OPERATOR ADJUSTEMENTS` > `GAME ADJUSTEMENTS` > `SHOOTING MODE`)
- Outputs support should be independant from the version of linuxloader used and not be impacted by an emulator update, but it can't be guaranteed as updates can strip more parts of the game to include it in the loader (making the hooked coded unreachable)
