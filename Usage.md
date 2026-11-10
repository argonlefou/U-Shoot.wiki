There are 2 ways of running U-Shoot.exe : either by command line or by running it from the windows explorer and use it from it's GUI.  

## GUI
On the main GUI are the following elements :
- Filters by category or by game name (at the top).
- Game list
- Default Inputs
- Default path
- Outputs Settings

See [GUI](./Main-GUI-Window) wiki section for more details.

## Command Line
### Main command
The main purpose of a command line usage is to run a game directly without having to run the GUI first.  
For that the command to run is :  
`U-Shoot.exe -game=GameName`
<br><br>
Where the GameName parameter is any of the `/data/Templates/Games/` xml files (with or without the `.xml` extension).  
For example, the command to run the PC version of "House of the Dead II" will be :  
`U-Shoot.exe -game=Hod2pc.xml` or `U-Shoot.exe -game=Hod2pc`
<br><br>
Note that just running `U-Shoot.exe` without any argument will just show the [GUI](#gui).
<br>
>To easily find the command for a specific game:  
>- Open U-Shoot GUI
>- Select a game in the list and keep the mouse cursor over the <img src="assets/icons/run.png" style="vertical-align: bottom;"> button to display a tooltip with the parameter  


### Optional commands

| Option          | Description | 
| -------------   |-------------|
|`-config=` | Specify the path of a custom config file to load instead of the default file.<br>Path parameter can be:<br>- Relative: `-config="MyCustomConfig.xml"`<br>- Absolute : `-config="D:/MyCustomConfig.ini"`|
|`--help`<br>`-h`<br>`-?`| Display command line help / options list|
|`-v`|Verbose ON (debug information written to a text file) | 

### Important note
`-config=` options is read-only and should not be used to run the GUI as any modification will still be saved to the default configuration file (`/UserData/Config.xml`).