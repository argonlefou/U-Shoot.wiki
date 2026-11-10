![status](https://img.shields.io/badge/Inputs-NO-red?style=for-the-badge)
![status](https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge)

>**⚠️ 🏆<br>Credits to [m33ts4k0z](https://github.com/m33ts4k0z) for finding a perfect way to access game data in the emulator**

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Download and install [PCSX2X6 Emulator](https://ps2homebrew-arcade.github.io/pcsx2x6/) as you would normally. Map all your inputs in the emulator.

* Open `U-Shoot.exe`, and select the wanted game in the GUI :

  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to your emulator exe (usually `pcsx2-qt.exe)`. Any should be supported, as long as the author does not change some feature in the emulator)  
  
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the desired game `.acgame` file path
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line (see [U-Shoot command line parameter](#u-shoot-command-line-parameters)

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `PCSX2X6 options` : If you are using some custom commandline parameters to run PCSX2X6 (ex: `-fullscreen -nogui -batch`)

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location

Emulated game data (`TEST MENU` changes, etc..) are saved in `sram.bin` in the game rom folder  

## <img src="/assets/icons/32px/script.png" style="vertical-align: bottom;"> U-Shoot command line parameters

<table>
  <tr align="center">
    <td><b>Game Title</b></td>
    <td><b>Command</b></td>
  </tr>
  <tr>
    <td>Cobra the Arcade</td>
    <td style="background-color:#007EC6; color:white">-game=Cobra.xml</td>
  </tr>
  <tr>
    <td>Time Crisis 3</td>
    <td style="background-color:#007EC6; color:white">-game=TimeCrisis3.xml</td>
  </tr>
  <tr>
    <td>Time Crisis 4</td>
    <td style="background-color:#007EC6; color:white">-game=TimeCrisis4.xml</td>
  </tr>
  <tr>
    <td>Vampire Night</td>
    <td style="background-color:#007EC6; color:white">-game=VampireNight.xml</td>
  </tr>
</table>