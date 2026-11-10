<img src="/assets/Main_Window.png" style="vertical-align: center;">

# Filters
### By Category
Select a category in the upper left drop-down list to display all game from that category. 

### By game name
Enter some text in the upper right text box to filter by game name.  
There is no `*` or special char, just keep empty to display all.

# Game list
Each game in the list is loaded from an xml file located in the `/Data/Templates/Games/` folder of U-Shoot.   
On the right side of each game entry are the buttons allowing to :
- <img src="/assets/icons/settings.png" style="vertical-align: center;"> Open the game [Options](./Game-Options) screen
- <img src="/assets/icons/inputs.png" style="vertical-align: center;"> Open the game [Inputs](./Input-System) screen (if available)
- <img src="/assets/icons/run.png" style="vertical-align: center;"> Start the game. Keeping the mouse pointer over the button will display a small tooltip with the game parameter to use in a command line.  

# Default Inputs
Those default inputs will be used by any game not having any entry added to the corresponding input name.
<br><br>
Adding an entry in a specific game to the corresponding button name will **totally replace** the default ones.  
So, if a default input has 2 buttons linked to it, setting one only button in the game corresponding input will not add it as a 3rd button, but will deactivate the 2 default ones to replace them by the new one.
<br><br>
See [Input System](./Input-System) wiki page for more details about inputs.

# Default Paths
For every emulators listed in that window, it is possible to set a global/default path to be used automaticaly by all games needing it.  

That default path will be used if there is no target path specified in a specific game options.  
In that case, the path will appear as a grayed, read-only field in the game options screen.

If a target path is specified in a specific game options screen, it will be used instead of the default one and it will be displayed normally

# Output Settings
See [dedicated wiki page](./Outputs-Settings)