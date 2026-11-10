![status](https://img.shields.io/badge/Inputs-NO-red?style=for-the-badge)
![status](https://img.shields.io/badge/Outputs-YES-brightgreen?style=for-the-badge)

## <img src="/assets/icons/32px/computing.png" style="vertical-align: bottom;"> Setup

* Download and install Flycast emulator as you would normally. Map all your inputs in the emulator.

* Open `U-Shoot.exe`, and select the wanted game in the GUI :

  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the path to your `flycast.exe` emulator. Any version or Flycast is supported (any future version also will be, as long as the author does not change some debug feature in the emulator)  
  
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set the desired game `.zip` file path
 
  <img src="/assets/icons/settings.png" style="vertical-align: middle;"> Set specific game options if needed (see [Available Options](#available-options))

* Start the game, either by the GUI button <img src="/assets/icons/run.png" style="vertical-align: middle;"> or directly with a command line (see [U-Shoot command line parameter](#u-shoot-command-line-parameters)

## <img src="/assets/icons/32px/settings.png" style="vertical-align: bottom;"> Available Options
  * `Flycast options` : If you are using some custom commandline parameters to run Flycast (ex: `-config window:fullscreen=yes`)

## <img src="/assets/icons/32px/save.png" style="vertical-align: bottom;"> Savefile location

Emulated game data (`TEST MENU` changes, etc..) are located in the `data` directory inside the emulator main folder  

## <img src="/assets/icons/32px/script.png" style="vertical-align: bottom;"> U-Shoot command line parameters

<table>
  <tr align="center">
    <td><b>Game Title</b></td>
    <td><b>Command</b></td>
  </tr>
  <tr>
    <td>Confidential Mission</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Confmiss.xml</td>
  </tr>
  <tr>
    <td>Death Crimson OX (Japan)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Deathcox.xml</td>
  </tr>
  <tr>
    <td>Death Crimson OX (USA)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Deathcoxo.xml</td>
  </tr>
  <tr>
    <td>Lupin the 3rd (The Shooting)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Lupinsho.xml</td>
  </tr>
  <tr>
    <td>Ninja Assault (Asia, NJA4 Ver.A)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Ninjaslta.xml</td>
  </tr>
  <tr>
    <td>Ninja Assault (Japan, NJA1 Ver.A)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Ninjasltj.xml</td>
  </tr>
  <tr>
    <td>Ninja Assault (US, NJA3 Ver.A)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Ninjasltu.xml</td>
  </tr>
  <tr>
    <td>Ninja Assault (World, NJA2 Ver.A)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Ninjaslt.xml</td>
  </tr>
  <tr>
    <td>The House of the Dead 2 (Original)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Hotd2o.xml</td>
  </tr>
  <tr>
    <td>The House of the Dead 2 (Prototype)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Hotd2p.xml</td>
  </tr>
  <tr>
    <td>The House of the Dead 2 (USA)</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Hotd2.xml</td>
  </tr>
  <tr>
    <td>The Maze of the Kings</td>
    <td style="background-color:#007EC6; color:white">-game=Flycast_Mok.xml</td>
  </tr>
</table>